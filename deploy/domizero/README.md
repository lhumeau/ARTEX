# Confined ARTEX deployment (Docker + Squid)

This overlay confines an ARTEX engagement against `domizero.com`:

- **Docker isolation is ARTEX's own sandbox**: every task command runs in a
  disposable `artex-worker` container (uid 10001, read-only rootfs, dropped
  capabilities, no keys/database) on an internal per-task network, behind a
  per-task `artex-egress-proxy` that enforces the task scope, DNS pinning,
  deny rules and an audit log.
- **Squid is the only path out**: the Compose overlay makes the panel,
  PostgreSQL and egress networks internal and puts Squid alone on an external
  `edge` network. Task connections must pass ARTEX's egress policy first and
  then Squid's allowlist (`domizero.com` Cloudflare IPs on 80/443); panel LLM
  calls go through Squid to `api.mistral.ai`.
- **Internal DNS and console ingress**: CoreDNS sits on the internal networks
  and `edge` so internal containers can resolve target names without a direct
  route out; a `socat` gateway publishes the console on `127.0.0.1:8787`.
- **LLM**: DeepSeek V4.1 Flash, hosted in the EU by Mistral AI
  (`deepseek-v4-1-flash-1017`), configured through ARTEX's generic
  OpenAI-compatible provider variables (`ARTEX_LLM_PROVIDER=openai` reads
  `OPENAI_API_KEY`).

The upstream proxy setting (`ARTEX_EGRESS_UPSTREAM_PROXY`) needs a build newer
than the 0.7.2 release, so build the four images from this checkout.

## Deploy

```bash
git clone https://github.com/lhumeau/ARTEX.git /opt/ARTEX
cd /opt/ARTEX
cp deploy/domizero/.env.example deploy/domizero/.env
# edit deploy/domizero/.env: POSTGRES_PASSWORD, ARTEX_RUNNER_TOKEN, ARTEX_LLM_API_KEY
# refresh the Cloudflare IPs in deploy/domizero/squid.conf:
getent ahostsv4 domizero.com | awk '{print $1}' | sort -u
chmod 600 deploy/domizero/.env

export COMPOSE="docker compose -f docker-compose.yml -f deploy/domizero/docker-compose.domizero.yml --env-file deploy/domizero/.env"
docker compose -f docker-compose.yml -f deploy/domizero/docker-compose.domizero.yml --env-file deploy/domizero/.env build artex artex-runner
docker compose -f docker-compose.yml -f deploy/domizero/docker-compose.domizero.yml --env-file deploy/domizero/.env --profile build-only build artex-worker artex-egress-proxy
docker compose -f docker-compose.yml -f deploy/domizero/docker-compose.domizero.yml --env-file deploy/domizero/.env up -d
```

Open the console through an SSH tunnel (`ssh -L 8787:127.0.0.1:8787 <vps>`) and
use the one-time setup token printed by:

```bash
docker compose -f docker-compose.yml -f deploy/domizero/docker-compose.domizero.yml --env-file deploy/domizero/.env logs artex | grep "Setup token"
```

Verify confinement:

- `GET /api/health` returns `{"ok":true}`.
- `docker compose ... logs artex-runner` shows `upstream_proxy=true`.
- `docker inspect artex-squid` shows no published host port; only the `socat`
  gateway binds `127.0.0.1:8787`.
- From a container on `egress-net`, `https://example.com` through
  `http://squid:3128` is denied (403) while `https://domizero.com` succeeds.
- The egress audit log in `./data/egress-audit/<task>/egress.jsonl` records
  `upstream_proxy` before allowed connections and `upstream_proxy_error` if
  Squid is unavailable (it never falls back to a direct connection).
- `ARTEX_LLM_PRIVATE_ENDPOINTS=squid:3128` is required because ARTEX's LLM URL
  guard refuses private proxy hosts unless they are explicitly listed.

The `domizero_ips` ACL in `squid.conf` pins Cloudflare's current addresses for
the domain because ARTEX sends the resolved IP to the upstream proxy. If the
site's edge IPs change, update that line (and restart Squid) before running
another task.

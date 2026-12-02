# Hotel Gran Zabbix 8.0 demo

**English** | [Español](README.md)

A fictional hotel, Hotel Gran Forum, instrumented with OpenTelemetry to show Zabbix 8.0 live. The demo is **a single container** (`hotel-demo`) that runs everything: the webapp, the simulators, the pixel art view, the control service and the Zabbix provisioning.

- Traces arrive over OTLP/gRPC at the APM collector of the Zabbix proxy and are stored in ClickHouse. Zabbix computes business KPIs (visits, bookings, purchases) from them.
- The OT and FinOps simulators send data over the trapper protocol, in pure Python (without the `zabbix_sender` binary).
- The webapp shows a simulated-data banner.

## What the container holds

One service, `hotel-demo`, built from the `Dockerfile` (`python:3.12-slim`). At startup, `supervisor.py`:

1. Runs `provision/provisionar.py` if `PROVISION=1`. If it fails, it logs the failure and the demo starts anyway.
2. Launches 9 processes and relaunches them (after 3 s) if they die.

| Process | Address | Role |
|---|---|---|
| `reservas-api` | 127.0.0.1:8001 | Bookings API |
| `habitaciones-api` | 127.0.0.1:8002 | Rooms API |
| `pagos-api` | 127.0.0.1:8003 | Payments API (simulated) |
| `hotel-web` | 0.0.0.0:8000 | Webapp |
| `carga` | - | Load generator: visitors, bookings, purchases and check-in/out |
| `sim-ot` | - | OT simulator, sends every 5 s |
| `sim-finops` | - | FinOps simulator, sends every 10 s |
| `pixel` | 0.0.0.0:8090 | Pixel art view |
| `control` | 0.0.0.0:8091 | HTTP control service |

Logs go to stdout with the `[name]` prefix. All processes share the container: restarting it restarts the whole demo (state persists in the volume).

### Published ports

| Variable | Default | Container | What it is |
|---|---|---|---|
| `HOTEL_PORT` | `8088` | 8000 | Webapp (the `/demo` panel changes the failure mode) |
| `PIXEL_PORT` | `8090` | 8090 | Pixel art view; with `PIXEL_CONTROLES=1` it includes the control bar |
| `CONTROL_PORT` | `8091` | 8091 | HTTP control with `Authorization: Bearer CONTROL_TOKEN` |

### Volumes

| Volume | Path | Content |
|---|---|---|
| `estado` | `/estado` | Webapp SQLite, OT scenario, anomaly markers and FinOps history marker |
| `salida` | `/salida` | Provisioning `resumen.json` (summary) and, if `PROVISION_MCP_USER=1`, `zabbix_mcp_demo_token` |

### Simulators

- `sim-ot` sends every 5 s to `ZABBIX_TRAPPER_HOST:ZABBIX_TRAPPER_PORT` (default `zabbix-server:10051`).
- `sim-finops` loads `FINOPS_HISTORIA_DIAS` days of history only the first time (the marker stays in the `estado` volume) and then sends every 10 s.

## What provisioning leaves in Zabbix

- 3 templates: "APM application by ClickHouse HTTP v3", "APM applications discovery by ClickHouse HTTP v3" and "Hotel KPIs by ClickHouse".
- 6 hosts: Hotel Gran Forum - OT, Hotel Gran Forum - Negocio, Hotel Gran Forum - FinOps, AWS Cost, Google Cloud Cost and apm-discovery-test.
- 3 dashboards: Hotel · Negocio (business), Hotel · Operación (operations) and Hotel · Cloud Cost.
- The hotel's CEP rules.
- The macros `{$CH.URL}`, `{$CH.USER}`, `{$CH.PASSWORD}` and `{$TRAPPER.ALLOWED_HOSTS}`.
- Optional (`PROVISION_MCP_USER=1`): the read-only user `demo-hotel` for the MCP.

It is idempotent: it runs on every container start. Details in [`provision/README.en.md`](provision/README.en.md).

## Requirements

A Zabbix 8.0 stack deployed in Dokploy as Compose, with these services:

| Service | Port |
|---|---|
| `zabbix-server` | 10051 (not published) |
| `zabbix-web` | 8080 |
| `zabbix-proxy-apm` | 4317 (OTLP/gRPC) |
| `clickhouse` | 8123 (user and password) |
| `zabbix-mcp-server` | 8443 (through Traefik) |
| `postgres` | internal |

Since the stack publishes neither 10051 nor 8123, the demo joins its Docker network (`networks.default.external`). The name is `<appName>_default` and goes in `ZABBIX_NETWORK`. You can see it in Dokploy → Docker → Networks.

If the stack uses a separate shared network (e.g. `ZBX_SHARED_NETWORK`), **`zabbix-server` must be on it too**, not just `zabbix-web` and `zabbix-proxy-apm`. If it is not, the simulators cannot reach the trapper and Hotel · Operación and Hotel · Cloud Cost stay empty.

### What provisioning does NOT do (do it by hand)

1. Register the proxy and enable APM: in its APM tab, "Data collection enabled".
2. In the frontend, Administration → Data source → APM: URL `http://clickhouse:8123`, database `zabbix`, user and password. This enables the native APM menu (Traces, Metrics, Logs).
3. Create an API token for a Super admin, for `ZABBIX_API_TOKEN`.

## Deploying on Dokploy

1. Create a project.
2. Create a Compose service from the GitHub repository. Path: `demos/hotel/docker-compose.yml`.
3. In Environment, paste the whole content of `.env.example` and fill in `ZABBIX_NETWORK`, `ZABBIX_API_TOKEN`, `CH_PASSWORD` and `CONTROL_TOKEN`. Generate the token with:
   ```bash
   openssl rand -hex 24
   ```
4. Press Deploy. Dokploy builds the image from the repo; no registry is needed.
5. Optional: in Domains, publish ports 8000, 8090 and 8091 of the `hotel-demo` service.

## Variables

| Variable | Default | Description |
|---|---|---|
| `ZABBIX_NETWORK` | required | Docker network of the Zabbix stack (`<appName>_default`) |
| `ZABBIX_URL` | required | Zabbix API, e.g. `http://zabbix-web:8080/api_jsonrpc.php` |
| `ZABBIX_API_TOKEN` | required | Token of a Super admin |
| `CONTROL_TOKEN` | required | Bearer token of the control service |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | required (`.env.example`: `http://zabbix-proxy-apm:4317`) | Where traces are sent |
| `OTEL_EXPORTER_OTLP_PROTOCOL` | `grpc` | Use `http/protobuf` with an OpenTelemetry Collector on port 4318 |
| `OTEL_SERVICE_NAMESPACE` | `hotel` | Namespace of the services. One per deployment |
| `OTEL_DEPLOYMENT_ENVIRONMENT` | `production` | Environment. Discovery creates `apm-<namespace>-<environment>` |
| `ZABBIX_TRAPPER_HOST` | `zabbix-server` | Target of the simulators: name of the Zabbix server service on the stack's network (if it does not resolve, `zabbix-server-pgsql`, `zabbix-server-mysql`, etc. are tried) |
| `ZABBIX_TRAPPER_PORT` | `10051` | Trapper port |
| `PROVISION` | `1` | `0` = do not touch Zabbix at startup |
| `PROVISION_MCP_USER` | `0` | `1` creates the read-only user `demo-hotel` for the MCP |
| `CH_URL` | `http://clickhouse:8123/` | ClickHouse as the Zabbix server sees it |
| `CH_USER` | `zabbix` | ClickHouse user |
| `CH_PASSWORD` | empty | ClickHouse password |
| `TRAPPER_ALLOWED` | `10.0.0.0/8,172.16.0.0/12,192.168.0.0/16` | Subnets allowed to send to trapper items |
| `PIXEL_CONTROLES` | `1` | `1` = the pixel view's bar triggers the acts; `0` = view only |
| `FINOPS_HISTORIA_DIAS` | `7` | Days of FinOps history loaded the first time |
| `FINOPS_NUBES` | `aws,gcp` | Clouds simulated by FinOps; `azure` and `oci` only if those hosts exist in Zabbix. |
| `HOTEL_PORT` | `8088` | Host port for the webapp |
| `PIXEL_PORT` | `8090` | Host port for the pixel view |
| `CONTROL_PORT` | `8091` | Host port for the control service |

## Control service

Routes on port 8091. All require `Authorization: Bearer CONTROL_TOKEN`, except `/salud`.

| Route | Role |
|---|---|
| `GET /salud` | Health: the control service is up (no token) |
| `GET /check` | Pre-flight check. With `Accept: text/plain` it returns BIEN/MAL (OK/FAIL) lines |
| `POST /act1/<normal\|promo\|pagos-lentos\|pagos-error>` | Act 1: webapp mode (`pagos-lentos` = slow payments, `pagos-error` = failing payments) |
| `POST /act2/<corte\|elevador\|normal>` | Act 2: OT scenario (`corte` = power cut, `elevador` = elevator out of service) |
| `POST /act3/<gcp\|aws\|normal>` | Act 3: cost anomaly (`normal` removes it) |
| `POST /reset` | Everything back to normal |

`/check` cannot verify the CEP window limit.

### Presenter client

`cliente/demo.sh` runs on the presenter's computer. It reads `demo.env` (next to the script) with `CONTROL_URL` and `CONTROL_TOKEN`.

```bash
cd cliente
cp demo.env.example demo.env      # edit CONTROL_URL and CONTROL_TOKEN
./demo.sh check
./demo.sh act1 promo              # normal | promo | pagos-lentos | pagos-error
./demo.sh act2 corte              # corte | elevador | normal
./demo.sh act3 gcp                # gcp | aws | normal
./demo.sh reset
```

## Verifying

1. Container logs: `[provision] terminado bien` ("finished OK") and `[supervisor] 9 procesos en marcha` ("9 processes running").
2. From the presenter's computer:
   ```bash
   ./cliente/demo.sh check
   ```
   Every line must say BIEN, and the output ends with `Todo listo.` ("All set.").
3. In Zabbix, Data collection → Hosts: the 6 hosts. About 5 min after there is traffic, `apm-hotel-production` appears, created by discovery.
4. Monitoring → APM → Traces: the services `hotel-web`, `reservas-api`, `habitaciones-api` and `pagos-api`.
5. Dashboards Hotel · Negocio, Hotel · Operación and Hotel · Cloud Cost with data.

Expected behavior of the acts (tested against Zabbix 8.0):

- `act1 promo` changes the webapp mode.
- `act3 gcp` opens `GCP: Daily cost yesterday high` in about 6 s.
- `act2 corte` produces, in about 2 min, a Disaster incident "Incidente eléctrico: el hotel perdió el suministro de red" ("Electrical incident: the hotel lost mains supply"), with 8 symptoms correlated by CEP.
- `act2 elevador` opens "Elevador 1 fuera de servicio" ("Elevator 1 out of service") without correlation.
- `act2 normal` and `act3 normal` close everything within seconds.

## Running locally without Dokploy

Copy `.env.example` to `.env` and fill in the values. The `ZABBIX_NETWORK` network must exist.

```bash
cp .env.example .env
docker compose --env-file .env up -d --build
```

If Zabbix is not in Docker, add an override with `extra_hosts: ["host.docker.internal:host-gateway"]` and a non-external network, and point the variables (`ZABBIX_URL`, `ZABBIX_TRAPPER_HOST`, `OTEL_EXPORTER_OTLP_ENDPOINT`, `CH_URL`) at `host.docker.internal`.

## Warnings

- The pixel view's bar triggers acts without a password. If you publish the port to the internet, use `PIXEL_CONTROLES=0`.
- The webapp's `/demo` panel also changes the mode without authentication. Do not expose it to the internet unrestricted.
- `CONTROL_TOKEN` is required. Without it the control service only answers `/salud`.
- Use a different `OTEL_SERVICE_NAMESPACE` per deployment, so dev and prod do not mix KPIs.
- Restarting the container restarts all of the demo's processes. State persists in the `estado` volume.

## Troubleshooting

- Provisioning fails: the log shows `[provision] !! ... la demo arranca igual` ("the demo starts anyway"). Check that `ZABBIX_API_TOKEN` belongs to a Super admin and is valid, that `ZABBIX_NETWORK` matches the stack's network and that `zabbix-web` resolves inside it. You can rerun it by hand (see `provision/README.en.md`).
- Hotel · Operación and Hotel · Cloud Cost have no data (Negocio does): the simulators cannot reach the trapper. If the log shows `[sim-ot] !! trapper: Sin conexión con zabbix-server:10051: [Errno -3] Temporary failure in name resolution` ("no connection to"), the stack's server service has a different name. Find it with `docker network inspect <ZABBIX_NETWORK> --format '{{range .Containers}}{{.Name}} {{end}}'`, set it in `ZABBIX_TRAPPER_HOST` and redeploy. `./cliente/demo.sh check` reports it on the "trapper" line. If the send connects but says `failed: N`, check that `{$TRAPPER.ALLOWED_HOSTS}` includes the container's subnet.
- No traces: confirm that the proxy has "Data collection enabled" in its APM tab and that `OTEL_EXPORTER_OTLP_ENDPOINT` resolves inside the network (`zabbix-proxy-apm:4317`).
- `apm-hotel-production` does not appear: wait for the 5 min discovery, or force Execute now on the discovery of host `apm-discovery-test`.
- `demo.sh` cannot connect: check `CONTROL_URL`, that `CONTROL_PORT` is published and that `CONTROL_TOKEN` matches. `GET /salud` needs no token and is handy for testing reachability.

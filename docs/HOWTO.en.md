# How to deploy a demo on your own Zabbix 8.0

Short end-to-end path for someone who has never used this repository. Details and known errors are in [DESPLIEGUE-DOKPLOY.en.md](DESPLIEGUE-DOKPLOY.en.md); each demo's specifics are in `demos/<demo>/README.en.md`.

The repository was written in Spanish. The docs are translated, but file names, variable names, log lines and the demos' own screens are not. See [Spanish you will meet](#spanish-you-will-meet) at the end.

## 1. Check your Zabbix stack

The demos do not bring Zabbix. You need a Zabbix 8.0 stack running in Docker (Dokploy Compose project or plain Compose) with:

| Service name on the network | Port | Used for |
|---|---|---|
| `zabbix-server` | 10051 | Trapper data from the simulators |
| `zabbix-web` | 8080 | API (provisioning) |
| `zabbix-proxy-apm` | 4317 | OTLP/gRPC traces |
| `clickhouse` | 8123 | Trace storage, queried by the templates |

If your services have other names, that is fine: you set them in the variables in step 4.

Do these once, by hand:

1. Register the APM proxy as active and tick "Data collection enabled" in its APM tab.
2. Administration → Data source → APM: URL `http://clickhouse:8123`, database `zabbix`, ClickHouse user and password.
3. Create an API token for a Super admin user.
4. For every demo except `hotel`: configure `TelemetryProvider` on the Zabbix server. Without it the Telemetry query items return no data.

## 2. Pick a demo

| Demo | Folder | Web port (container) |
|---|---|---|
| Hotel | `demos/hotel` | 8000 webapp, 8090 pixel view |
| Airport | `demos/aeropuerto` | 8000 |
| Solar storm | `demos/tormenta` | 8000 |
| Stadium | `demos/estadio` | 8000 |
| Shopping mall | `demos/mall` | 8000 |

All of them also have a control service on container port 8091 (Bearer token). Do not publish it to the internet.

## 3. Find the Zabbix network name

On the Docker host:

```bash
docker network ls | grep zabbix
```

It is normally `<project>_default`. Then list the service names on it, to confirm the names from step 1:

```bash
docker network inspect <network> --format '{{range .Containers}}{{.Name}} {{end}}'
```

## 4. Fill in the environment

Take the demo's `.env.example` (its comments are in Spanish; the Variables table in the demo's `README.en.md` explains each one). The values you must set:

| Variable | Value |
|---|---|
| `ZABBIX_NETWORK` | The network from step 3 |
| `ZABBIX_API_TOKEN` | The Super admin token |
| `CH_PASSWORD` | The ClickHouse password |
| `CONTROL_TOKEN` | Any secret; generate one with `openssl rand -hex 24` |

Change these only if your service names differ: `ZABBIX_URL`, `ZABBIX_TRAPPER_HOST`, `OTEL_EXPORTER_OTLP_ENDPOINT`, `CH_URL`.

If the same Zabbix will receive more than one copy of a demo, give each its own `OTEL_SERVICE_NAMESPACE`.

## 5. Deploy

### With Dokploy

1. Create Project → Create Service → Compose.
2. Provider: the **Git** tab with this repository's https URL, branch `main`, Compose Path `./demos/<demo>/docker-compose.yml`.
3. Paste the filled `.env.example` into the Environment tab.
4. Press Deploy. The image is built from the repository; the first build takes a few minutes.
5. Optional: Domains → Add Domain for the web port from step 2 (Container Port is the internal one), then Deploy again.

### With plain Docker Compose

On the Docker host that runs Zabbix:

```bash
git clone https://github.com/fvilarnovo/zabbix-demos.git
```

```bash
cd zabbix-demos/demos/<demo>
```

```bash
cp .env.example .env
```

Edit `.env` as in step 4, then:

```bash
docker compose --env-file .env up -d --build
```

The web scene is on the host port set by `APP_PORT` (`HOTEL_PORT` and `PIXEL_PORT` for the hotel).

## 6. Verify

1. Container logs show the provisioning steps and end with `[supervisor] N procesos en marcha`.
2. Data collection → Hosts lists the demo's hosts.
3. About 5 minutes after the first traffic, the host `apm-<namespace>-<environment>` appears.
4. Monitoring → APM → Traces shows the demo's services, and the demo's dashboards have data.
5. From your own computer, run the pre-flight check:

   ```bash
   cd demos/<demo>/cliente
   ```

   ```bash
   cp demo.env.example demo.env
   ```

   Set `CONTROL_URL` (e.g. `http://<host>:<CONTROL_PORT>`) and `CONTROL_TOKEN` in `demo.env`, then:

   ```bash
   ./demo.sh check
   ```

If something is off, go to section 9 of [DESPLIEGUE-DOKPLOY.en.md](DESPLIEGUE-DOKPLOY.en.md) and the Troubleshooting part of the demo's README.

## 7. Run the demo

- Hotel: `./demo.sh act1|act2|act3 <mode>` and `./demo.sh reset`, or the bar in the pixel view. See `demos/hotel/README.en.md`.
- The other demos: open the web scene and press the number keys listed under Scenarios in the demo's README; `0` resets.

Provisioning is idempotent and runs on every container start. Set `PROVISION=0` to leave Zabbix untouched.

## Spanish you will meet

| You see | Meaning |
|---|---|
| `comun/` | common (shared code) |
| `demos/_plantilla/`, `nueva_demo.sh` | template, new demo |
| `cliente/` | client (presenter script) |
| `provisionar.py`, `exportar_zabbix.py` | provision, export |
| `procesos.json` (`nombre`) | processes (name) |
| `/estado`, `/salida`, `resumen.json` | state, output, summary |
| `*_CONTROLES`, `DASHBOARDS_PREFIJO`, `ESPERA_API_SEG` | controls, prefix, API wait in seconds |
| `aeropuerto`, `tormenta`, `estadio` | airport, storm, stadium |
| `N procesos en marcha` | N processes running |
| `Provisioning completo`, `terminado bien` | provisioning complete, finished OK |
| `!! ... la demo arranca igual` | error; the demo starts anyway |
| `Sin conexión con ...` | no connection to ... |
| `BIEN` / `MAL`, `Todo listo.` | OK / FAIL, all set |
| `/salud` | health endpoint |
| `corte`, `elevador`, `pagos-lentos`, `pagos-error` | power cut, elevator, slow payments, failing payments |
| `Negocio`, `Operación`, `Tablero ejecutivo` | business, operations, executive dashboard |

Host, dashboard and problem names in Zabbix, and the text inside the demo scenes, are also in Spanish. Each demo's `README.en.md` glosses the ones that matter.

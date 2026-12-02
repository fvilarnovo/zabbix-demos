# comun/

**English** | [Español](README.md)

(comun = common.) Generic pieces (Python 3.12, standard library only) shared by all demos. The source of truth is
this folder: `nueva_demo.sh` copies them to each new demo, and `demos/_plantilla/` keeps ready-made copies.
If you change something here, copy it again to the demos that need it.

| File | What it is | Where it ends up in the demo |
|---|---|---|
| `supervisor.py` | Container entry point. Runs `provision/provisionar.py` (if it exists and `PROVISION=1`) and launches the processes in `procesos.json` (path in `PROCESOS_JSON`) with a `[nombre]` prefix in the logs, restarting them after 3 s if they die. SIGTERM shuts everything down. Creates `$ESTADO_DIR` (`/estado`) and `/salida`. | `supervisor.py` |
| `zbx_sender.py` | Minimal Zabbix Trapper protocol client (`ZabbixSender.send_batch`), for simulators. | `zbx_sender.py` |
| `zabbix_api.py` | `crear_api(url, token, timeout=120)`, `esperar_api(url, espera_seg)` and `version(url)` for the JSON-RPC API. | `zabbix_api.py` |
| `provisionar.py` | Idempotent provisioning: waits for the API, sets the global macro `{$TRAPPER.ALLOWED_HOSTS}`, imports the `.yaml` files in `provision/export/` (templates, hosts, dashboards, the rest), runs `provision/post_provision.py` if it exists and writes `/salida/resumen.json`. | `provision/provisionar.py` |
| `exportar_zabbix.py` | Desktop tool (does not go into the container): exports Zabbix templates, hosts and dashboards to `templates_<demo>.yaml`, `hosts_<demo>.yaml`, `dashboards_<demo>.yaml`. | run from the repo root |

## procesos.json

List of processes the supervisor launches:

    [{"nombre": "app", "cmd": ["python3", "-m", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"],
      "cwd": "opcional, relativo a /srv", "env": {"VAR": "opcional"}}]

(`nombre` = name, `opcional, relativo a /srv` = optional, relative to /srv, `opcional` = optional.)

`cmd`, `cwd` and the `env` values accept `${VAR}` from the container environment. The supervisor sets
`ESTADO_DIR=/estado` and `PYTHONUNBUFFERED=1` if they do not exist.

## Variables

- `provisionar.py`: `ZABBIX_URL` and `ZABBIX_API_TOKEN` (required), `TRAPPER_ALLOWED`, `DASHBOARDS_PREFIJO`
  (empty = do not list dashboards), `ESPERA_API_SEG` (300).
- `exportar_zabbix.py`: `ZABBIX_URL`, `ZABBIX_API_TOKEN`; `--demo`, `--templates`, `--hosts`, `--dashboards`, `--salida`.
- `post_provision.py` (specific to each demo) receives the same environment and can import `zabbix_api` (it lives in `/srv`).

## Use with the template

    ./nueva_demo.sh mi-demo      # copies demos/_plantilla and refreshes the comun/ pieces

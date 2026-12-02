# Zabbix 8.0 demo template

**English** | [Español](README.md)

Minimal, working demo: a single container with a FastAPI app instrumented with OpenTelemetry (traces to the Zabbix APM proxy) and the Zabbix provisioning at startup. It is deployed with Dokploy alongside the Zabbix stack.
The generic pieces (`supervisor.py`, `zbx_sender.py`, `zabbix_api.py`, `provision/provisionar.py`) are copies of
`comun/`: do not edit them here, change them in `comun/`.

## Create a new demo

From the repository root:

    ./nueva_demo.sh mi-demo

It creates `demos/mi-demo/` with `PLANTILLA` replaced by `mi-demo` and the `comun/` pieces updated.

## What to fill in

Search for `TODO` in the new demo:

- `app/main.py`: the real app (or add more processes in `procesos.json`: simulators, loads...).
- `procesos.json`: table of processes launched by the supervisor (`nombre`, `cmd`, `cwd` and `env` optional; `${VAR}` from the environment).
- `provision/export/`: YAML exported with `comun/exportar_zabbix.py` (templates, hosts, dashboards).
- `provision/post_provision.py`: demo-specific steps (macros, CEP rules, users).
- `.env.example` and `docker-compose.yml`: the demo's own variables and ports.
- `requirements.txt`: the app's dependencies.

## Test locally without Docker

    ESTADO_DIR=/tmp/est PROVISION=0 PROCESOS_JSON=procesos.json python3 supervisor.py

## Deployment

The Dokploy steps are in [docs/DESPLIEGUE-DOKPLOY.en.md](../../docs/DESPLIEGUE-DOKPLOY.en.md).

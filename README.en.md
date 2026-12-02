# zabbix-demos

**English** | [Español](README.md)

Zabbix 8.0 demo packages, deployed with Dokploy as Compose projects.

New here and just want a demo running on your own Zabbix? Start with [docs/HOWTO.en.md](docs/HOWTO.en.md).

Each demo lives in `demos/<name>/` and ships:

- `docker-compose.yml`: the demo's services.
- `.env.example`: the variables, to paste into Dokploy → Environment.
- `README.md` / `README.en.md`: the deployment guide for that demo.

The demos do not include Zabbix. They join the Docker network of an already deployed Zabbix 8.0 stack: server, frontend, proxy with the APM collector, ClickHouse and MCP server. Each demo is a single container: a supervisor provisions Zabbix at startup and launches the demo's processes.

Besides the demo catalog, the repository contains:

- `docs/DESPLIEGUE-DOKPLOY.en.md`: the step-by-step Dokploy deployment procedure, with the known errors.
- `comun/` ("common"): the generic pieces (supervisor, trapper client, API client, Zabbix provisioning and export).
- `demos/_plantilla/` ("template") and `nueva_demo.sh` ("new demo"): the starting point for a new demo.

## Available demos

| Demo | What it shows |
|---|---|
| [`demos/hotel/`](demos/hotel/README.en.md) | Hotel Gran Zabbix 8.0, in a single container: instrumented webapp (APM and KPIs), OT simulators with CEP correlation, FinOps, pixel art view and controls for the acts |
| [`demos/aeropuerto/`](demos/aeropuerto/README.en.md) | Aeropuerto Forum: a 3D airport terminal where you trigger failures to see Zabbix 8.0 OT, CEP and APM over simulated data and real traces |
| [`demos/tormenta/`](demos/tormenta/README.en.md) | Solar storm: a nuclear power plant and a satellite in pixel art, floor by floor; CEP finds the common cause across the satellite, the power grid, the reactor and APM |
| [`demos/estadio/`](demos/estadio/README.en.md) | Estadio Zabbix: match night in pixel art, with stands, gates, ticket office, club store, LED signage and electrical room; CEP separates three incidents (blackout, ticket database and commercial switchboard), each with its cause and symptoms |
| [`demos/mall/`](demos/mall/README.en.md) | Plaza Zabbix: a shopping mall in pixel art, with escalators, automatic doors, air conditioning, cameras, parking and generator; CEP separates four incidents (blackout, chiller, security network and escalator), each with its cause and symptoms |

## Adding another demo

```bash
./nueva_demo.sh <name>
```

Creates `demos/<name>/` from the template, with the current version of the `comun/` pieces and a minimal instrumented app that already sends traces. Then:

1. Replace the sample app with the demo's own and adjust `procesos.json` (one process per service or simulator).
2. Export its Zabbix configuration with `comun/exportar_zabbix.py` into `provision/export/`; demo-specific steps (macros, CEP rules, users) go in `provision/post_provision.py`.
3. Fill in the demo's `.env.example` and `README.md`.
4. Deploy following `docs/DESPLIEGUE-DOKPLOY.en.md` and add the demo to the table above.

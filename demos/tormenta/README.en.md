# Solar storm: Central Zabbix and ZABBIXSAT-1

**English** | [Español](README.md)

A nuclear power plant and an observation satellite, in pixel art and in floor-by-floor cutaway. A geomagnetic storm hits both at once and Zabbix 8.0 CEP finds the common cause among symptoms from different domains: the satellite, the power grid, GPS time, the reactor and an APM-instrumented service.

The story is inspired by the May 2024 storm: alarms for induced current in transformers, a nuclear plant that reduced power by procedure, and satellites with drag and errors. Everything is simulated and fictional: there is no data from any real plant or satellite. The image requests do generate real OpenTelemetry traces.

A single container runs the scene, three instrumented services, the load generator, the simulator, the control and the provisioning. To deploy it, follow `docs/DESPLIEGUE-DOKPLOY.en.md`.

## The scene

| Band | What it shows |
|---|---|
| Sky | ZABBIXSAT-1 in orbit, auroras during the storm, ground station antenna tracking the satellite, high-voltage line |
| Top floor | Turbine, generator (MW to the grid) and main transformer, with sparks from the induced current |
| Middle floor | Control room with the alarm panel, data diode (data only leaves the control network), data center with the Zabbix problems screen, which shows the cause and the symptoms CEP flagged |
| Bottom floor | Reactor vessel with the control rods entering from below and spent fuel pool with Cherenkov glow |

Click on the satellite: it requests an image through the whole chain of services and shows the result on a sign. Click on the reactor, the turbine, the transformer, the pool, the diode, the alarm panel or the Zabbix screen: a sign with its data.

## Scenarios

| Key | Action | What you see in Zabbix |
|---|---|---|
| 1 | G4 geomagnetic storm | CEP: the Kp index is the cause; eight symptoms in the satellite, the plant, the ground station and APM |
| 2 | Pool pump B tripped | A separate incident: the pump is the cause and the temperature, its symptom. It does not join the storm |
| 0 | Reset | Everything returns to normal and the CEP windows are closed |

The storm is a fixed timeline, with the cause always first. Trigger names are the literal Zabbix names (Spanish), with a gloss in parentheses:

| Second | Event | Trigger |
|---|---|---|
| 0 | Kp rises to 8 | Clima espacial: tormenta geomagnética (Kp ≥ 7) (Space weather: geomagnetic storm (Kp ≥ 7)) |
| 10 | Radiation errors on the satellite | ZABBIXSAT-1: errores por radiación altos (ZABBIXSAT-1: high radiation errors) |
| 25 | The star tracker loses lock | ZABBIXSAT-1: sensor de estrellas sin enganche (ZABBIXSAT-1: star tracker without lock) |
| 40 | The plant's GPS time drifts | Planta TI: desfase de la hora GPS (IT plant: GPS time offset) |
| 55 | Induced current in the transformer | Transformador principal: corriente inducida alta (Main transformer: high induced current) |
| 70 | Rods are inserted: power drops to 70 % | Reactor: potencia reducida por procedimiento (Reactor: power reduced by procedure) |
| 85 | The transformer oil heats up | Transformador principal: temperatura alta (Main transformer: high temperature) |
| 90 | The downlink degrades | Estación terrena: enlace de bajada degradado (Ground station: degraded downlink) |
| ~140 | Image requests fail | APM planificador: tasa de errores alta (Telemetry query) (APM planner: high error rate (Telemetry query)) |

Measured in the lab: the storm opens 1 cause and 8 symptoms in a single incident; the pump, with the storm active, opens a separate incident. After the reset, almost everything resolves in 20 s and the APM problem in about 80 s.

## Variables

The commented variables are in `.env.example`. The required ones are `ZABBIX_NETWORK`, `OTEL_EXPORTER_OTLP_ENDPOINT`, `ZABBIX_URL`, `ZABBIX_API_TOKEN` and `CONTROL_TOKEN`.

The Zabbix server needs `TelemetryProvider` configured: without it, the Telemetry query items return no data.

## Ports

| Internal | Default host | Use | Domain |
|---|---|---|---|
| 8000 | `APP_PORT` (8097) | Pixel art scene | Yes |
| 8091 | `CONTROL_PORT` (8098) | Control with Bearer token | No |

The scene does not ask for a password and can trigger failures. With `TORMENTA_CONTROLES=0` it is view-only.

## Zabbix objects

- Hosts with the prefix `Tormenta - `: Clima espacial (Space weather), ZABBIXSAT-1, Estación terrena (Ground station), Planta reactor (Plant reactor), Planta eléctrica (Plant electrical), Planta piscina (Plant pool), Planta TI (Plant IT), Negocio (Business) and APM discovery.
- `apm-<namespace>-<entorno>` (`<entorno>` = environment) is created by the discovery when traces arrive (visible name `APM <namespace> (<entorno>)`). Nothing depends on that host to start up.
- KPIs from the traces in "Tormenta KPIs by ClickHouse"; p95 and errors in "Tormenta APM by Telemetry query".
- Two CEP rules with the prefix `Tormenta:`, created by `provision/post_provision.py`. They group by the tags `exposicion` (space weather; literally "exposure") and `circuito` (pool; literally "circuit").
- Dashboards: "Tablero ejecutivo · Tormenta" (Executive dashboard · Storm) and "Tormenta · Planta y satélite" (Storm · Plant and satellite) (pages Planta (Plant), Satélite y clima espacial (Satellite and space weather), Servicios y APM (Services and APM)). The APM views assume `OTEL_SERVICE_NAMESPACE=tormenta`.

Events carry `demo=tormenta` and their own tags, so they do not enter the rules of other demos.

## Questions via MCP

1. How much energy are we delivering and how much do we bill per hour?
2. Why did the reactor power drop?
3. What do the satellite and the plant have in common?
4. Does the pool pump have anything to do with the storm?
5. How much temperature margin does the pool have left?

## Verification

1. In the logs: `Provisioning completo` (provisioning complete) and `8 procesos en marcha` (8 processes running).
2. Copy `cliente/demo.env.example` to `cliente/demo.env`, fill it in and run `cliente/demo.sh check`.
3. `apm-<namespace>-<entorno>` appears and there are traces in APM → Traces.

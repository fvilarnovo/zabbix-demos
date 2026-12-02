# Aeropuerto Forum

**English** | [Español](README.md)

3D airport terminal to demonstrate Zabbix 8.0 OT, CEP and APM. The presenter triggers failures by touching objects in the scene and watches how Zabbix reacts. The whole operation is simulated and reaches Zabbix through trapper; the check-in traces are real OpenTelemetry.

A single container runs the 3D web app, four instrumented services, the load generator, the simulator, the control and the provisioning. To deploy it, follow `docs/DESPLIEGUE-DOKPLOY.en.md`.

## Variables

The commented variables are in `.env.example`. The required ones are `ZABBIX_NETWORK`, `OTEL_EXPORTER_OTLP_ENDPOINT`, `ZABBIX_URL`, `ZABBIX_API_TOKEN` and `CONTROL_TOKEN`.

The Zabbix server needs `TelemetryProvider` configured: without it, the Telemetry query items return no data.

## Ports

| Internal | Default host | Use | Domain |
|---|---|---|---|
| 8000 | `APP_PORT` (8095) | 3D scene | Yes |
| 8091 | `CONTROL_PORT` (8096) | Control with Bearer token | No |

The scene does not ask for a password and can trigger failures. With `AEROPUERTO_CONTROLES=0` it is view-only.

## Scenarios

| Key | Action | What you see in Zabbix |
|---|---|---|
| Click on a passenger | Real check-in | Trace `kiosco` (kiosk), `reservas` (bookings), `pasajes` (tickets), `equipaje` (baggage) in the APM menu |
| 1 | Belt overcurrent | OT and CEP: the belt is the cause; accumulation, queues and delays are symptoms |
| 2 / 3 | `pasajes` with errors / slow | APM: errors or latency in `pasajes`; the queue grows with no OT failure |
| 4 | Scanner out of service | OT: the scanner goes down and the security queue grows |
| 5 / 6 | Jet bridge (manga) / UPS | OT: equipment problem |
| 7 | Peak hour | More load, no problems |
| 8 | Repeated delays | CEP: three delays become a single problem |
| 9 | Flight with no departure | CEP: expected event missing |
| 0 | Reset | Everything returns to normal and the CEP window is closed |

## Zabbix objects

- Fixed hosts with the prefix `Aeropuerto - `: Terminal, Cinta 1 (Belt 1), Scanner 1 to 3, Manga 1 to 3 (Jet bridge 1 to 3), UPS T1, Negocio (Business) and APM discovery.
- `apm-<namespace>-<entorno>` (`<entorno>` = environment) is created by the discovery when traces arrive. Nothing depends on that host to start up.
- KPIs from the traces in "Aeropuerto KPIs by ClickHouse"; p95 and errors in "Aeropuerto APM by Telemetry query".
- Three CEP rules with the prefix `Aeropuerto:`, created by `provision/post_provision.py`.
- Dashboards: "Tablero ejecutivo · Aeropuerto" (Executive dashboard · Airport) and "Aeropuerto · Terminal" (pages Operación (Operations), Equipos e infraestructura (Equipment and infrastructure), Servicios y APM (Services and APM)). The per-service views assume `OTEL_SERVICE_NAMESPACE=aeropuerto` and fill in once the APM host appears.

Events carry `demo=aeropuerto` and their own tags, so they do not enter the rules of other demos.

## Verification

1. In the logs: `Provisioning completo` (provisioning complete) and `9 procesos en marcha` (9 processes running).
2. Copy `cliente/demo.env.example` to `cliente/demo.env`, fill it in and run `cliente/demo.sh check`.
3. `apm-<namespace>-<entorno>` appears and there are traces in APM → Traces.

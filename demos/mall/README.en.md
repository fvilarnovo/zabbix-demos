# Plaza Zabbix: a shopping mall at peak hour

**English** | [Español](README.md)

A pixel-art, side-cutaway shopping mall: the rooftop with the air-conditioning chillers, three levels of shops joined by four escalators, the automatic doors at the entrance and, in the basement, the parking lot with its barrier, the generator, the UPS and the security network. Four different failures can happen at the same time, and Zabbix 8.0 CEP separates each one into its own incident, with its cause and its symptoms, even though they span power, climate, vertical transport, security, business and APM-instrumented services.

Everything is simulated and fictional: Plaza Zabbix does not exist and there are no real sensors or equipment. Parking exits and gift card sales do generate real OpenTelemetry traces.

A single container runs the scene, four instrumented services, the load generator, the simulator, the control service and the provisioning. To deploy it, follow `docs/DESPLIEGUE-DOKPLOY.en.md`.

## The scene

| Band | What it shows |
|---|---|
| Rooftop | The two chillers with their fans, the mall sign, and the status of the systems and of the business |
| Level 2 | Food court and cinema |
| Level 1 | Electronics and sports |
| Ground floor | Automatic doors, supermarket, customer service desk and café |
| Atrium | Four escalators with their passengers, and the thermostat of each level |
| Basement | Parking lot with the exit barrier, the license plate reading camera and the queue of cars; technical room with the generator, the UPS, the security network rack and the Zabbix problems screen, which shows the cause and the symptoms flagged by CEP |

On each level you can see the air-conditioning vents and the security cameras with their status light.

Click the parking exit or the service desk: a real operation through the services, with its result in a sign. Click an escalator, the chillers, the doors, a level, the parking lot, the generator, the UPS, the rack or the Zabbix screen: a sign with its data.

## Scenarios

| Key | Action | What is seen in Zabbix |
|---|---|---|
| 1 | Power grid outage | CEP: the grid is the cause; UPS, emergency lighting, stopped escalators and chillers, doors in manual mode and the generator autonomy are its symptoms |
| 2 | Chiller 1 tripped by high pressure | CEP: the chiller is the cause; the overload of chiller 2, the chilled water and the temperature of levels 2 and 1 are its symptoms |
| 3 | Security PoE switch not responding | CEP: the switch is the cause; cameras, recording, plate reading, queue at the exit and APM errors of the parking lot are its symptoms |
| 4 | Escalator 2 motor overheated | CEP: the motor is the cause; the thermal protection stop and the overload of escalator 1 are its symptoms |
| 0 | Reset | Everything returns to normal and the CEP windows are closed |

The four scenarios can be combined: each one ends up in its own incident.

The blackout is a fixed timeline, with the cause always first:

| Second | Event | Trigger |
|---|---|---|
| 0 | Grid supply drops | `Energía: sin suministro de la red externa` (Power: no external grid supply) |
| 8 | The UPS switches to battery; lighting goes to emergency | `UPS: en batería` (UPS: on battery) · `Iluminación: modo de emergencia` (Lighting: emergency mode) |
| 12 | Escalators and chillers stop | `Escaleras mecánicas: detenidas` (Escalators: stopped) · `Aire acondicionado: chillers detenidos` (Air conditioning: chillers stopped) |
| 15 | The automatic doors are left open, in manual | `Puertas automáticas: en modo manual` (Automatic doors: in manual mode) |
| 20 | Generator starts, with low fuel | `Generador: autonomía menor a 45 min` (Generator: autonomy under 45 min) |
| 30 | The UPS returns to line power and the doors go back to automatic | `UPS: en batería` (UPS: on battery) and `Puertas automáticas: en modo manual` (Automatic doors: in manual mode) resolve on their own |

The escalators and chillers are not essential load: they stay stopped until the grid returns. In a short outage the temperature rises, but the building's inertia does not take it to the comfort threshold.

Measured in the lab, at speed 1:

| Scenario | Incident | Cause visible in | Last symptom in | Recovery after reset |
|---|---|---|---|---|
| 1 Blackout | 1 cause and 4 symptoms open (UPS and doors open and resolve on their own when the generator starts) | 4 s | 24 s | 5 s |
| 2 Chiller | 1 cause and 4 symptoms | 4 s | 68 s (level 1 temperature) | 20 s |
| 3 Security network | 1 cause and 6 symptoms | 4 s | 64 s (plate reading APM) | 85 s |
| 4 Escalator | 1 cause and 2 symptoms | 4 s | 28 s | 10 s |

With all four active at once there are four separate incidents, no stray problems, and everything resolves in about 90 s. In that combination the blackout also stops chiller 2 and escalator 1, so their overload symptoms do not appear. The APM problems from Telemetry query are the last to open and the last to close.

## Variables

The commented variables are in `.env.example`. The required ones are `ZABBIX_NETWORK`, `OTEL_EXPORTER_OTLP_ENDPOINT`, `ZABBIX_URL`, `ZABBIX_API_TOKEN` and `CONTROL_TOKEN`.

| Variable | Default | Purpose |
|---|---|---|
| `ZABBIX_NETWORK` | (required) | Docker network of the Zabbix stack |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | (required) | APM collector of the Zabbix proxy, with `http://` |
| `OTEL_EXPORTER_OTLP_PROTOCOL` | `grpc` | `http/protobuf` only for an OTel collector |
| `OTEL_SERVICE_NAMESPACE` | `mall` | One namespace per deployment: it defines the host `apm-<namespace>-<environment>` |
| `OTEL_DEPLOYMENT_ENVIRONMENT` | `production` | Environment of the traces |
| `ZABBIX_TRAPPER_HOST`, `ZABBIX_TRAPPER_PORT` | `zabbix-server`, `10051` | Destination of the simulator's trappers |
| `ZABBIX_URL`, `ZABBIX_API_TOKEN` | (required) | Zabbix API and a Super admin token |
| `PROVISION` | `1` | `0` to not touch Zabbix at startup |
| `CH_URL`, `CH_USER`, `CH_PASSWORD` | `http://clickhouse:8123/`, `zabbix`, empty | ClickHouse as seen by the Zabbix server |
| `TRAPPER_ALLOWED` | private subnets | From which IPs the trapper items accept data (shared global macro) |
| `DASHBOARDS_PREFIJO` | `Mall` | Dashboards listed in `/salida/resumen.json` |
| `CONTROL_TOKEN` | (required) | Token of the control service |
| `MALL_CONTROLES` | `1` | `0` leaves the scene view-only |
| `APP_PORT`, `CONTROL_PORT` | `8101`, `8102` | Host ports |

The Zabbix server needs `TelemetryProvider` configured: without it, the Telemetry query items return no data.

## Ports

| Internal | Default host port | Use | Domain |
|---|---|---|---|
| 8000 | `APP_PORT` (8101) | Pixel-art scene | Yes |
| 8091 | `CONTROL_PORT` (8102) | Control with Bearer token | No |

The scene asks for no password and can trigger failures. With `MALL_CONTROLES=0` it is view-only.

## Objects in Zabbix

- Hosts prefixed `Mall - `: Energía (Power), Clima (Climate), Escaleras (Escalators), Puertas (Doors), Seguridad (Security), Estacionamiento (Parking), Negocio (Business) and APM discovery.
- `apm-<namespace>-<environment>` is created by the discovery when traces arrive (visible name `APM <namespace> (<environment>)`). Nothing depends on that host to start up.
- Instrumented services: `estacionamiento` (parking), `lpr` (license plate reading), `giftcards` (gift cards) and `caja` (checkout).
- KPIs from the traces in "Mall KPIs by ClickHouse"; p95 and errors in "Mall APM by Telemetry query".
- Four CEP rules prefixed `Mall:`, created by `provision/post_provision.py`. They group by the tags `alimentacion` (power supply), `clima` (climate), `seguridad` (security) and `transporte` (transport), and each one has its own reset event (`mall.cep.reinicio[<tag>]`; `reinicio` = reset).
- Dashboards: "Tablero ejecutivo · Mall" (Executive board · Mall) and "Mall · Operación e infraestructura" (Mall · Operations and infrastructure) (pages Clima y energía (Climate and power), Escaleras y puertas (Escalators and doors), Seguridad y estacionamiento (Security and parking), Servicios y APM (Services and APM)). The APM views assume `OTEL_SERVICE_NAMESPACE=mall`.

Events carry `demo=mall` and their own tags, so they do not fall into the rules of other demos.

## MCP questions

1. How many people are in the mall and how much are we selling per hour?
2. Why is it hot in the food court?
3. How much autonomy does the generator have left?
4. Why is there a queue at the parking exit?
5. Is the stopped escalator related to the blackout?
6. How many cameras are online and is it recording?

## Verification

1. In the logs: `Provisioning completo` (provisioning complete) and `9 procesos en marcha` (9 processes running).
2. Copy `cliente/demo.env.example` to `cliente/demo.env`, fill it in and run `cliente/demo.sh check`.
3. `apm-<namespace>-<environment>` appears and there are traces in APM → Traces.

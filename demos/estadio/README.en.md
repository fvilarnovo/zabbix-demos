# Estadio Zabbix: Zabbix FC match night

**English** | [Español](README.md)

A pixel-art, side-cutaway football stadium in the middle of a match night: the stands, the pitch with its LED perimeter boards, the gates, the ticket office, the club's official store and, underground, the electrical room and the control center. Three different failures can happen at the same time, and Zabbix 8.0 CEP separates each one into its own incident, with its cause and its symptoms, even though they span power, screens, operations, business and APM-instrumented services.

Everything is simulated and fictional: Zabbix FC, Deportivo Downtime and the stadium do not exist, and there are no real sensors or equipment. Ticket purchases, turnstile passes and store sales do generate real OpenTelemetry traces.

A single container runs the scene, four instrumented services, the load generator, the simulator, the control service and the provisioning. To deploy it, follow `docs/DESPLIEGUE-DOKPLOY.en.md`.

## The scene

| Band | What it shows |
|---|---|
| Sky | Floodlight towers, giant screen with the scoreboard, status of the systems and of the business |
| Stadium | Stands with the crowd (it cheers the goals and lights up phones if the power goes out), LED perimeter boards with the advertising, and the pitch with the match |
| Services ring | North gate with the queue and the turnstiles, ticket office, Zabbix FC official store with its payment terminals, and the stadium TVs |
| Technical basement | Electrical room (utility feed, lighting panels, screens, commercial and services panels, UPS and generator) and control center with the Zabbix problems screen, which shows the cause and the symptoms flagged by CEP |

Click the ticket office, the turnstiles or the store: a real operation through the services, with its result in a sign. Click the stands, the pitch, the LED boards, the giant screen, the floodlights, the utility feed, the panels, the UPS, the generator or the Zabbix screen: a sign with its data.

## Scenarios

| Key | Action | What is seen in Zabbix |
|---|---|---|
| 1 | Power grid outage | CEP: the grid is the cause; UPS, floodlights, LED boards, giant screen, TVs and advertising are its symptoms |
| 2 | Ticketing database not responding | CEP: the database is the cause; turnstile rejections, stopped entry, long queue and APM errors in the gates and ticket office are its symptoms |
| 3 | Commercial panel breaker tripped | CEP: the breaker is the cause; payment terminals, sales and APM errors of the store are its symptoms |
| 0 | Reset | Everything returns to normal and the CEP windows are closed |

The three scenarios can be combined: each one ends up in its own incident.

The blackout is a fixed timeline, with the cause always first:

| Second | Event | Trigger |
|---|---|---|
| 0 | Grid supply drops | `Energía: sin suministro de la red externa` (Power: no external grid supply) |
| 10 | The UPS switches to battery | `UPS: en batería` (UPS: on battery) |
| 15 | Floodlights go out: the match stops | `Iluminación: nivel bajo en la cancha` (Lighting: low level on the pitch) |
| 25 | LED boards and giant screen go out | `Cartelería LED: segmentos apagados` (LED boards: segments off) · `Pantalla gigante: apagada` (Giant screen: off) |
| 30 | Advertising stops billing | `Publicidad: sin emisión de anuncios` (Advertising: no ads being broadcast) |
| 35 | The TVs go offline | `TVs del estadio: fuera de línea` (Stadium TVs: offline) |
| 50 | Generator starts: emergency lighting at 50 % | The pitch stays under the threshold; the screens are not essential load and stay off |
| 60 | The UPS returns to line power and recharges | `UPS: en batería` (UPS: on battery) is resolved |

Measured in the lab, at speed 1:

| Scenario | Incident | Cause visible in | Last symptom in | Recovery after reset |
|---|---|---|---|---|
| 1 Blackout | 1 cause and 5 symptoms open (the UPS opens and resolves on its own when the generator starts) | 4 s | 36 s | 10 s |
| 2 Ticketing database | 1 cause and 5 symptoms | 4 s | 68 s (ticket office APM) | 75 s |
| 3 Commercial panel | 1 cause and 3 symptoms | 4 s | 52 s (store APM) | 90 s |

With all three active at once there are three separate incidents, no stray problems, and everything resolves in about 90 s. The APM problems from Telemetry query are the last to open and the last to close.

Each CEP rule has its own reset event (`est.cep.reinicio[alimentacion]`, `[flujo]` and `[circuito]`; `reinicio` = reset, `alimentacion` = power supply, `flujo` = flow, `circuito` = circuit): a single event carrying the three tags only closes the window of the first rule, and the following failures would remain as symptoms of an already resolved cause.

## Variables

The commented variables are in `.env.example`. The required ones are `ZABBIX_NETWORK`, `OTEL_EXPORTER_OTLP_ENDPOINT`, `ZABBIX_URL`, `ZABBIX_API_TOKEN` and `CONTROL_TOKEN`.

| Variable | Default | Purpose |
|---|---|---|
| `ZABBIX_NETWORK` | (required) | Docker network of the Zabbix stack |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | (required) | APM collector of the Zabbix proxy, with `http://` |
| `OTEL_EXPORTER_OTLP_PROTOCOL` | `grpc` | `http/protobuf` only for an OTel collector |
| `OTEL_SERVICE_NAMESPACE` | `estadio` | One namespace per deployment: it defines the host `apm-<namespace>-<environment>` |
| `OTEL_DEPLOYMENT_ENVIRONMENT` | `production` | Environment of the traces |
| `ZABBIX_TRAPPER_HOST`, `ZABBIX_TRAPPER_PORT` | `zabbix-server`, `10051` | Destination of the simulator's trappers |
| `ZABBIX_URL`, `ZABBIX_API_TOKEN` | (required) | Zabbix API and a Super admin token |
| `PROVISION` | `1` | `0` to not touch Zabbix at startup |
| `CH_URL`, `CH_USER`, `CH_PASSWORD` | `http://clickhouse:8123/`, `zabbix`, empty | ClickHouse as seen by the Zabbix server |
| `TRAPPER_ALLOWED` | private subnets | From which IPs the trapper items accept data (shared global macro) |
| `DASHBOARDS_PREFIJO` | `Estadio` | Dashboards listed in `/salida/resumen.json` |
| `CONTROL_TOKEN` | (required) | Token of the control service |
| `ESTADIO_CONTROLES` | `1` | `0` leaves the scene view-only |
| `APP_PORT`, `CONTROL_PORT` | `8099`, `8100` | Host ports |

The Zabbix server needs `TelemetryProvider` configured: without it, the Telemetry query items return no data.

## Ports

| Internal | Default host port | Use | Domain |
|---|---|---|---|
| 8000 | `APP_PORT` (8099) | Pixel-art scene | Yes |
| 8091 | `CONTROL_PORT` (8100) | Control with Bearer token | No |

The scene asks for no password and can trigger failures. With `ESTADIO_CONTROLES=0` it is view-only.

## Objects in Zabbix

- Hosts prefixed `Estadio - `: Energía (Power), Tableros (Panels), Iluminación (Lighting), Pantallas (Screens), Accesos (Gates), Boletería (Ticket office), Tienda (Store), Negocio (Business) and APM discovery.
- `apm-<namespace>-<environment>` is created by the discovery when traces arrive (visible name `APM <namespace> (<environment>)`). Nothing depends on that host to start up.
- Instrumented services: `accesos` (turnstiles), `boleteria` (ticket office), `tienda` (store) and `cobros` (payments).
- KPIs from the traces in "Estadio KPIs by ClickHouse"; p95 and errors in "Estadio APM by Telemetry query".
- Three CEP rules prefixed `Estadio:`, created by `provision/post_provision.py`. They group by the tags `alimentacion` (power grid), `flujo` (public entry) and `circuito` (commercial panel).
- Dashboards: "Tablero ejecutivo · Estadio" (Executive board · Estadio) and "Estadio · Operación e infraestructura" (Estadio · Operations and infrastructure) (pages Público y accesos (Crowd and gates), Energía e iluminación (Power and lighting), Pantallas y tienda (Screens and store), Servicios y APM (Services and APM)). The APM views assume `OTEL_SERVICE_NAMESPACE=estadio`.

Events carry `demo=estadio` and their own tags, so they do not fall into the rules of other demos.

## MCP questions

1. How many people are in the stadium and how much are we billing per hour?
2. Why did the match stop?
3. How much autonomy does the UPS have left and how much fuel does the generator have?
4. Why is there a queue at the gates?
5. Is the store being unable to charge related to the blackout?
6. How many tickets did we sell today and how much did the store take in?

## Verification

1. In the logs: `Provisioning completo` (provisioning complete) and `9 procesos en marcha` (9 processes running).
2. Copy `cliente/demo.env.example` to `cliente/demo.env`, fill it in and run `cliente/demo.sh check`.
3. `apm-<namespace>-<environment>` appears and there are traces in APM → Traces.

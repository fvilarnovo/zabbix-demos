# Hotel demo provisioning

**English** | [Español](README.md)

Idempotent script that leaves a Zabbix 8.0 ready for the demo (it can run on every startup):
it waits for the API, creates/updates the global macro `{$TRAPPER.ALLOWED_HOSTS}`, imports templates, hosts and dashboards,
sets the ClickHouse macros, fixes trapper items, creates the CEP rules, optionally creates the read-only MCP
user, forces the APM discovery and writes `/salida/resumen.json`. It exits with code 0 only if everything went well.

## How it runs

- In the `hotel-demo` container: `supervisor.py` runs it at startup if `PROVISION=1`. If it fails, it logs it
  (`[provision] !! ...`) and the demo starts anyway. The variables are those of `.env.example`.
- By hand: from any machine with Python 3 and access to the Zabbix API.

## Variables

| Variable | Default | Description |
|---|---|---|
| `ZABBIX_URL` | (required) | e.g. `http://zabbix-web:8080/api_jsonrpc.php` |
| `ZABBIX_API_TOKEN` | (required) | Super admin token |
| `CH_URL` | `http://clickhouse:8123/` | ClickHouse HTTP |
| `CH_USER` | `zabbix` | ClickHouse user |
| `CH_PASSWORD` | empty | ClickHouse password |
| `TRAPPER_ALLOWED` | `10.0.0.0/8,172.16.0.0/12,192.168.0.0/16` | value of `{$TRAPPER.ALLOWED_HOSTS}` |
| `OTEL_SERVICE_NAMESPACE` | `hotel` | OTel namespace (`{$APM.NAMESPACE.MATCHES}`) |
| `PROVISION_MCP_USER` | `0` | `1` creates the user `demo-hotel` and its token |
| `MCP_TOKEN_FILE` | `/salida/zabbix_mcp_demo_token` | where the MCP token is saved (never printed) |
| `ESPERA_API_SEG` | `300` | maximum seconds to wait for the API |

## Directly with Python

Standard library only. From a machine with Python 3 and access to the API:

```sh
ZABBIX_URL=https://127.0.0.1/api_jsonrpc.php ZABBIX_API_TOKEN=... python3 provisionar.py
```

Note: if `/salida` is not writable, `resumen.json` is created at that path; adjust it or create the folder with permissions.
`importar_zabbix.py` still works on its own (it only imports), as do `crear_cep_hotel.py` and `crear_usuario_mcp.py`.

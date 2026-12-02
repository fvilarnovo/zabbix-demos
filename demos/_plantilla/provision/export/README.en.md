# export/

**English** | [Español](README.md)

The Zabbix YAML exports that `provisionar.py` imports when the container starts go here
(`templates_*.yaml`, `hosts_*.yaml`, `dashboards_*.yaml`; order: templates, hosts, dashboards, the rest).

They are generated with `comun/exportar_zabbix.py` from the repository root:

    ZABBIX_URL=https://IP/api_jsonrpc.php ZABBIX_API_TOKEN=xxxx python3 comun/exportar_zabbix.py \
        --demo PLANTILLA --templates "Template A,Template B" --hosts "Host X" --dashboards "Dashboard 1" \
        --salida demos/PLANTILLA/provision/export

TODO: export and save the demo's YAML files here.

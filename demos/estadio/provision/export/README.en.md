# export/

**English** | [Español](README.md)

Zabbix YAML that `provisionar.py` imports when the container starts (order: templates, hosts, dashboards).
They are generated from a Zabbix where the demo already exists, with `comun/exportar_zabbix.py`.
The CEP rules do not go here: `provision/post_provision.py` creates them.

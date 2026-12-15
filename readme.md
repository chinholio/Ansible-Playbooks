Ansible playbook collection for day to day configurations.

Cisco ASA
- ACL Configuration
- VPN Profile Creation
- Site 2 Site VPN Setup

## Itential Gateway 5 services

Platform directories: `cisco-ios`, `cisco-nxos`, `f5os`, `f5-bigip`, `checkpoint-gaia`.
Each service lives in `<platform>/<service>/` and contains:

- `playbook.yml` - the playbook
- `decorator.json` - JSON Schema (2020-12) for the service arguments
- `requirements.yml` / `requirements.txt` - Ansible collections / Python packages
- `README.md` - arguments, example extra vars and output

`gateway-import.yml` lists every service and decorator for import into Gateway 5.

Conventions:
- The device is passed as arguments (`device_host`, `device_username`, `device_password`, ...) and added to an in-memory inventory, so no inventory file is needed.
- Every playbook finishes by printing an `itential_output` object (`status`, `device`, `task`, `changed`, `data`; `error` on failure). A failed run still emits this object and exits non-zero.
- Create/config services accept `dry_run` to run in check mode.

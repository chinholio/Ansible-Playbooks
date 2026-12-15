# f5os-create-lag

F5OS: Create an F5OS LAG.

## Files

| File | Purpose |
|---|---|
| `playbook.yml` | The playbook run by the Gateway 5 `ansible-playbook` service |
| `decorator.json` | JSON Schema (2020-12) describing the service arguments |
| `requirements.yml` | Ansible collections (Galaxy) |
| `requirements.txt` | Python packages (PyPI) |

## Requirements

- Collections: `f5networks.f5os`, `ansible.netcommon`
- Python packages: see `requirements.txt`
- Network reachability from the Gateway runner to the device.

## Arguments

| Name | Type | Required | Default | Description |
|---|---|---|---|---|
| `device_host` | string | yes |  | Hostname or IP of the target device. |
| `device_username` | string | yes |  | Device username. |
| `device_password` | string | yes |  | Device password. Secret. |
| `device_port` | integer | no | `8888` | Management port. |
| `validate_certs` | boolean | no | `false` | Validate the device TLS certificate. |
| `dry_run` | boolean | no | `false` | Run in check mode and make no changes. |
| `lag_name` | string | yes |  | LAG name. |
| `lag_members` | array | yes |  | Member interfaces. |
| `lag_type` | string | no | `"lacp"` | LAG type. |
| `lag_mode` | string | no | `"active"` | LACP mode. |
| `lag_interval` | string | no | `"slow"` | LACP interval. |
| `native_vlan` | integer | no |  | Native VLAN ID. |
| `trunk_vlans` | array | no | `[]` | Trunk VLAN IDs. |

Example extra vars:

```json
{
  "device_host": "192.0.2.10",
  "device_username": "admin",
  "device_password": "<secret>",
  "lag_name": "lag-uplink",
  "lag_members": [
    "1.0",
    "2.0"
  ]
}
```

## Output

The last task prints an `itential_output` object:

```json
{
  "status": "success | failure",
  "device": "<device_host>",
  "task": "f5os-create-lag",
  "changed": false,
  "data": {}
}
```

On failure `status` is `failure`, `error` holds the message and the run exits non-zero.
Set `dry_run` to `true` to run in check mode without making changes.

## Gateway 5 onboarding

Service definition (all services are also listed in the repository root `gateway-import.yml`):

```yaml
- name: f5os-create-lag
  type: ansible-playbook
  description: Create an F5OS LAG.
  decorator: f5os-create-lag-decorator
  working-directory: f5os/create-lag
  playbooks:
    - playbook.yml
  repository: chinholio-ansible-playbooks
```

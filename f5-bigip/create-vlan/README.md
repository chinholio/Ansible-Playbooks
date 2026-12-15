# f5-bigip-create-vlan

F5 BIG-IP: Create a BIG-IP VLAN.

## Files

| File | Purpose |
|---|---|
| `playbook.yml` | The playbook run by the Gateway 5 `ansible-playbook` service |
| `decorator.json` | JSON Schema (2020-12) describing the service arguments |
| `requirements.yml` | Ansible collections (Galaxy) |
| `requirements.txt` | Python packages (PyPI) |

## Requirements

- Collections: `f5networks.f5_bigip`, `f5networks.f5_modules`, `ansible.netcommon`
- Python packages: see `requirements.txt`
- Network reachability from the Gateway runner to the device.

## Arguments

| Name | Type | Required | Default | Description |
|---|---|---|---|---|
| `device_host` | string | yes |  | Hostname or IP of the target device. |
| `device_username` | string | yes |  | Device username. |
| `device_password` | string | yes |  | Device password. Secret. |
| `device_port` | integer | no | `443` | Management port. |
| `validate_certs` | boolean | no | `false` | Validate the device TLS certificate. |
| `dry_run` | boolean | no | `false` | Run in check mode and make no changes. |
| `vlan_name` | string | yes |  | VLAN name. |
| `vlan_tag` | integer | yes |  | VLAN tag. |
| `untagged_interfaces` | array | no |  | Untagged interfaces. |
| `tagged_interfaces` | array | no |  | Tagged interfaces. |
| `partition` | string | no | `"Common"` | BIG-IP partition. |

Example extra vars:

```json
{
  "device_host": "192.0.2.10",
  "device_username": "admin",
  "device_password": "<secret>",
  "vlan_name": "internal",
  "vlan_tag": 100
}
```

## Output

The last task prints an `itential_output` object:

```json
{
  "status": "success | failure",
  "device": "<device_host>",
  "task": "f5-bigip-create-vlan",
  "changed": false,
  "data": {}
}
```

On failure `status` is `failure`, `error` holds the message and the run exits non-zero.
Set `dry_run` to `true` to run in check mode without making changes.

## Gateway 5 onboarding

Service definition (all services are also listed in the repository root `gateway-import.yml`):

```yaml
- name: f5-bigip-create-vlan
  type: ansible-playbook
  description: Create a BIG-IP VLAN.
  decorator: f5-bigip-create-vlan-decorator
  working-directory: f5-bigip/create-vlan
  playbooks:
    - playbook.yml
  repository: chinholio-ansible-playbooks
```

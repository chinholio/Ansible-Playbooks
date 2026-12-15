# checkpoint-gaia-create-vlan-interface

Check Point Gaia: Create a Gaia VLAN interface.

## Files

| File | Purpose |
|---|---|
| `playbook.yml` | The playbook run by the Gateway 5 `ansible-playbook` service |
| `decorator.json` | JSON Schema (2020-12) describing the service arguments |
| `requirements.yml` | Ansible collections (Galaxy) |
| `requirements.txt` | Python packages (PyPI) |

## Requirements

- Collections: `check_point.gaia`, `ansible.netcommon`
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
| `vlan_interface_name` | string | yes |  | VLAN interface as <parent>.<vlan id>. |
| `ipv4_address` | string | yes |  | IPv4 address. |
| `ipv4_mask_length` | integer | yes |  | Mask length. |
| `comments` | string | no |  | Comment. |

Example extra vars:

```json
{
  "device_host": "192.0.2.10",
  "device_username": "admin",
  "device_password": "<secret>",
  "vlan_interface_name": "eth1.100",
  "ipv4_address": "10.0.100.1",
  "ipv4_mask_length": 24
}
```

## Output

The last task prints an `itential_output` object:

```json
{
  "status": "success | failure",
  "device": "<device_host>",
  "task": "checkpoint-gaia-create-vlan-interface",
  "changed": false,
  "data": {}
}
```

On failure `status` is `failure`, `error` holds the message and the run exits non-zero.
Set `dry_run` to `true` to run in check mode without making changes.

## Gateway 5 onboarding

Service definition (all services are also listed in the repository root `gateway-import.yml`):

```yaml
- name: checkpoint-gaia-create-vlan-interface
  type: ansible-playbook
  description: Create a Gaia VLAN interface.
  decorator: checkpoint-gaia-create-vlan-interface-decorator
  working-directory: checkpoint-gaia/create-vlan-interface
  playbooks:
    - playbook.yml
  repository: chinholio-ansible-playbooks
```

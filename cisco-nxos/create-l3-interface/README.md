# cisco-nxos-create-l3-interface

Cisco NX-OS: Set an IPv4 address on an interface (merged).

## Files

| File | Purpose |
|---|---|
| `playbook.yml` | The playbook run by the Gateway 5 `ansible-playbook` service |
| `decorator.json` | JSON Schema (2020-12) describing the service arguments |
| `requirements.yml` | Ansible collections (Galaxy) |
| `requirements.txt` | Python packages (PyPI) |

## Requirements

- Collections: `cisco.nxos`, `ansible.netcommon`
- Python packages: see `requirements.txt`
- Network reachability from the Gateway runner to the device.

## Arguments

| Name | Type | Required | Default | Description |
|---|---|---|---|---|
| `device_host` | string | yes |  | Hostname or IP of the target device. |
| `device_username` | string | yes |  | Device username. |
| `device_password` | string | yes |  | Device password. Secret. |
| `device_port` | integer | no | `22` | Management port. |
| `host_key_checking` | boolean | no | `false` | Verify the SSH host key. |
| `dry_run` | boolean | no | `false` | Run in check mode and make no changes. |
| `interface_name` | string | yes |  | Interface name. |
| `ipv4_address` | string | yes |  | IPv4 address in CIDR notation. |

Example extra vars:

```json
{
  "device_host": "192.0.2.10",
  "device_username": "admin",
  "device_password": "<secret>",
  "interface_name": "Ethernet1/1",
  "ipv4_address": "10.0.100.1/24"
}
```

## Output

The last task prints an `itential_output` object:

```json
{
  "status": "success | failure",
  "device": "<device_host>",
  "task": "cisco-nxos-create-l3-interface",
  "changed": false,
  "data": {}
}
```

On failure `status` is `failure`, `error` holds the message and the run exits non-zero.
Set `dry_run` to `true` to run in check mode without making changes.

## Gateway 5 onboarding

Service definition (all services are also listed in the repository root `gateway-import.yml`):

```yaml
- name: cisco-nxos-create-l3-interface
  type: ansible-playbook
  description: Set an IPv4 address on an interface (merged).
  decorator: cisco-nxos-create-l3-interface-decorator
  working-directory: cisco-nxos/create-l3-interface
  playbooks:
    - playbook.yml
  repository: chinholio-ansible-playbooks
```

# cisco-ios-get-facts

Cisco IOS: Gather device facts and network resources.

## Files

| File | Purpose |
|---|---|
| `playbook.yml` | The playbook run by the Gateway 5 `ansible-playbook` service |
| `decorator.json` | JSON Schema (2020-12) describing the service arguments |
| `requirements.yml` | Ansible collections (Galaxy) |
| `requirements.txt` | Python packages (PyPI) |

## Requirements

- Collections: `cisco.ios`, `ansible.netcommon`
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
| `enable_password` | string | no |  | Enable password, if required. Secret. |
| `gather_subset` | array | no | `["min", "hardware", "interfaces"]` | Legacy fact subsets to gather. |
| `gather_network_resources` | array | no | `["vlans", "interfaces", "l3_interfaces"]` | Network resource facts to gather. |

Example extra vars:

```json
{
  "device_host": "192.0.2.10",
  "device_username": "admin",
  "device_password": "<secret>"
}
```

## Output

The last task prints an `itential_output` object:

```json
{
  "status": "success | failure",
  "device": "<device_host>",
  "task": "cisco-ios-get-facts",
  "changed": false,
  "data": {}
}
```

On failure `status` is `failure`, `error` holds the message and the run exits non-zero.
This service is read-only.

## Gateway 5 onboarding

Service definition (all services are also listed in the repository root `gateway-import.yml`):

```yaml
- name: cisco-ios-get-facts
  type: ansible-playbook
  description: Gather device facts and network resources.
  decorator: cisco-ios-get-facts-decorator
  working-directory: cisco-ios/get-facts
  playbooks:
    - playbook.yml
  repository: chinholio-ansible-playbooks
```

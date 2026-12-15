# f5-bigip-get-device-info

F5 BIG-IP: Gather BIG-IP device information.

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
| `gather_subset` | array | no | `["system-info", "interfaces", "vlans", "self-ips", "nodes", "ltm-pools", "virtual-servers"]` | BIG-IP info subsets. |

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
  "task": "f5-bigip-get-device-info",
  "changed": false,
  "data": {}
}
```

On failure `status` is `failure`, `error` holds the message and the run exits non-zero.
This service is read-only.

## Gateway 5 onboarding

Service definition (all services are also listed in the repository root `gateway-import.yml`):

```yaml
- name: f5-bigip-get-device-info
  type: ansible-playbook
  description: Gather BIG-IP device information.
  decorator: f5-bigip-get-device-info-decorator
  working-directory: f5-bigip/get-device-info
  playbooks:
    - playbook.yml
  repository: chinholio-ansible-playbooks
```

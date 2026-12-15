# f5-bigip-create-self-ip

F5 BIG-IP: Create a BIG-IP self IP.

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
| `selfip_name` | string | yes |  | Self IP name. |
| `selfip_address` | string | yes |  | Self IP address. |
| `selfip_netmask` | string | yes |  | Netmask. |
| `vlan_name` | string | yes |  | VLAN to attach to. |
| `allow_service` | string | no | `"default"` | Port lockdown. |
| `traffic_group` | string | no |  | Traffic group. |
| `partition` | string | no | `"Common"` | BIG-IP partition. |

Example extra vars:

```json
{
  "device_host": "192.0.2.10",
  "device_username": "admin",
  "device_password": "<secret>",
  "selfip_name": "internal-selfip",
  "selfip_address": "10.0.100.5",
  "selfip_netmask": "255.255.255.0",
  "vlan_name": "internal"
}
```

## Output

The last task prints an `itential_output` object:

```json
{
  "status": "success | failure",
  "device": "<device_host>",
  "task": "f5-bigip-create-self-ip",
  "changed": false,
  "data": {}
}
```

On failure `status` is `failure`, `error` holds the message and the run exits non-zero.
Set `dry_run` to `true` to run in check mode without making changes.

## Gateway 5 onboarding

Service definition (all services are also listed in the repository root `gateway-import.yml`):

```yaml
- name: f5-bigip-create-self-ip
  type: ansible-playbook
  description: Create a BIG-IP self IP.
  decorator: f5-bigip-create-self-ip-decorator
  working-directory: f5-bigip/create-self-ip
  playbooks:
    - playbook.yml
  repository: chinholio-ansible-playbooks
```

# checkpoint-gaia-create-static-route

Check Point Gaia: Create a Gaia static route.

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
| `route_address` | string | yes |  | Destination network. |
| `route_mask_length` | integer | yes |  | Mask length. |
| `route_gateway` | string | yes |  | Next-hop gateway. |
| `route_priority` | integer | no | `1` | Next-hop priority. |
| `comment` | string | no |  | Comment. |

Example extra vars:

```json
{
  "device_host": "192.0.2.10",
  "device_username": "admin",
  "device_password": "<secret>",
  "route_address": "10.20.0.0",
  "route_mask_length": 16,
  "route_gateway": "10.0.100.254"
}
```

## Output

The last task prints an `itential_output` object:

```json
{
  "status": "success | failure",
  "device": "<device_host>",
  "task": "checkpoint-gaia-create-static-route",
  "changed": false,
  "data": {}
}
```

On failure `status` is `failure`, `error` holds the message and the run exits non-zero.
Set `dry_run` to `true` to run in check mode without making changes.

## Gateway 5 onboarding

Service definition (all services are also listed in the repository root `gateway-import.yml`):

```yaml
- name: checkpoint-gaia-create-static-route
  type: ansible-playbook
  description: Create a Gaia static route.
  decorator: checkpoint-gaia-create-static-route-decorator
  working-directory: checkpoint-gaia/create-static-route
  playbooks:
    - playbook.yml
  repository: chinholio-ansible-playbooks
```

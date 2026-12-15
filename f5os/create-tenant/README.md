# f5os-create-tenant

F5OS: Create an F5OS tenant.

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
| `tenant_name` | string | yes |  | Tenant name. |
| `tenant_image` | string | yes |  | Tenant image name. |
| `tenant_nodes` | array | no | `[1]` | Node IDs. |
| `tenant_mgmt_ip` | string | yes |  | Tenant management IP. |
| `tenant_mgmt_prefix` | integer | yes |  | Management prefix length. |
| `tenant_mgmt_gateway` | string | yes |  | Management gateway. |
| `tenant_vlans` | array | no | `[]` | VLAN IDs for the tenant. |
| `tenant_cpu_cores` | integer | no | `4` | vCPU cores. |
| `tenant_memory` | integer | no | `14848` | Memory in MB. |
| `tenant_running_state` | string | no | `"configured"` | Desired running state. |

Example extra vars:

```json
{
  "device_host": "192.0.2.10",
  "device_username": "admin",
  "device_password": "<secret>",
  "tenant_name": "tenant1",
  "tenant_image": "<tenant_image>",
  "tenant_mgmt_ip": "192.0.2.50",
  "tenant_mgmt_prefix": 24,
  "tenant_mgmt_gateway": "192.0.2.1"
}
```

## Output

The last task prints an `itential_output` object:

```json
{
  "status": "success | failure",
  "device": "<device_host>",
  "task": "f5os-create-tenant",
  "changed": false,
  "data": {}
}
```

On failure `status` is `failure`, `error` holds the message and the run exits non-zero.
Set `dry_run` to `true` to run in check mode without making changes.

## Gateway 5 onboarding

Service definition (all services are also listed in the repository root `gateway-import.yml`):

```yaml
- name: f5os-create-tenant
  type: ansible-playbook
  description: Create an F5OS tenant.
  decorator: f5os-create-tenant-decorator
  working-directory: f5os/create-tenant
  playbooks:
    - playbook.yml
  repository: chinholio-ansible-playbooks
```

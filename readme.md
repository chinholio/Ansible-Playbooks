Ansible playbook collection for day to day configurations.

Cisco ASA
- ACL Configuration
- VPN Profile Creation
- Site 2 Site VPN Setup

Platform directories (Cisco IOS, Cisco NXOS, F5OS, F5 BigIP, Checkpoint Gaia)
- Small recon (`get_*`, facts, show commands, backup) and creation playbooks.
- Each playbook finishes with an `itential_output` JSON object
  (`status`, `device`, `task`, `data`) printed via `debug`, for easy parsing in Itential.
- Target group is set with `-e target=<group>`; inputs (e.g. `vlan_id`, `pool_name`) are passed as extra vars.
- Required collections: cisco.ios, cisco.nxos, f5networks.f5os, f5networks.f5_modules, f5networks.f5_bigip, check_point.gaia, ansible.netcommon.

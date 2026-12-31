# Nizlo
type: rmm

## Nizlo
- id: nizlo_rmm
- website: https://nizlo.com/
- last_updated_date: 2026-11-21
- defaultVisible: false

### Features
- parent: Cloud 84 Holdings, LLC
- public_private: Private

- cloud: true
- on_premises: false
- db_access: false
- hybrid: false
- multi_tenant: true
- white_label: Limited
  > Scale includes workspace logo, name, accent colors, and branded scheduled report emails.

- patch_management: true
- remote_access: true
- monitoring: true
- run_scripts: true
- mobile_app: true
  > Nizlo provides technician apps for iPhone and Android to view customers, endpoint health, and alerts.
- api_access: true
  > Nizlo exposes a tenant-scoped `/api/v1` management API through permission-limited personal access tokens, signed outbound webhooks, and a public OpenAPI 3.1 contract. Service accounts are not currently available.
- self_service_portal: false
- reporting: true
- automation: true
- asset_management: true
- network_topology: false
- documentation: Limited
  > Endpoint records support tags, notes, and custom fields; Nizlo does not claim a full documentation platform.
- knowledge_base: false

- powershell: true
- bash: Limited
  > The Ubuntu 24.04 LTS x64/ARM64 agent supports monitoring, health, inventory, service controls, reviewed Bash jobs, and permission-gated terminal access. Linux remote desktop, patch management, and backup are not currently available; Windows PowerShell and CMD remain the primary remote job paths.
- python: false
- script_library: true
- script_scheduling: true
- custom_scripts: true
- script_templates: Limited
  > Scale includes a reusable workflow library.

- server_monitoring: true
- workstation_monitoring: true
- network_monitoring: false
  > Endpoint network telemetry and inventory are available, but Nizlo does not claim network-device monitoring.
- custom_monitors: true
- snmp_monitoring: false
- alert_management: true
- threshold_based: true
- event_log_monitoring: Limited
  > Endpoint and operational event history is available; broad Windows Event Log collection is not claimed.
- service_monitoring: Limited
  > Windows services are inventoried and support permission-checked remote operations.
- process_monitoring: Limited
  > Technicians can inspect process snapshots and take protected remote action.
- performance_monitoring: true

- app_performance: false
- user_experience: false
- synthetic_monitoring: false
- browser_monitoring: false
- session_recording: false
- application_control: false

- windows_patching: true
- third_party_patching: false
  > Installed software is inventoried, but Nizlo does not claim a broad third-party application patch catalog.
- patch_approval: true
- patch_scheduling: true
- os_patching: false
- patch_reporting: true
- patch_testing: Limited
  > Patch work can be scoped to static or dynamic endpoint groups for staged rollout.
- patch_rollback: false

- antivirus: false
- backup: Add-on
  > Nizlo Backup is available separately and is included with the Suite plan.
- vulnerability_scanning: false
- disk_encryption: false
- mfa: true
- ransomware_detection: false
- endpoint_protection: false
- firewall_management: false
- security_policies: Limited
  > Nizlo provides technician roles, action permissions, patch and monitoring policies, and audited privileged work.
- compliance_reporting: true
- siem_integration: false

- built_in_psa: Limited
  > A ticketing foundation is available; Nizlo does not claim a complete PSA replacement.
- connectwise_manage: Limited
  > Preview connector supports access validation and record previews; automatic synchronization and ticket creation are not enabled.
- datto_autotask: Limited
  > Preview connector supports access validation and record previews; automatic synchronization and ticket creation are not enabled.
- halo_psa: Limited
  > Preview connector supports access validation and record previews; automatic synchronization and ticket creation are not enabled.
- kaseya_bms: false
- syncro: false
- tigerpaw: false
- atera: false
- servicenow: false

- file_backup: Add-on
- image_backup: false
- cloud_backup: Add-on
- local_backup: false
- backup_scheduling: Add-on
- backup_monitoring: Add-on
- backup_reporting: Add-on
- disaster_recovery: Limited
  > Nizlo Backup restores selected files or complete file recovery points into a separate folder; it is not an image-based disaster-recovery product.
- backup_testing: Add-on
  > Nizlo Backup documents byte-verified restore testing.

- mdm: false
- byod_support: false
- mobile_app_management: false
- mobile_security: false
- mobile_monitoring: false
- mobile_remote_control: false
- mobile_wipe: false

- standard_reports: true
- custom_reports: Limited
- scheduled_reports: Limited
  > Branded scheduled report emails are included with Scale and Suite.
- executive_reports: Limited
- client_reports: true
- dashboard: true
- business_intelligence: false
- report_export: true

- per_device: false
  > Core and Scale include unlimited RMM endpoints; backup endpoints have separate allowances and pricing.
- per_user: false
- per_technician: true
  > Plans are priced per workspace and include one technician and unlimited RMM endpoints. Additional technicians are charged individually. See https://nizlo.com/pricing (checked November 25, 2026).
- tiered_pricing: true
- all_inclusive: false
- free_trial: true
  > Core and Scale include a 14-day trial with no credit card required.
- money_back: false
- contract_required: false
- minimum_commitment: false

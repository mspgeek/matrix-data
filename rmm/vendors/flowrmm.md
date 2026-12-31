# FlowRMM
type: rmm

## FlowRMM
- id: flowrmm
- website: https://flowrmm.com/
- defaultVisible: false
- last_updated_date: 2026-12-30

### Features
- parent: FlowDevs LLC
- emp_size: <10
- founded: 2025
- headquarters: Burnsville, MN, USA
- public_private: Private
- acquisition: None

- cloud: true
  > Customer-owned Azure deployment via Microsoft Marketplace, not shared vendor-hosted SaaS. Portal, API, database and supporting resources run in the customer's Azure subscription.
- on_premises: false
  > No on-premises deployment; the supported deployment is customer-owned Azure.
- db_access: false
  > This field describes on-premises database access. The customer owns the Azure infrastructure and database in the supported cloud deployment.
- hybrid: false
- multi_tenant: true
- white_label: false

- patch_management: Add-on
  > Optional paid module. Windows and Linux OS updates, rollout rings with gates, and scheduled third-party app updates (Windows/Linux; partial macOS).
- remote_access: true
  > Browser-based Remote Console / Take Control with governed approval and audit trail.
- monitoring: true
- run_scripts: true
  > PowerShell and Bash/shell actions with human-in-the-loop approval gates and audit receipts.
- mobile_app: true
  > FlowSuite Business Android companion for computers, alerts, approvals, authorized remote sessions and FlowPSA ticket work. Available on Google Play.
- api_access: true
  > Operator REST API and MCP server with bounded API keys.
- self_service_portal: Add-on
  > Available with the optional FlowPSA add-on (FlowSuite).
- reporting: true
- automation: true
  > Governed automation and optional AI assistance (off by default; opt-in per portal).
- asset_management: true
- network_topology: false
- documentation: false
- knowledge_base: false

- powershell: true
- bash: true
- python: false
- script_library: true
- script_scheduling: true
- custom_scripts: true
- script_templates: true

- server_monitoring: true
- workstation_monitoring: true
- network_monitoring: false
- custom_monitors: true
- snmp_monitoring: false
- alert_management: true
- threshold_based: true
- event_log_monitoring: true
- service_monitoring: true
- process_monitoring: true
- performance_monitoring: true

- app_performance: false
- user_experience: false
- synthetic_monitoring: false
- browser_monitoring: false
- session_recording: false
- application_control: false

- windows_patching: true
- third_party_patching: true
  > Shipped on Windows and Linux; partial on macOS.
- patch_approval: true
- patch_scheduling: true
- os_patching: true
  > Linux OS patching shipped; macOS OS update install not yet shipped.
- patch_reporting: true
- patch_testing: true
  > Rollout rings with coverage, residue, and critical-alert hold gates.
- patch_rollback: false

- antivirus: false
- backup: false
- vulnerability_scanning: Limited
  > Out-of-date app detection on Windows (partial macOS); optional KEV security cases in preview.
- disk_encryption: false
- mfa: true
  > Microsoft Entra ID / tenant identity sign-in.
- ransomware_detection: false
- endpoint_protection: false
- firewall_management: false
- security_policies: false
- compliance_reporting: Limited
  > OS update compliance with age reporting and full action audit trail.
- siem_integration: false

- built_in_psa: Add-on
  > Optional FlowPSA add-on (FlowSuite: FlowRMM + FlowPSA).
- connectwise_manage: false
- datto_autotask: false
- halo_psa: false
- kaseya_bms: false
- syncro: false
- tigerpaw: false
- atera: false
- servicenow: false
- accelo: false
- computicate: false
- harmony: false
- n-able_msp_manager: false

- file_backup: false
- image_backup: false
- cloud_backup: false
- local_backup: false
- backup_scheduling: false
- backup_monitoring: false
- backup_reporting: false
- disaster_recovery: false
- backup_testing: false

- mdm: false
- byod_support: false
- mobile_app_management: false
- mobile_security: false
- mobile_monitoring: false
- mobile_remote_control: false
- mobile_wipe: false

- standard_reports: true
- custom_reports: false
- scheduled_reports: false
- executive_reports: false
- client_reports: true
- dashboard: true
- business_intelligence: false
- report_export: true

- per_device: true
  > Priced per enrolled endpoint with a minimum monthly charge. Monitoring and alerts are included; optional add-ons are also priced per endpoint.
- per_user: false
- per_technician: false
- tiered_pricing: false
- all_inclusive: false
- free_trial: true
  > 30-day software trial via Microsoft Marketplace, up to 100 endpoints, no software purchase required; runs alongside your current RMM. Microsoft bills Azure infrastructure separately.
- money_back: false
- contract_required: false
- minimum_commitment: true
  > Minimum monthly charge; it is higher when FlowPSA is included. See https://flowrmm.com/pricing.

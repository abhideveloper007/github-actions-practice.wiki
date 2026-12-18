Welcome to skillbuddy wiki !!
# SkillBuddy – Azure Infrastructure Wiki

Welcome to the SkillBuddy cloud infrastructure guide. Everything runs under **Azure subscription 1**, split primarily between two main resource groups: **Production** (`rg-skillbuddy-prod` in **Southeast Asia**) and **Development** (`rg-skillbuddy-dev` mostly in **South India**).

There are also a couple of supporting resource groups—one auto-managed by Azure for the production Container Apps VNet load balancer, one for Network Watchers, and a small shared Nexorbit group.

---

## Quick Overview

| Environment | Resource Group | Primary Region | What Lives Here |
| :--- | :--- | :--- | :--- |
| **Production** | `rg-skillbuddy-prod` | Southeast Asia | Live Container Apps, WAF/App Gateway, PostgreSQL, Service Bus, Key Vault, Storage, Monitoring, Entra External ID |
| **Prod (Auto-managed)** | `ME_cae-skillbuddy-prod-vnet_rg-skillbuddy-prod_southeastasia` | Southeast Asia | Azure-managed Load Balancer and Public IP for the VNet Container Apps environment |
| **Development** | `rg-skillbuddy-dev` | South India | Dev Container Apps, Dev PostgreSQL, ACR, Key Vault, Storage, App Service, and AI/Foundry projects |
| **Shared (Nexorbit)** | `rg-nexorbit-shared-prod` | India South Central / East US 2 | Shared Storage Account (`nexorbitstg`) and Foundry resource |
| **Networking** | `NetworkWatcherRG` | Central India / Southeast Asia | Standard Azure Network Watchers |

---

## Production Environment (`rg-skillbuddy-prod`)

Production is locked down with a **Virtual Network (`vnet-skillbuddy-prod`)**, **Private Endpoints**, and **Private DNS Zones** so internal services talk to the database, storage, and secrets privately rather than over the public internet.

### 1. Compute & Apps
All core services run as **Azure Container Apps**, paired with a background job runner:
* **Container Apps Environments:**
  * `cae-skillbuddy-prod-vnet` *(VNet-integrated environment)*
  * `cae-skillbuddy-prod` *(standard environment)*
* **Services:**
  * `ca-skillbuddy-backend-prod` – Main backend API
  * `ca-skillbuddy-web-prod` – Public web frontend
  * `ca-skillbuddy-app-prod` – Main application frontend
  * `ca-skillbuddy-admin-prod` – Admin panel
  * `ca-skillbuddy-teach-prod` – Teacher portal
  * `job-skillbuddy-prod` – Scheduled/background Container App Job
* **Container Registry:** `skillbuddyprodacr01` (Southeast Asia)

### 2. Data, Messaging & Communication
* **Database:** `skillbuddy-pg-prod-sea` (Azure Database for PostgreSQL Flexible Server, Southeast Asia)
* **Storage:** `skillbuddyprodstorage` (Storage Account, Southeast Asia)
* **Messaging:** `sb-skillbuddy-prod-01` (Azure Service Bus Namespace, Southeast Asia)
* **Email/Comms:** `acs-skillbuddy-prod` (Azure Communication Service, Global)
* **Identity (CIAM):** `skillbuddyusers.onmicrosoft.com` (External Configuration Tenant, Asia Pacific)

### 3. Security & Secrets
* **Key Vault:** `skillbuddyprodsecrets` (Southeast Asia)
* **WAF Policy:** `waf-skillbuddy-prod` (Application Gateway WAF Policy, Southeast Asia)

### 4. Networking & Routing
* **Virtual Network:** `vnet-skillbuddy-prod`
* **Application Gateway:** `appgw-skillbuddy-prod` (fronted by public IP `pip-appgw-skillbuddy-prod`)
* **Managed Load Balancer:** `capp-svc-lb` + `capp-svc-lb-ip` *(lives in `ME_cae-skillbuddy-prod-vnet_rg-skillbuddy-prod_southeastasia` — don't modify these manually)*
* **Private Endpoints:**
  * `pe-skillbuddy-pg-prod` – PostgreSQL private endpoint (`pe-skillbuddy-pg-prod.nic.c4e91764-0fc7-4349-ac30-e63968746608`)
  * `skillbuddy` – Private endpoint (`skillbuddy.nic.b6dcf303-fbea-4fee-88f3-404ae160d6b5`)
  * `skillbuddyprodendpoints` – Private endpoint (`skillbuddyprodendpoints.nic.1a8a47d0-fae7-4a66-aeca-aec2974156e1`)
* **Private DNS Zones (Global):**
  * `privatelink.postgres.database.azure.com`
  * `privatelink.blob.core.windows.net`
  * `privatelink.vaultcore.azure.net`

### 5. Monitoring & Alerts
* **Application Insights:** `appi-skillbuddy-prod` (Southeast Asia)
* **Log Analytics Workspaces:** `workspace-rgskillbuddyprodIeGs` and `workspace-rgskillbuddyprodSg5z` (Southeast Asia)
* **Action Groups (Global):**
  * `ag-skillbuddy-prod-alerts` *(main team alerting group)*
  * `Application Insights Smart Detection` *(built-in anomaly alerts)*
* **Metric Alert Rules (Global):**
  * `alert-appgw-unhealthy-host` – Fires when the Application Gateway detects an unhealthy backend
  * `alert-backend-5xx-errors` – Fires on spikes in backend 5xx responses
  * `alert-pg-high-cpu` – Fires when PostgreSQL CPU usage runs high

---

## Development Environment (`rg-skillbuddy-dev`)

Dev mirrors the production services so changes can be tested safely without touching live traffic. Most compute sits in **South India**, with a few regional exceptions noted below.

### 1. Compute & Apps
* **Container Apps Environment:** `managedEnvironment-rgskillbuddydev-9104` (South India)
* **Services:**
  * `ca-skillbuddy-backend-dev` – Dev backend API
  * `ca-skillbuddy-web-dev` – Dev web frontend
  * `ca-skillbuddy-app-dev` – Dev main app
  * `ca-skillbuddy-admin-dev` – Dev admin panel
  * `ca-skillbuddy-teach-dev` – Dev teacher portal
  * `job-skillbuddy-dev` – Dev Container App Job
* **Legacy / Standalone App Service:** `skillbuddy` running on App Service plan `ASP-rgskillbuddydev-b4cc` (South India)
* **Container Registry:** `skillbddyacr` *(note the missing `u` in the name)* – India South Central

### 2. Data, Secrets & Logs
* **Database:** `skillbuddy-pg-dev-sea` (PostgreSQL Flexible Server, **Southeast Asia**)
* **Storage:** `skillbuddydevstorage` (**India South Central**)
* **Key Vault:** `skillbuddysecrets` (South India)
* **Log Analytics Workspaces (South India):**
  * `workspacergskillbuddydev956b`
  * `skillbuddy-ai-resource-logs`

### 3. AI / Foundry Projects
* **Main SkillBuddy AI (South India):**
  * Foundry resource: `skillbuddy-ai-resource`
  * Project: `skillbuddy-ai`
* **Secondary Foundry Setup (West Central US):**
  * Foundry resource: `krishnanayyer1979-1045-resource`
  * Project: `krishnanayyer1979-1045`

---

## Shared & System Resource Groups

* **Shared Nexorbit (`rg-nexorbit-shared-prod`):**
  * `nexorbitstg` – Storage Account (India South Central)
  * `rg-nexorbit-shared-prod-resource-2678` – Foundry resource (East US 2)
* **Network Watchers (`NetworkWatcherRG`):**
  * `NetworkWatcher_centralindia` (Central India)
  * `NetworkWatcher_southeastasia` (Southeast Asia)

---

## Handy Notes for the Team
* **Watch out for the Dev ACR name:** Production is `skillbuddyprodacr01`, while Dev is spelled `skillbddyacr` (without the `u`).
* **Two Prod Container App Environments:** Both `cae-skillbuddy-prod` and `cae-skillbuddy-prod-vnet` exist in `rg-skillbuddy-prod`—double-check which one you're targeting before deploying a new service or revision.
* **Hands off the `ME_` group:** `ME_cae-skillbuddy-prod-vnet_rg-skillbuddy-prod_southeastasia` is managed by Azure. Deleting or editing resources inside it can break production networking.
* **Secrets & DB Access:** Always pull prod credentials from `skillbuddyprodsecrets` and dev credentials from `skillbuddysecrets`. Because prod PostgreSQL uses a private endpoint (`pe-skillbuddy-pg-prod`), you won't be able to hit it directly from the public internet.
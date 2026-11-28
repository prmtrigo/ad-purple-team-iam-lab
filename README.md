# Active Directory Purple Team & IAM Lab

Hands-on enterprise lab covering **Active Directory** deployment, IT support operations, identity lifecycle automation, security hardening, **SIEM** log centralization, and adversary simulation/detection built on **Oracle VirtualBox**.

## 🎯 Project Objectives
- **IT Support & IAM Operations:** Architect a corporate domain (`corp.local`) using department-based OUs, Role-Based Access Control (RBAC / AGDLP), automated network drive mappings, and PowerShell user lifecycle scripts (*Onboarding* & *Offboarding*).
- **Telemetry & SIEM Monitoring (SOC):** Centralize Windows Security logs and **Sysmon** endpoint telemetry into a **Wazuh SIEM** server.
- **Adversary Simulation (Red Team):** Execute realistic Active Directory attack paths from Kali Linux (*BloodHound* enumeration, *Password Spraying*, *Kerberoasting*, and privileged account persistence).
- **Detection & Hardening (Blue Team):** Correlate Windows **Event IDs** in Wazuh, reconstruct an incident timeline, enforce security **GPOs**, and validate risk reduction using **PingCastle**.

## 🖥️ Lab Architecture (VirtualBox)
- **DC01 (`192.168.56.10`):** Windows Server 2022 Standard (AD DS, DNS, File Server, GPOs, Sysmon + Wazuh Agent)
- **WS01 (`192.168.56.20`):** Windows 10 Enterprise/Pro (Domain-joined workstation, Sysmon + Wazuh Agent)
- **KALI01 (`192.168.56.30`):** Kali Linux (Enumeration and offensive security testing)
- **SIEM01 (`192.168.56.40`):** Ubuntu Server 24.04 LTS *headless* (Wazuh Indexer, Server, and Dashboard)
- **Network:** Isolated (`192.168.56.0/24`) via VirtualBox *Internal Network* (`lab_ad_sec`)

## 📂 Repository Structure
- `01-infrastructure-setup/` — VM provisioning, AD DS promotion, Windows 10 domain join, and Wazuh + Sysmon deployment.
- `02-iam-and-support-ops/` — OU hierarchy, AGDLP groups, support/hardening GPOs, PowerShell IAM scripts, and AD troubleshooting runbook.
- `03-attack-and-detection/` — Attack execution walkthroughs, Wazuh Event ID alerts, and full incident timeline.
- `04-hardening-and-validation/` — GPO remediation, attack re-testing, and PingCastle before/after risk comparison.
- `assets/` — Network topology diagrams and clean evidence screenshots.

## 📋 Lab Progress
- [ ] **Phase 01:** Provision 4 VMs, configure isolated network, promote `DC01`, join `WS01` (Win10), and deploy `SIEM01` (Wazuh + Sysmon)
- [ ] **Phase 02:** Build OU structure, RBAC, shared folders, PowerShell IAM scripts, and controlled vulnerable baseline
- [ ] **Phase 03:** Run initial PingCastle audit + Simulate 4 AD attacks (Kali) and capture alerts in Wazuh
- [ ] **Phase 04:** Reconstruct incident timeline, enforce Hardening GPOs, and validate mitigation
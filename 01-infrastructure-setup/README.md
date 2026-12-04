```markdown
# Phase 1: Isolated Active Directory & SIEM Lab Infrastructure

**Repository:** [prmtrigo/ad-purple-team-iam-lab](https://github.com/prmtrigo/ad-purple-team-iam-lab)  
**Environment:** Oracle VirtualBox (Isolated Internal Network: `lab_ad_sec`)  
**Status:** Completed

---

## 1. Objective

Build an isolated, reproducible Purple Team virtual lab for Active Directory Identity and Access Management (IAM) security testing, adversary emulation, and centralized log monitoring. Phase 1 focuses on provisioning the core virtual machines, configuring static internal networking, and deploying an All-in-One Wazuh SIEM instance to ingest telemetry from domain endpoints.

---

## 2. Network & Lab Topology

All virtual machines communicate over an isolated VirtualBox Internal Network named **`lab_ad_sec`** (`192.168.56.0/24`, *Promiscuous Mode: Allow VMs*), preventing unintended external exposure while allowing full internal visibility.

| Hostname | Role | Operating System | IP Address | Primary Services / Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **`DC01`** | Domain Controller | Windows Server | `192.168.56.10/24` | Active Directory Domain Services (AD DS), DNS, Wazuh Agent |
| **`WS01`** | Domain Workstation | Windows Client | `192.168.56.20/24` | Domain-joined endpoint, Wazuh Agent |
| **`KALI01`** | Adversary / Admin Node | Kali Linux | `192.168.56.30/24` | Adversary emulation, administrative SSH & Web access |
| **`SIEM01`** | SIEM Server | Ubuntu Server 24.04.5 LTS | `192.168.56.40/24` | Wazuh Indexer, Wazuh Server (Manager), Wazuh Dashboard |

---

## 3. Step-by-Step Implementation Summary

### 3.1 Virtual Machine Provisioning & Resource Allocation
* Provisioned four isolated VMs on Oracle VirtualBox attached to the internal network `lab_ad_sec`.
* Adjusted `SIEM01` Base Memory to **4096 MB (4 GB)** to satisfy Wazuh All-in-One requirements for OpenSearch/Indexer, Manager, and Dashboard services.
* Configured persistent hostname on the SIEM node:
  ```bash
  sudo hostnamectl set-hostname SIEM01

```

### 3.2 Static Network Configuration (`SIEM01`)

* Configured Netplan (`/etc/netplan/50-cloud-init.yaml`) with strict `600` permissions to assign a static IP address (`192.168.56.40/24`) on interface `enp0s3`, pointing DNS resolution to the Domain Controller (`192.168.56.10`):
```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.56.40/24
      nameservers:
        addresses:
          - 192.168.56.10

```


* Enabled the OpenSSH daemon (`sudo systemctl enable --now ssh`) to manage `SIEM01` remotely from `KALI01` (`ssh siem@192.168.56.40`), overcoming console clipboard limitations.

### 3.3 Temporary Internet Access & Wazuh SIEM Deployment

* Attached a temporary secondary NAT adapter (`enp0s8`) to `SIEM01` to fetch Wazuh GPG keys and APT packages without altering the primary `lab_ad_sec` interface.
* Registered the official Wazuh 4.x APT repository and signing key:
```bash
curl -sSfL [https://packages.wazuh.com/key/GPG-KEY-WAZUH](https://packages.wazuh.com/key/GPG-KEY-WAZUH) | sudo gpg --dearmor --yes -o /usr/share/keyrings/wazuh.gpg
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] [https://packages.wazuh.com/4.x/apt/](https://packages.wazuh.com/4.x/apt/) stable main" | sudo tee /etc/apt/sources.list.d/wazuh.list
sudo apt update

```


* Executed the Wazuh Installation Assistant (v4.11.2) in All-in-One mode:
```bash
sudo bash ~/wazuh-install.sh -a -i -o

```


* Removed the temporary NAT configuration (`/etc/netplan/99-temp-nat.yaml`) and detached the secondary VirtualBox NAT adapter post-installation to restore full air-gapped network isolation.

### 3.4 Agent Enrollment & Baseline Snapshots

* Verified core SIEM services (`wazuh-manager`, `wazuh-indexer`, `wazuh-dashboard`) and listening ports (`443`, `1514`, `1515`, `9200`).
* Accessed the Wazuh Dashboard via `https://192.168.56.40` from `KALI01` and enrolled Windows agents on **`DC01`** and **`WS01`** pointing to `192.168.56.40`.
* Created baseline VirtualBox snapshots across all four VMs (`Base_Lab_Pronto`) to support repeatable attack simulations and rapid rollback.

---

## 4. Troubleshooting & Lessons Learned

* **Netplan YAML Strictness & Residual Files:** Netplan parses every `.yaml` file inside `/etc/netplan/`. Leftover/misnamed files (`50-cloud.int.yaml`) or minor indentation/key typos (`adresses`) caused `netplan apply` to fail until cleaned up and restricted to `chmod 600`.
* **Headless Console Ergonomics:** Configuring static IP addressing and enabling SSH early allowed all subsequent package management and SIEM deployment steps to be executed smoothly from `KALI01`.
* **Controlled Internet Bridging for Air-Gapped Labs:** Using a transient NAT interface (`enp0s8`) strictly during package installation—and removing it afterward—keeps the lab reproducible and isolated from host/external networks.

---

## 5. Next Steps (Phase 2)

* Deploy **Sysmon** (with a tuned configuration) and enable Windows Advanced Audit Policies (Process Creation `4688` with command-line auditing and PowerShell Script Block Logging `4104`) on `DC01` and `WS01`.
* Execute Active Directory reconnaissance and IAM attack scenarios from `KALI01` (Password Spraying, Kerberoasting, AS-REP Roasting, and Privilege Escalation) and map detections to MITRE ATT&CK inside Wazuh.

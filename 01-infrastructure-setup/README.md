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
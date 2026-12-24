# Home Labs

SOC labs I build and test myself. Each project has its own folder and write-up.

## What this repo covers

- Building and securing lab environments
- SIEM, log analysis and threat hunting
- Detection engineering and MITRE ATT&CK mapping
- Incident response, automation and SOAR

## Projects

| # | Project | Location | Status |
|---|---------|----------|--------|
| 1 | Active Directory Project | [`01-active-directory/`](./01-active-directory/) | Planned |
| 2 | SOC Automation Project | [`02-soc-automation/`](./02-soc-automation/) | Planned |
| 3 | SOAR EDR Project | [`03-soar-edr/`](./03-soar-edr/) | Planned |
| 4 | Building the Ultimate Cybersecurity Lab | [`04-ultimate-cybersecurity-lab/`](./04-ultimate-cybersecurity-lab/) | Planned |
| 5 | Suricata IDS Lab | [`05-suricata-ids-lab/`](./05-suricata-ids-lab/) | Completed |
| 6 | Azure XDR Lab | [`06-azure-xdr-lab/`](./06-azure-xdr-lab/) | Completed |

---

### 1. Active Directory Project

**Location:** [`01-active-directory/`](./01-active-directory/)

Build a small Windows domain and watch what happens inside it.

**Planned goals**

- Set up a domain controller, users, groups and a domain-joined Windows client
- Collect Windows and Sysmon logs in a SIEM
- Simulate common attacks, such as password brute forcing, and find them in the logs

**About this project**

<!-- Write your short explanation below this line and delete the placeholder. -->

_Write-up coming soon._

**Tools used:** _To be added_

**What I learned:** _To be added_

---

### 2. SOC Automation Project

**Location:** [`02-soc-automation/`](./02-soc-automation/)

Connect detection, alerting and case management so routine alerts are handled automatically.

**Planned goals**

- Collect endpoint events and create custom detection alerts
- Enrich alerts automatically with threat intelligence
- Open a case and notify the analyst without manual steps

**About this project**

<!-- Write your short explanation below this line and delete the placeholder. -->

_Write-up coming soon._

**Tools used:** _To be added_

**What I learned:** _To be added_

---

### 3. SOAR EDR Project

**Location:** [`03-soar-edr/`](./03-soar-edr/)

Combine an EDR with a SOAR platform to detect a threat and respond to it.

**Planned goals**

- Deploy an EDR agent and write a detection rule
- Build a SOAR playbook that sends alert details to the analyst
- Isolate the affected machine after the analyst approves

**About this project**

<!-- Write your short explanation below this line and delete the placeholder. -->

_Write-up coming soon._

**Tools used:** _To be added_

**What I learned:** _To be added_

---

### 4. Building the Ultimate Cybersecurity Lab

**Location:** [`04-ultimate-cybersecurity-lab/`](./04-ultimate-cybersecurity-lab/)

Bring everything together in one segmented lab for attack, defence and monitoring.

**Planned goals**

- Design a virtual network with separate segments and a firewall
- Run attacker, victim and monitoring machines side by side
- Use the lab for end-to-end attack and detection exercises

**About this project**

<!-- Write your short explanation below this line and delete the placeholder. -->

_Write-up coming soon._

**Tools used:** _To be added_

**What I learned:** _To be added_

---

### 5. Suricata IDS Lab

**Location:** [`05-suricata-ids-lab/`](./05-suricata-ids-lab/)

A hands-on deployment of Suricata IDS on Ubuntu Server to monitor live network traffic and detect reconnaissance.

**What it covers**

- Installing and configuring Suricata on Ubuntu Server
- Setting up, updating and writing custom detection rules
- Detecting ping and Nmap scan activity in the logs

**Tools used:** Suricata, Nmap, Ubuntu Server

**What I learned:** _To be added_

---

### 6. Azure XDR Lab

**Location:** [`06-azure-xdr-lab/`](./06-azure-xdr-lab/)

A cloud lab in Microsoft Azure using Microsoft Defender XDR and Microsoft Sentinel.

**What it covers**

- Microsoft 365 E5 trial and an admin account in Entra ID
- A Windows Server 2022 VM in Azure, with auto-shutdown
- Connected over RDP and found successful (4624) and failed (4625) logons in the Security log
- Sent VM, Defender XDR and Entra ID logs to Microsoft Sentinel
- Onboarded the VM to Defender for Endpoint and investigated the incident from a detection test
- Wrote a brute force detection rule for failed logons, tested it and investigated the alert
- Isolated the VM from Defender, confirmed it worked, then released it

**Tools used:** Microsoft Azure, Microsoft Sentinel, Microsoft Defender XDR, Microsoft Entra ID, KQL, Remmina, Windows Event Viewer

**What I learned:** _To be added_

---

## Disclaimer

These labs are for education only. All attack simulations are run in isolated environments on systems I own or am authorised to test.

## Copyright

Copyright (c) 2026 Mazen Khan. All rights reserved.

You are welcome to read and link to this work. Please do not copy or republish my write-ups, screenshots or diagrams without my permission.

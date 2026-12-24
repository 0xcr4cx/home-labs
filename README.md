# Home Labs

Hands-on SOC practice labs documenting my journey from beginner to advanced Blue Team operations. Each project has its own write-up.

## What this repo covers

- Building and securing lab environments
- SIEM, log analysis and threat hunting
- Detection engineering and MITRE ATT&CK mapping
- Incident response, automation and SOAR

## Projects

| Project | Main tools | Status |
|---------|------------|--------|
| [Azure XDR Lab](./06-azure-xdr-lab/) | Microsoft Sentinel, Defender XDR, KQL | In progress |
| [Active Directory and Splunk Lab](https://github.com/0xcr4cx/ad-splunk-soc-lab) | Active Directory, Splunk, Sysmon | Completed |
| [Suricata IDS Lab](./05-suricata-ids-lab/) | Suricata, Nmap | Completed |

---

### Azure XDR Lab

**Location:** [`06-azure-xdr-lab/`](./06-azure-xdr-lab/)

A cloud lab in Microsoft Azure using Microsoft Defender XDR and Microsoft Sentinel.

**Done so far**

- Microsoft 365 E5 trial and an admin account in Entra ID
- A Windows Server 2022 VM in Azure, with auto-shutdown
- Connected over RDP and found successful (4624) and failed (4625) logons in the Security log
- Sent VM, Defender XDR and Entra ID logs to Microsoft Sentinel
- Onboarded the VM to Defender for Endpoint and investigated the incident from a detection test
- Wrote a brute force detection rule for failed logons

**Tools used:** Microsoft Azure, Microsoft Sentinel, Microsoft Defender XDR, Microsoft Entra ID, KQL, Remmina, Windows Event Viewer

<!-- What I learned: add 3 or 4 lines in my own words -->

---

### Active Directory and Splunk Lab

**Location:** [ad-splunk-soc-lab](https://github.com/0xcr4cx/ad-splunk-soc-lab) (separate repository)

A small Windows domain that sends its logs to Splunk.

**What it covers**

- Setting up a Windows Server 2022 domain controller, users, groups and a domain-joined client
- Collecting Windows and Sysmon logs in Splunk
- Running a brute force attack from Kali Linux and finding it in the logs

**Tools used:** Windows Server 2022, Active Directory, Splunk, Sysmon, Kali Linux

---

### Suricata IDS Lab

**Location:** [`05-suricata-ids-lab/`](./05-suricata-ids-lab/)

A hands-on deployment of Suricata IDS on Ubuntu Server to monitor live network traffic and detect reconnaissance.

**What it covers**

- Installing and configuring Suricata on Ubuntu Server
- Setting up, updating and writing custom detection rules
- Detecting ping and Nmap scan activity in the logs

**Tools used:** Suricata, Nmap, Ubuntu Server

<!-- What I learned: add 3 or 4 lines in my own words -->

---

## Planned

- [SOC Automation](./02-soc-automation/): handle routine alerts automatically
- [SOAR EDR](./03-soar-edr/): detect a threat and respond to it with a playbook
- [Ultimate Cybersecurity Lab](./04-ultimate-cybersecurity-lab/): one network for attack, defence and monitoring

---

## Disclaimer

These labs are for education only. All attack simulations are run in isolated environments on systems I own or am authorised to test.

# SOC Home Lab – Building a Security Monitoring Environment

## 1. Project Overview

### Objective

The primary objective of this home lab is to build an isolated cybersecurity environment for generating, collecting, and analysing security telemetry.

The lab will simulate real-world attack scenarios to understand how security events are generated, detected, investigated, and analysed from a SOC Analyst's perspective.

### Lab Requirements

| Component | Purpose |
|---|---|
| Oracle VirtualBox | Virtualisation platform |
| Windows 10 Pro | Target machine |
| Kali Linux | Security testing and attack simulation |

## 2. Setting Up the Virtual Environment

After installing the required components, I created an isolated internal network in Oracle VirtualBox.

**Network name:** `intnet-lab`

I assigned this internal network to both the Windows 10 Pro virtual machine and the Kali Linux virtual machine.

This allows both virtual machines to communicate within an isolated network environment without exposing the lab directly to an external network.

**Network configuration:**

| Machine | IP address |
|---|---|
| Windows 10 Pro | `192.168.20.10` |
| Kali Linux | `192.168.20.11` |
| Subnet mask | `255.255.255.0` |

<img width="1066" height="662" alt="image" src="https://github.com/user-attachments/assets/24b17e37-78d2-4cf7-8df6-6360fdf48adb" />


## 3. Network Connectivity Verification

After configuring the static IP addresses, I performed a ping test to verify network connectivity between the two virtual machines.

Initially, pinging Windows from Kali Linux did not work because Windows Defender Firewall was blocking incoming ICMP echo requests.

However, pinging Kali Linux from Windows was successful.

This demonstrated that the two machines were connected to the same internal network, although Windows firewall rules were restricting certain incoming traffic.

*Screenshot: Successful ping test from Windows to Kali Linux.*

## 4. Windows Firewall Configuration

For initial connectivity and network scanning tests, I temporarily disabled Windows Defender Firewall within the isolated lab environment.

This allowed the Kali Linux machine to communicate with Windows services without the firewall filtering incoming connections.

**Security consideration:** Disabling the firewall is strictly for controlled lab experimentation. In a real production environment, firewall rules should be configured to allow only the required traffic rather than disabling the firewall entirely.

*Screenshot: Windows Defender Firewall configuration.*

## 5. Network Reconnaissance Using Nmap

After configuring the firewall, I used Nmap from Kali Linux to perform a network scan against the Windows virtual machine.

**Target IP:** `192.168.20.10`

The purpose of this scan was to identify exposed network services and understand which ports were accepting connections.

The scan identified the following open ports:

| Port | Service | Description |
|---|---|---|
| 135 | MSRPC | Microsoft Remote Procedure Call |
| 139 | NetBIOS-SSN | NetBIOS Session Service |
| 445 | SMB | Server Message Block |

These ports are commonly associated with Windows networking and file-sharing functionality.

Identifying exposed services is an important part of network reconnaissance because it helps security analysts understand the attack surface of a machine.

*Screenshot: Nmap scan results.*

## 6. Next Steps

The next stage of the lab will involve:

- Exploring Metasploit Framework.
- Simulating controlled attacks against the Windows machine.
- Generating security events and telemetry.
- Observing the resulting activity on the Windows machine.
- Collecting and analysing logs.
- Developing detection rules for suspicious activity.

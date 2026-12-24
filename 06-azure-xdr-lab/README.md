# Azure XDR Lab

[Back to all projects](../README.md)

**Status:** In progress

This project documents my build of a cloud security lab in Microsoft Azure.
The plan is to onboard Azure VMs to Microsoft Defender XDR, send their logs to
Microsoft Sentinel, then attack my own machines and work out how each step
shows up. Each part is added here once I have actually done it.

## Lab diagram

![Lab diagram showing the four phases: setup, telemetry, attack and detect, response](./lab-diagram.png)

Phases 1 to 3 are done. Phase 4 is planned.

## Objectives
- Set up a Microsoft 365 E5 tenant and an Azure subscription
- Deploy a Windows victim VM in Azure
- Onboard the VM to Microsoft Defender for Endpoint / Defender XDR
- Connect Defender XDR to Microsoft Sentinel
- Simulate attacks on my own VM and investigate them in Defender and Sentinel

## Environment
- Cloud: Microsoft Azure (Sweden Central)
- Tenant: Microsoft 365 E5 trial
- Victim VM: Windows Server 2022 Datacenter: Azure Edition
- Access: RDP from Linux with Remmina
- SIEM and XDR: Microsoft Sentinel and Microsoft Defender XDR

## Contents

| Part | What it covers |
|---|---|
| [01 Tenant Setup](./01-Tenant-Setup/) | Microsoft 365 E5 trial and admin account |
| [02 Azure VM Deployment](./02-Azure-VM-Deployment/) | Windows VM, RDP and logon events |
| [03 Sentinel Data Collection](./03-Sentinel-Data-Collection/) | Sending VM and Defender logs to Sentinel |
| [04 Defender for Endpoint](./04-Defender-for-Endpoint/) | Onboarding the VM and running a detection test |
| [05 Incident Investigation](./05-Incident-Investigation/) | Investigating the incident from the test |
| [06 Entra ID Logs](./06-Entra-ID-Logs/) | Sign-in logs and failed sign-ins |
| [07 Detection Rule](./07-Detection-Rule/) | Limiting RDP and writing a brute force rule |
| [08 Brute Force Test](./08-Brute-Force-Test/) | Testing the rule and investigating the alert |

## Next
- Practise response actions and simple automation

## Notes
- I used AI to help write the KQL queries as I am still learning KQL.
- Emails, IP addresses and IDs are blacked out in the screenshots.

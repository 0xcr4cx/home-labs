# Azure XDR Lab

[Back to all projects](../README.md)

**Status:** In progress

This project documents my build of a cloud security lab in Microsoft Azure.
The plan is to onboard Azure VMs to Microsoft Defender XDR, send their logs to
Microsoft Sentinel, then attack my own machines and work out how each step
shows up. Each part is added here once I have actually done it.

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

## Contents
- [Tenant setup](./01-Tenant-Setup/README.md)
- [Azure VM deployment](./02-Azure-VM-Deployment/README.md)

# Azure VM Deployment

[Back to Azure XDR Lab](../README.md)

## VM settings

| Setting | Value |
|---|---|
| Name | vm-win-victim01 |
| Region | Sweden Central |
| Size | Standard B2s v2 (2 vCPU, 8 GiB) |
| Image | Windows Server 2022 Datacenter: Azure Edition |
| Security | Trusted launch, Secure Boot and vTPM on |
| Disk | Standard SSD, deleted with VM |
| Network | New VNet, public IP, NSG allowing RDP 3389 |
| Auto-shutdown | 11:00 PM London time, email warning |
| Cost | $0.0956/hour while running |

![VM overview](./screenshots/vm-overview.png)

## Connecting

I connected to the VM over RDP from Linux using Remmina.

![RDP connected](./screenshots/rdp-connected.png)

## Checking logon events

I checked the VM's Security log in Event Viewer.

My own logon showed up as Event ID 4624:

![Event 4624](./screenshots/event-4624.png)

Filtering for Event ID 4625 showed no failed logons:

![No 4625 events](./screenshots/event-4625-none.png)

I then made two failed logon attempts on purpose (01:33:48 and 01:33:51), and they showed up as Event ID 4625:

![Event 4625 after the test](./screenshots/event-4625-failed.png)

## Cost control

Auto-shutdown is set for 11:00 PM, and I stop (deallocate) the VM when I'm not using it.

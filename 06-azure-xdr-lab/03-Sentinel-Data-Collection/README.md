# Sentinel Data Collection

[Back to Azure XDR Lab](../README.md)

The goal was to get logs from the VM and from Microsoft Defender into one place.

## Steps
1. Created a Log Analytics workspace and added Microsoft Sentinel to it.
2. Installed the Windows Security Events solution from Content hub.
3. Created a data collection rule for all security events. Azure installed the Azure Monitor Agent on the VM.
4. Set the workspace as primary in the Defender portal, so Sentinel and Defender XDR share one screen.
5. Connected Microsoft Defender XDR and Microsoft Entra ID.

![Primary workspace](./screenshots/primary-workspace.png)

![Connectors](./screenshots/connectors.png)

## Checking the logs

I ran a query to count the rows in each table. `SecurityEvent` and `Heartbeat` both had data, so the VM was sending logs.

```kql
search *
| summarize Rows = count() by $table
| sort by Rows desc
```

![Logs arriving](./screenshots/logs-arriving.png)

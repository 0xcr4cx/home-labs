# Incident Investigation

[Back to Azure XDR Lab](../README.md)

I investigated the incident created by the detection test.

![Incident graph](./screenshots/incident-graph.png)

## Findings

| Question | Answer |
|---|---|
| Who | My own account, using Azure Run command. The script ran as SYSTEM |
| What | A hidden PowerShell tried to download `1.exe`, save it as `invoice.exe` and run it |
| Where | vm-win-victim01 |
| When | 22 Dec 2026, 10:33 PM |
| Did it work | No sign that it did. The file was deleted and there was no record of it running |

## How I found it

The process tree shows the script came in through Azure Run command.

![Process tree](./screenshots/process-tree.png)

The script saves `1.exe` under the name `invoice.exe` to look harmless.

![Script content](./screenshots/script-content.png)

I searched for the file in the file and process tables. The last row is this incident.

```kql
union DeviceFileEvents, DeviceProcessEvents
| where Timestamp > ago(7d)
| where DeviceName == "vm-win-victim01"
| where FileName in~ ("invoice.exe")
| project Timestamp, ActionType, FileName, FolderPath, InitiatingProcessCommandLine
| order by Timestamp asc
```

![File deleted](./screenshots/file-deleted.png)

The Azure Activity log showed that my own account started Run command.

![Activity log](./screenshots/activity-log.png)

## MITRE ATT&CK

| Technique | ID |
|---|---|
| PowerShell | T1059.001 |
| Ingress Tool Transfer | T1105 |
| Masquerading | T1036 |

## Result

This was my own authorised test, so no further action was needed.

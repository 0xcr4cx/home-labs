# Detection Rule

[Back to Azure XDR Lab](../README.md)

## Limiting RDP

RDP was open to any address. I limited it to my own public IP.

![RDP rule](./screenshots/rdp-rule.png)

## Brute force rule

I had 4 failed logons in 7 days, all my own. I set the limit at 5, so normal typing mistakes do not raise an alert.

```kql
SecurityEvent
| where TimeGenerated > ago(7d)
| where EventID == 4625
| summarize Failures = count() by Account, IpAddress
| where Failures >= 5
```

| Setting | Value |
|---|---|
| Type | Custom detection in Defender |
| Runs | Every hour, over the last hour |
| Severity | Medium |
| MITRE ATT&CK | T1110 Brute Force |

![Custom detection](./screenshots/custom-detection.png)

## Next

The rule has not been tested yet. Next I will make failed RDP logons on purpose and investigate the alert.

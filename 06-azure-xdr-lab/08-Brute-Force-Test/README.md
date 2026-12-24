# Brute Force Test

[Back to Azure XDR Lab](../README.md)

I tested my [detection rule](../07-Detection-Rule/) by failing RDP logons on my own VM, then investigated the alert.

## The attack

I tried to sign in over RDP as `hacker01`, a user that does not exist. This made 12 failed logons (4625).

![Failed logons](./screenshots/failed-logons.png)

## The alert

The rule ran at 10:38 AM and raised a Medium alert. It counted 6 failures, most likely because the other logs arrived after the rule ran.

![Alert](./screenshots/alert.png)

## Did the attacker get in

I compared successful (4624) and failed (4625) logons.

```kql
SecurityEvent
| where TimeGenerated > ago(3h)
| where EventID in (4624, 4625)
| where IpAddress has "<my IP>"
| summarize Events = count(), First = min(TimeGenerated), Last = max(TimeGenerated) by EventID, Account, IpAddress
```

![Logon check](./screenshots/logon-check.png)

`hacker01` has no successful logon. The 4 successes are the VM admin account, from before the test.

## Findings

| Question | Answer |
|---|---|
| Who | `hacker01`, from my own IP address |
| What | 12 failed RDP logons |
| Where | vm-win-victim01 |
| When | 24 Dec 2026, 10:31 to 10:33 AM |
| Did it work | No |
| MITRE ATT&CK | T1110 Brute Force |

## Result

I closed the case as Benign Positive, Security Testing. The rule was right, but the activity was my own test.

![Case closed](./screenshots/case-closed.png)

## Lessons

- A failed connection is not a failed logon. My first tries never reached Windows, so there was no 4625.
- Logs take a few minutes to arrive. Check for them before blaming the rule.

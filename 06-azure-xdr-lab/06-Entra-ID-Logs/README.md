# Entra ID Logs

[Back to Azure XDR Lab](../README.md)

I checked that identity logs reach Sentinel. `SigninLogs` records people signing in. `AADNonInteractiveUserSignInLogs` records apps signing in for them.

![Entra tables](./screenshots/entra-tables.png)

`AuditLogs`, which records changes, was empty at first and received its first event later.

## Failed sign-in test

I entered a wrong password for my admin account, then signed in correctly.

```kql
SigninLogs
| where TimeGenerated > ago(7d)
| project TimeGenerated, UserPrincipalName, AppDisplayName, IPAddress, Location, ResultType, ResultDescription
| order by TimeGenerated desc
```

![Failed sign-ins](./screenshots/failed-signins.png)

`50126` means a wrong username or password, and `0` means success. Failures followed by a success can mean someone guessed the password. Here it was me.

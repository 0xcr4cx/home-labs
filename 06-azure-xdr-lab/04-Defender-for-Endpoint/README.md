# Defender for Endpoint

[Back to Azure XDR Lab](../README.md)

Security logs show logons. Defender for Endpoint shows what happens on the machine, such as processes and files.

## Onboarding

I turned on Defender for Servers Plan 2, which installed the `MDE.Windows` extension on the VM.

![VM extensions](./screenshots/vm-extensions.png)

## Detection test

I ran Microsoft's harmless test: a hidden PowerShell command that tries to download and run a file.

My first attempts raised no alert. Remmina had changed some of the characters I typed, so the command was broken. I sent the script through Azure Run command instead.

![Run command](./screenshots/run-command.png)

This raised three medium alerts, which Defender grouped into one incident.

![Alerts](./screenshots/alerts.png)

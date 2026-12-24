# Response

[Back to Azure XDR Lab](../README.md)

After the [brute force test](../08-Brute-Force-Test/), I practised containing the VM: isolate it, check that it worked, then release it.

## Before

RDP to the VM worked and the VM had internet access. The isolate action is in the device menu in Defender.

![Isolate action](./screenshots/isolate-action.png)

## Isolate the VM

I isolated the VM from the Defender portal. Isolation cuts the device off from the network, but Defender can still reach it.

![Device isolated](./screenshots/device-isolated.png)

My RDP session dropped and could not reconnect, so I knew the isolation worked.

![RDP dropped](./screenshots/rdp-dropped.png)

## Release the VM

I released the VM and checked Action center. It showed the release as completed, and RDP worked again.

![Release completed](./screenshots/release-completed.png)

## Summary

| Step | Portal showed | My check |
|---|---|---|
| Isolate | Isolated | RDP dropped |
| Release | Release from isolation completed | RDP connected again |

## Lessons

- Isolation stops a threat from spreading while I can still investigate.
- Do not trust the portal status alone. Test the connection too.
- Write a clear comment on every action, so the next analyst knows why it was done.

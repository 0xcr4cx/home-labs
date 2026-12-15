# Suricata IDS Deployment on Ubuntu Server

[Back to all projects](../README.md)

This project documents my hands-on implementation of Suricata IDS on an Ubuntu Server.
The goal was to understand how network-based intrusion detection works in a real-world
environment, including rule management, log analysis, and detection tuning.

## Objectives
- Deploy Suricata on Ubuntu Server
- Monitor live network traffic
- Detect reconnaissance attacks (e.g., ping, Nmap scans)
- Customize Suricata rules
- Reduce false positives through tuning

## Environment
- Host OS: Ubuntu (Host Machine)
- IDS Server: Ubuntu Server 22.04
- Network Mode: Bridged 
- Tools: Suricata, Nmap

## Why This Project
Instead of following Suricata documentation directly, this project focuses on:
- Practical troubleshooting
- Understanding why alerts trigger
- Writing and tuning custom rules

## Contents
- [Environment setup](./01-Environment-Setup/README.md)
- [Suricata installation](./02-Suricata-Installation/suricata-install.md)
- Rule management: [rule setup](./03-Rule-Management/rule-setup/README.md), [custom rules](./03-Rule-Management/custom-rules/README.md), [updating rules](./03-Rule-Management/update-suricata/README.md)
- Attack and logs: [attacks](./04-Attack-Logs/attack/README.md), [logs](./04-Attack-Logs/logs/README.md)

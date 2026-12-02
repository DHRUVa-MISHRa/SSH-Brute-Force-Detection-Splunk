# SSH Brute-Force Detection and Incident Response Using Splunk

## Overview

This project demonstrates how to monitor, detect, and investigate SSH authentication failures using Splunk Enterprise. It uses an isolated virtual lab to generate controlled failed login events, collect Linux authentication logs, identify suspicious source IP addresses, and document an incident-response workflow.

## Project Architecture

```text
Kali Linux (controlled test source)
        |
        v
Ubuntu Linux (SSH server)
        |
        v
Linux authentication logs (auth.log)
        |
        v
Splunk Enterprise
        |
        v
Detection and investigation
```

Splunk uses the `ssh_lab` index and `linux_secure` sourcetype for the lab data.

## Technologies

- Kali Linux
- Ubuntu Linux
- Splunk Enterprise
- SSH
- Linux authentication logs
- Splunk Search Processing Language (SPL)
- VMware Workstation

## Lab Environment

- **Test source:** Kali Linux
- **SSH target:** Ubuntu Linux
- **SIEM platform:** Splunk Enterprise
- **Index:** `ssh_lab`
- **Sourcetype:** `linux_secure`

## Key Activities

1. Prepare the isolated lab environment.
2. Configure the SSH service on the Ubuntu server.
3. Generate controlled failed SSH login attempts.
4. Collect and review Linux authentication logs in Splunk.
5. Identify source IP addresses with repeated failures.
6. Investigate the observed activity and document response steps.

## Detection Query

The following SPL search counts failed SSH password attempts by source IP:

```spl
index="ssh_lab" sourcetype="linux_secure" "Failed password"
| rex "from (?<attacker_ip>[0-9.]+)"
| stats count AS Failed_Attempts by attacker_ip
| sort - Failed_Attempts
```

## Project Contents

- `Documentation/` — practical lab guide PDF
- `Splunk-Queries/` — SPL searches and alert query
- `Configuration/` — example `inputs.conf`
- `Incident-Response/` — manual lab response playbook
- `Screenshots/` — screenshots of the practical implementation and detection results; redact sensitive details before sharing

## Reproduction

Follow the guide in `Documentation/` and use only your own isolated lab virtual machines. Do not run authentication tests against systems without explicit authorization.

## Learning Outcomes

- Understand basic SIEM operations.
- Analyze Linux authentication logs.
- Write SPL searches for SSH failure events.
- Identify and investigate suspicious login patterns.
- Practice a basic SOC analyst workflow.

## Status

Update this section as features are tested. Dashboard panels were reported as working by the project owner; alerting and response steps have not been independently verified.

## Disclaimer

This project is for educational purposes and is intended for use in an isolated, authorized lab environment only.

## Author

Your Name | MCA Final-Year Project

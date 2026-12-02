# SSH Brute Force — Lab Incident Response Playbook

1. **Detect:** Review the Splunk alert and confirm failed SSH events.
2. **Validate:** Check raw events, timestamp, target host, source IP and username.
3. **Scope:** Count failures by IP and username; look for any successful login.
4. **Contain (lab only):** From the Ubuntu VM console, use `sudo ufw deny from <LAB_KALI_IP> to any port 22 proto tcp`.
5. **Verify:** Confirm the firewall rule and test the expected SSH behaviour from Kali.
6. **Recover:** Remove the temporary rule with `sudo ufw status numbered` and `sudo ufw delete <RULE_NUMBER>` when appropriate; verify authorized SSH access.
7. **Document:** Record evidence, timestamps, queries, actions and outcome.

Only use against your own isolated lab. Do not block a remote admin connection or an address outside the lab.

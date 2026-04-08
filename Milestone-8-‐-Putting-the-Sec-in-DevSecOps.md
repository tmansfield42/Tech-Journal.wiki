# Milestone 8 ‐ Putting the Sec in DevSecOps

# Summary

In this milestone we automated the deployment of a Splunk SIEM environment on the Blue network using Ansible. A new Ubuntu VM was provisioned as the Splunk Enterprise server, and the Universal Forwarder was installed on an existing endpoint to ship logs to the server.

[splunk-config.yml](https://github.com/tmansfield42/Tech-Journal/blob/main/SEC-480/ansible/splunk-config.yml)

[splunk-agent.yml](https://github.com/tmansfield42/Tech-Journal/blob/main/SEC-480/ansible/splunk-agent.yml)

---

# 8.1 Deploying Splunk Enterprise

Used 480-utils to deploy a new Ubuntu linked clone onto the Blue network and ran the existing ubuntu-config.yml playbook to post-provision it with a static IP (10.0.5.35), SSH keys, sudoers, and hostname (SplunkUbuntu).

### Splunk Server Playbook

The splunk-config.yml playbook does the server installation. It uses `vars_prompt` to get the admin password so nothing is hardcoded. 

- Downloads the Splunk 9.4.1 `.deb` to `/tmp/` via `get_url`
- Installs it using the `apt` module with `deb:`
- Starts Splunk with `--accept-license --answer-yes --no-prompt --seed-passwd` to fully automate the first-run setup
- Runs `enable boot-start` to persist Splunk across reboots
- Enables receiving on port 9997 for forwarder connections
- Opens ports 8000 and 9997 via ufw

[splunk-config.yml](https://github.com/tmansfield42/Tech-Journal/blob/main/SEC-480/ansible/splunk-config.yml)

---

# 8.2 Deploying the Splunk Universal Forwarder

With the server running, the next step was installing the agent on Ubuntu1 (10.0.5.30) to send logs to splunk.

### Forwarder Playbook

The splunk-agent.yml playbook is similar to the server playbook. It downloads the forwarder `.deb`, installs it, seeds the password, and enables boot-start. 

`splunk add forward-server 10.0.5.35:9997`: points the agent at the Splunk server

`splunk add monitor /var/log`: tells the forwarder what to ship

The playbook ends with `splunk restart` to apply all changes.

[splunk-agent.yml](https://github.com/tmansfield42/Tech-Journal/blob/main/SEC-480/ansible/splunk-agent.yml)

---

# Troubleshooting

### enable listen 9997 permissions error

After the server playbook ran, the `enable listen 9997` task was failing with a permissions error. The issue was that `enable boot-start` sets Splunk to run as the `michael` user, but `/opt/splunk` still had root ownership at that point in the playbook, so Splunk couldn't write what it needed. The fix was running the following manually after the playbook completed:

```
sudo chown -R michael:michael /opt/splunk
sudo /opt/splunk/bin/splunk enable listen 9997 -auth admin:<password>
```

### No events appearing in Splunk web UI

After the 2nd playbook ran, nothing was showing up in Splunk so I had to verify the agent was actually running and pointed at the right place:

`sudo /opt/splunkforwarder/bin/splunk list forward-server -auth admin:<password>`

The connection showed as active so the forwarder was fine. The actual issue was the search time range in the UI. 

Search `index=* earliest=-15m` with a 15 min time window and it catches recent events
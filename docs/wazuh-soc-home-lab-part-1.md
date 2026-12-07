# Building a SOC Home Lab: Deploying Wazuh & Enabling Archive Logs

> Part 1 of my SOC home lab series: installing Wazuh on Ubuntu Server, enabling raw archive logging, and verifying telemetry in Discover.

## Overview

Wazuh acts as a central SIEM (Security Information and Event Management) and XDR (Extended Detection and Response) system. It collects logs from computers on the network, checks for threats, and displays alerts on a single dashboard.

My goal for Part 1 was to get the Wazuh server running on an Ubuntu virtual machine and enable archive logs so I can save and search all raw data—not just alerts.

## 1. Set up the virtual machine

I created a new virtual machine in VMware Workstation to host the Wazuh manager.

| Setting | Value |
| --- | --- |
| Operating system | Ubuntu Server 24.04 LTS |
| CPU | 2 cores |
| Memory | 8 GB RAM |
| Storage | 100 GB |
| Network | NAT mode |

After installing Ubuntu, I updated the system packages:

```bash
sudo apt update && sudo apt upgrade -y
```

I also enabled SSH so I could control the Ubuntu server from my host computer's terminal.

## 2. Install the Wazuh server

I used the official Wazuh quickstart installation script:

```bash
curl -sO https://packages.wazuh.com/4.x/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

When the installer finished, it provided an administrator username and password. I opened the dashboard using the server's IP address at `https://<server-ip>` and confirmed that it loaded.

> **Credential safety:** Keep the generated administrator password private. Do not commit credentials or include them in screenshots.

## 3. Enable archive logs (raw telemetry)

By default, Wazuh saves logs that trigger a security alert. For a SOC lab, I also wanted to capture raw events so I could search through them later.

### Update `ossec.conf`

I opened the main manager configuration:

```bash
sudo nano /var/ossec/etc/ossec.conf
```

Under the `<global>` section, I set both log options to `yes`:

```xml
<global>
  <logall>yes</logall>
  <logall_json>yes</logall_json>
</global>
```

### Update `filebeat.yml`

Next, I edited the Filebeat configuration so it would send archive logs to the indexer:

```bash
sudo nano /etc/filebeat/filebeat.yml
```

Under `wazuh.archives`, I enabled the archive input:

```yaml
wazuh.archives:
  enabled: true
```

### Restart the services

I restarted both services so the changes would take effect:

```bash
sudo systemctl restart wazuh-manager
sudo systemctl restart filebeat
```

## Troubleshooting: missing archive index pattern

While creating the `wazuh-archives*` index pattern in the dashboard, I got an error saying that the pattern did not match any indices.

### Cause

I checked `ossec.conf` again and noticed that `<logall>` was set to `yes`, but `<logall_json>` was still set to `no`. Filebeat needs the JSON-formatted logs to create the archive index, so no archive data was being sent.

### Fix

I set the JSON option to `yes`:

```xml
<logall_json>yes</logall_json>
```

Then I restarted `wazuh-manager` and `filebeat`. After waiting about a minute for new logs to generate, I searched for `wazuh-archives*` again in the dashboard, and it found the `wazuh-archives-4.x-*` index.

## 4. Verify archive data in Discover

To finish setting up the index pattern:

1. Enter `wazuh-archives*` as the pattern name.
2. Select `@timestamp` as the time field.
3. Click **Create index pattern**.
4. Open **Discover**, select the `wazuh-archives*` pattern, and confirm raw logs appear in the timeline.

Seeing raw events in Discover confirmed that the archive logs were flowing into the indexer. The Wazuh server was now ready for the next stage of the lab: connecting monitored endpoints and collecting richer telemetry.

## Lab architecture

![Wazuh SOC lab architecture](../Architecture.png)

## Continue the series

- [Part 2: Connecting Wazuh agents and ingesting Sysmon telemetry](https://medium.com/@oscar.cabrera1112/building-my-home-soc-lab-connecting-wazuh-agents-ingesting-sysmon-telemetry-part-2-6a69c85ae7f8?postPublishedType=initial)

[Back to the repository README](../README.md)

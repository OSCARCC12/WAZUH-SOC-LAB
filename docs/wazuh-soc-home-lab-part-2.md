# Building My Home SOC Lab: Connecting Wazuh Agents & Ingesting Sysmon Telemetry (Part 2)

> Part 2 of my home SOC lab series: connecting Windows and Linux endpoints to Wazuh, then confirming that endpoint and Sysmon telemetry reaches the dashboard.

**Author:** Oscar Cabrera  
**Published:** September 1, 2026  
**Estimated reading time:** 4 minutes

## Overview

Setting up a SIEM in my home lab is one of the best ways to get hands-on experience with threat detection, log ingestion, and security operations. In this part, I connected endpoints to my Wazuh manager, configured Sysmon telemetry, and checked that events were flowing into the dashboard.

The lab uses a Wazuh manager on Ubuntu, a Windows 11 virtual machine named `Oscar-Windows`, and an Ubuntu 24.04 endpoint named `Oscar-Linux`. Both endpoints run the Wazuh agent.

## 1. Lab setup

| System | Role |
| --- | --- |
| Ubuntu Server | Wazuh manager and dashboard |
| Windows 11 (`Oscar-Windows`) | Monitored endpoint with Wazuh agent and Sysmon |
| Ubuntu 24.04 (`Oscar-Linux`) | Monitored endpoint with Wazuh agent and Sysmon for Linux |

## 2. Install and register the Wazuh agents

I generated the deployment details from **Deploy new agent** in the Wazuh dashboard. Substitute the manager's reachable IP address for `<MANAGER_IP>`; do not include the angle brackets literally. Make sure the endpoints can reach the manager on the ports required by the Wazuh deployment.

### Windows agent

From PowerShell running as Administrator, I downloaded and installed the Wazuh agent, configured the manager address and agent name, and started the service:

```powershell
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.7-1.msi -OutFile $env:TEMP\wazuh-agent.msi
msiexec.exe /i $env:TEMP\wazuh-agent.msi /q WAZUH_MANAGER='<MANAGER_IP>' WAZUH_AGENT_NAME='Oscar-Windows'
NET START Wazuh
```

### Ubuntu Linux agent

After connecting to the Ubuntu endpoint over SSH, I downloaded and installed the Debian package with the manager address and agent name, then enabled and started the service:

```bash
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.14.7-1_amd64.deb
sudo WAZUH_MANAGER='<MANAGER_IP>' WAZUH_AGENT_NAME='Oscar-Linux' dpkg -i ./wazuh-agent_4.14.7-1_amd64.deb
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

The package URL above is for the amd64 build shown in my lab. Use the package and configuration instructions matching your endpoint architecture and Wazuh manager version.

### Confirm agent status

In the Wazuh dashboard's **Endpoints** view, I confirmed that both agents were active:

| Agent ID | Name | Operating system | Status |
| --- | --- | --- | --- |
| 001 | `Oscar-Windows` | Windows 11 Pro | Active |
| 002 | `Oscar-Linux` | Ubuntu 24.04 LTS | Active |

![Wazuh endpoints showing active Windows and Linux agents](Screenshot%202026-12-07%20121457.png)

*The Endpoints page shows Oscar-Windows and Oscar-Linux as active agents.*

## 3. Verify initial archive events

Before configuring Sysmon, I checked basic event flow. In **Discover**, I selected the `wazuh-archives-*` index pattern and filtered on `agent.name: Oscar-Windows`. Windows system events and Security Configuration Assessment (SCA) policy scan events were visible.

This confirms the endpoint is sending data to the manager and gives a baseline to compare against after adding Sysmon.

![Initial Windows archive events in Wazuh Discover](Screenshot%202026-12-07%20121501.png)

*Initial archive events for Oscar-Windows in the wazuh-archives index.*

## 4. Install Sysmon and forward Windows telemetry

### Install Sysmon on Windows

Standard Windows event logs do not always provide the process-level detail I wanted for this lab. I installed Sysmon using a community configuration file. From an elevated PowerShell session in the directory containing Sysmon and the configuration file, I ran:

```powershell
.\Sysmon.exe -i .\sysmonconfig.xml
```

Use a trusted, reviewed Sysmon configuration appropriate to your environment.

![Sysmon installed and running in Windows](Screenshot%202026-12-07%20121505.png)

*Sysmon installs, loads the configuration, starts the SysmonDrv driver, and begins monitoring.*

### Configure the Wazuh agent to collect the Sysmon channel

The Wazuh agent needs an event-channel entry to collect Sysmon Operational events. I opened `C:\Program Files (x86)\ossec-agent\ossec.conf` as Administrator and added this within the configuration's `<ossec_config>` element:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

After saving the file, I restarted the Wazuh agent from an elevated PowerShell prompt:

```powershell
NET STOP Wazuh
NET START Wazuh
```

In the dashboard, I searched for Sysmon events while filtering on `agent.name: Oscar-Windows`. Process execution details then appeared in the event stream.

![Windows Sysmon process telemetry in Wazuh Discover](Screenshot%202026-12-07%20121514.png)

*Expanded Windows Sysmon event data, including process and parent-process details.*

## 5. Add Sysmon for Linux

I also set up Sysmon for Linux on the Ubuntu endpoint. In this lab, its events were made available through journald/syslog, which the Wazuh agent collects. Filtering the `wazuh-archives-*` data for `agent.name: Oscar-Linux` and searching for Sysmon confirmed that Linux process and system events were arriving.

> This section records the observed result from my setup. Installation and event-forwarding steps can differ by Linux distribution and Sysmon for Linux version; consult the upstream project and Wazuh documentation for the exact procedure for your system.

![Linux Sysmon logs in Wazuh Discover](Screenshot%202026-12-07%20121522.png)

*Sysmon events collected from the Ubuntu agent and indexed in Wazuh Discover.*

## Agent installation evidence

The following screenshots document package installation and agent service startup on the two endpoints.

![Windows Wazuh agent installation and service startup](Screenshot%202026-12-07%20121529.png)

![Ubuntu Wazuh agent package installation](Screenshot%202026-12-07%20121534.png)

Additional dashboard and event screenshots:

- [Wazuh archive event view](Screenshot%202026-12-07%20121003.png)
- [Wazuh agent dashboard view](Screenshot%202026-12-07%20121013.png)
- [Wazuh telemetry details](Screenshot%202026-12-07%20121022.png)

## Final thoughts

Connecting the Windows and Linux agents and getting Sysmon events into Wazuh was a major step for my home SOC lab. Process-level visibility on both operating systems gives me a clearer view of endpoint activity than basic system logs alone.

Next, I plan to generate controlled lab activity and write custom detection rules to identify it.

## Continue the series

- [Part 1: Deploying Wazuh and enabling archive logs](wazuh-soc-home-lab-part-1.md)
- [Back to the repository README](../README.md)
- [Original Part 2 post on Medium](https://medium.com/@oscar.cabrera1112/building-my-home-soc-lab-connecting-wazuh-agents-ingesting-sysmon-telemetry-part-2-6a69c85ae7f8?postPublishedType=initial)

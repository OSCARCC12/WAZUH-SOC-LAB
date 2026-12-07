# SOC Home Lab: Wazuh SIEM + Attack Simulation Environment

## Overview

This repository documents my personal Security Operations Center (SOC) home lab, built to simulate real-world cyber attacks, generate security telemetry, and practice detection engineering using:

- Wazuh SIEM
- Windows 11 monitored endpoint
- Kali Linux attacker machine
- Metasploitable2 vulnerable target
- Ubuntu Server
- VMware Workstation

This lab is designed to replicate the workflow of a SOC analyst: monitoring, detecting, analyzing, and responding to security events.

## Lab articles

1. [Building a SOC Home Lab: Deploying Wazuh & Enabling Archive Logs](docs/wazuh-soc-home-lab-part-1.md) — deploy the Wazuh manager on Ubuntu Server, enable JSON archive logs, and verify raw telemetry in Discover.
2. [Building My Home SOC Lab: Connecting Wazuh Agents & Ingesting Sysmon Telemetry (Part 2)](docs/wazuh-soc-home-lab-part-2.md) — connect Windows and Ubuntu endpoints, verify agent events, and collect Sysmon telemetry.

## Architecture

Below is the high-level architecture of the lab environment.

![Wazuh SOC lab architecture](Architecture.png)

### Core components

- **Wazuh Manager + Dashboard:** SIEM, file integrity monitoring (FIM), security configuration assessment (SCA), MITRE ATT&CK, centralized log collection and analysis, and web UI for monitoring.
- **Windows 11 endpoint:** Wazuh agent installed, with Sysmon for advanced telemetry; primary monitored workstation.
- **Kali Linux (attacker):** used in the isolated lab to generate test activity and security telemetry.
- **Metasploitable2 (victim):** intentionally vulnerable target for controlled lab exercises.
- **Ubuntu Server:** hosts the Wazuh manager and can optionally be monitored as a separate host.

## Part 1: Deploy Wazuh and enable archive logs

The full walkthrough is in [Building a SOC Home Lab: Deploying Wazuh & Enabling Archive Logs](docs/wazuh-soc-home-lab-part-1.md).

The first part sets up Wazuh on an Ubuntu Server 24.04 LTS virtual machine, enables raw JSON archive logging, configures Filebeat to forward archive events, and verifies that the `wazuh-archives*` index is available in Discover.

## Part 2: Connect agents and ingest Sysmon telemetry

The [Part 2 walkthrough](docs/wazuh-soc-home-lab-part-2.md) connects Windows 11 and Ubuntu 24.04 endpoints to the manager, verifies that both agents are active, and configures collection of Windows Sysmon event-channel data. It also documents the observed Linux Sysmon telemetry in the Wazuh archive index.

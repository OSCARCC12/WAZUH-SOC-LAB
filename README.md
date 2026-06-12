SOC Home Lab — Wazuh SIEM + Attack Simulation Environment

📌 Overview

This repository documents my personal Security Operations Center (SOC) Home Lab, built to simulate real‑world cyber attacks, generate security telemetry, and practice detection engineering using:

Wazuh SIEM

  Windows 11 monitored endpoint
  Kali Linux attacker machine
  Metasploitable2 vulnerable target
  Ubuntu Server
  VMware Workstation

This lab is designed to replicate the workflow of a real SOC analyst: monitoring, detecting, analyzing, and responding to security events.

🏗 Architecture

Below is the high‑level architecture of the lab environment.

Core Components

  Wazuh Manager + Dashboard
  SIEM, FIM, SCA, MITRE ATT&CK
  Central log collection and analysis
  Web UI for monitoring

Windows 11 Endpoint

  Wazuh agent installed
  Sysmon for advanced telemetry
  Primary monitored workstation
  Windows monitoring details

Kali Linux (Attacker)

  Used for scanning, exploitation, brute force, and red‑team activity
  Kali role

Metasploitable2 (Victim)

  Vulnerable target system
  Used to simulate real‑world attacks
  Metasploitable2 role

Ubuntu Server

  Optional monitored host
  Can run services (web server, SSH, etc.)
  Ubuntu role
    

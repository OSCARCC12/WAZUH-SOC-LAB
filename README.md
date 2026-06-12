SOC Home Lab Architecture

Overview

This architecture represents a complete SOC home lab environment using Wazuh as the SIEM, multiple monitored endpoints, an attacker machine, and a vulnerable target for exploitation and detection engineering.

Core Components

Wazuh Manager

  SIEM, FIM, SCA, MITRE ATT&CK correlation
  Central log collection and analysis
  Web dashboard for monitoring

Windows 11 Endpoint

  Wazuh agent installed
  Sysmon for advanced telemetry
  Primary monitored workstation

Kali Linux

  Attacker machine
  Used for scanning, exploitation, brute force, and red‑team activity
  Metasploitable2
  Vulnerable target system
  Used to simulate real‑world attacks and generate alerts

Ubuntu Server

  Optional monitored host
  Can run services (web server, SSH, etc.)
  Additional log source for Wazuh



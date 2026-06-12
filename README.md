SOC Home Lab Architecture

Overview

This architecture represents a complete SOC home lab environment using Wazuh as the SIEM, multiple monitored endpoints, an attacker machine, and a vulnerable target for exploitation and detection engineering.

Diagram

┌──────────────────────────┐
│      Wazuh Manager       │
│  + Wazuh Dashboard (UI)  │
│  SIEM / FIM / SCA / MITRE│
└─────────────┬────────────┘
│
│ (Agent Logs, Events)
│
┌──────────────────────────┐            │            ┌──────────────────────────┐
│      Windows 11 VM       │────────────┘            │     Ubuntu Server VM     │
│  Sysmon + Wazuh Agent    │                         │   Wazuh Agent Installed  │
│  Endpoint Telemetry      │                         │   Optional Web Services  │
└──────────────────────────┘                         └──────────────────────────┘
▲
│ (Attacks, Scans)
│
┌──────────────────────────┐
│       Kali Linux VM      │
│  Attacker Machine        │
│  Nmap / Hydra / MSF      │
└──────────────────────────┘
│
│ (Exploitation)
▼
┌──────────────────────────┐
│   Metasploitable2 VM     │
│ Vulnerable Target System │
│ Wazuh Agent Installed    │
└──────────────────────────┘

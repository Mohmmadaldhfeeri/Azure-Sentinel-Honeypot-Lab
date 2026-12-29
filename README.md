# Azure Sentinel Honeypot Lab

A cloud honeypot built on **Microsoft Azure** and monitored with **Microsoft Sentinel**, designed to capture, detect, and visualize real-world attacks against an intentionally exposed Windows virtual machine.

> Senior capstone project — Bachelor in Cybersecurity, University of Hafar Al-Batin (2026). Grade: **A+**

---

## The idea

Attackers constantly scan the internet for exposed remote-access services. This lab turns that behaviour into a detection exercise:

1. A Windows VM is deployed in Azure and **deliberately exposed to the internet** (RDP open, host firewall disabled) so it attracts real brute-force login attempts.
2. Windows security events from the VM are streamed into a **Log Analytics Workspace** through Data Collection Rules (DCR).
3. **Microsoft Sentinel** (SIEM) sits on top of that workspace, where the events are hunted and analyzed with **KQL** (Kusto Query Language).
4. Custom **geolocation workbooks** plot where the attacks come from on a world map, the same way a SOC analyst would triage them.

The result is a small, working model of a **Security Operations Center (SOC)** workflow: collect → detect → investigate → visualize.

## Architecture

```mermaid
flowchart LR
    A[Internet attackers<br/>RDP brute force] --> B[Windows VM honeypot<br/>Azure · RG-SOC-LAB]
    B -->|Windows Security Events<br/>via Data Collection Rules| C[Log Analytics<br/>Workspace]
    C --> D[Microsoft Sentinel<br/>SIEM]
    D --> E[KQL hunting<br/>queries]
    D --> F[Geolocation attack<br/>map workbook]
```

![Azure resource group](Resource%20Group%20(RG-SOC-LAB).jpeg)

## Honeypot configuration

The VM's host firewall was disabled and the Network Security Group (NSG) was opened so the machine would be reachable — and therefore attacked — from the internet. This is intentional: a honeypot only works if attackers can reach it. The VM held no real data and was isolated in its own resource group (`RG-SOC-LAB`).

![Firewall disabled on the honeypot VM](Firewall.jpeg)

![Network Security Group rules](NSG.jpeg)

## Detection with KQL

Failed logons are Windows **Event ID 4625**. This query ranks the attacking source IPs by number of failed attempts:

```kql
SecurityEvent
| where EventID == 4625
| summarize FailedAttempts = count() by IpAddress
| order by FailedAttempts desc
```

Enriching those IPs with geolocation data in a Sentinel workbook produces the attack map:

![Attack map — origins of brute-force attempts](Attack%20Map.jpeg)

## What the lab showed

- An exposed RDP service attracts brute-force attempts from multiple countries within hours.
- Attacker IPs, attempt counts, and timing patterns are visible directly in Sentinel through KQL.
- Geolocation workbooks turn raw log rows into a map a SOC analyst can triage at a glance.
- The full loop — log collection, SIEM ingestion, hunting, visualization — mirrors an entry-level SOC analyst workflow.

## Technologies

| Area | Tools |
| --- | --- |
| Cloud | Microsoft Azure (VM, NSG, resource groups) |
| SIEM | Microsoft Sentinel |
| Log management | Log Analytics Workspace, Data Collection Rules |
| Query language | KQL (Kusto Query Language) |
| Target service | Windows RDP (Event ID 4625 — failed logon) |

## Skills demonstrated

- SIEM deployment and configuration (Microsoft Sentinel)
- Log ingestion pipeline design (DCR → Log Analytics)
- Threat hunting and investigation with KQL
- Attack visualization with Sentinel workbooks
- Cloud network security fundamentals (NSG rules, exposure management)
- SOC analyst workflow: detection, triage, and reporting

## Safety note

This was a controlled lab. The honeypot VM contained no production data, lived in an isolated resource group, and was decommissioned after the project. Never expose a real system this way.

## Status

✅ Completed

## Author

**Mohmmad Aldhfeeri** — [Portfolio](https://mohmmad.site) · [LinkedIn](https://www.linkedin.com/in/mohmmad-aldhfeeri-72383b3a8)

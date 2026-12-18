# Local SOC & SIEM Monitoring Lab (Wazuh, Filebeat, Windows 10)

A local Security Operations Center (SOC) and SIEM lab built in **VirtualBox** to collect, index, and analyze endpoint security events from a **Windows 10** virtual machine (`SOC-Windowsss10`) using **Wazuh** (Manager, Indexer, Dashboard) and **Filebeat** (`7.10.2`) on an **Ubuntu** host (`ROS2`).

## Lab Architecture

- **SIEM & Monitoring Host (`ROS2` - Ubuntu):** Runs `wazuh-manager`, `wazuh-indexer`, `wazuh-dashboard`, and `filebeat` (`7.10.2`), forwarding alerts into `wazuh-alerts-4.x-*` indices.
- **Monitored Windows Endpoint (`SOC-Windowsss10` - Windows 10):** Generates endpoint and account management events (such as `net user` creation and deletion) forwarded to Wazuh Manager.

## Key Engineering & Troubleshooting Highlights

1. **Filebeat Stability & Log Management:** Handled memory constraints and `alerts.json` log growth by clearing stale alert data, resetting the Filebeat registry when needed, and verifying core service health.
2. **Index Template & Mapping Conflict Resolution (`mapper_parsing_exception`):** Fixed `HTTP 400` indexing errors caused by a `host` mapping conflict (`keyword` vs. object) by updating `/etc/filebeat/wazuh-template.json` to define `host` as an `object` (`properties.name` as `keyword`), re-uploading the template, and recreating the daily index.
3. **Log Ingestion & Threat Hunting Verification:** Confirmed active indexing (`green` health, `50` indexed documents, `428.7kb` storage size) and reviewed MITRE ATT&CK visibility in Wazuh Threat Hunting.

## Verification & Screenshots

- **Wazuh Threat Hunting Dashboard:** `docs/threat-hunting-dashboard.png`
- **Index Health & Service Status:** `docs/index-verification.png`

## Verification Screenshots
- ![Wazuh Verification 1](docs/Screenshot%20from%202026-12-18%2016-16-43.png)
- ![Wazuh Verification 2](docs/Screenshot%20from%202026-12-18%2016-17-36.png)

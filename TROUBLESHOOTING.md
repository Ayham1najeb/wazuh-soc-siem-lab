# Troubleshooting Notes

## 1. Service Health Check
- Command: `sudo systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard filebeat`
- Expected: `active` for all four services.

## 2. Index Mapping Conflict (`mapper_parsing_exception`)
- Symptom: `HTTP 400` when Filebeat tried to index alerts containing a `host` object (`{"name": "ROS2"}`).
- Fix: Updated `/etc/filebeat/wazuh-template.json` so `host` is mapped as an `object` (`properties.name` as `keyword`), re-uploaded the template, recreated the daily index, and restarted `filebeat`.

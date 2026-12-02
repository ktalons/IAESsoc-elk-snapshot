# DLQ Watcher

**dlq-watcher.py** periodically scans Logstash DLQ directories and sends a Microsoft Teams alert when a pipeline exceeds size or growth thresholds.

## Run on Onix

```bash
cd stack/logstash/scripts
docker exec -it logstash python3 /usr/share/logstash/dlq-watcher.py
```
### Documentation
- SOC Analyst Guide (not in this snapshot)
---
<img width="1130" height="804" alt="watcher" src="https://github.com/user-attachments/assets/7a724db5-e64f-4154-b4f8-b49f9b1bd7a4" />

---
### License
Internal project utility. Add a license if you want this redistributed outside the team.

[Back to the documentation index](docs/README.md)

# Docker deployment

Follow the [setup guide](../doc/setup.md) for the complete deployment.

[docker-compose.yaml](docker-compose.yaml) runs the complete stack. [local.docker-compose.yaml](local.docker-compose.yaml) starts Qdrant and Copilot CLI for host development.

Install cron job to automatically ingest work items at 01:00 AM.

```bash

crontab -e

# Insert
0 1 * * * /usr/bin/curl -X POST "https://URL_OF_FRONTEND/api/v1/work-items/ingest/import-polarion" > /dev/null 2>&1
```

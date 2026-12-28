# VPS monitoring stack
Prometheus collects metrics, Grafana shows them, Alertmanager sends alerts to Discord.

## Setup
1. `cp .env.example .env` and set a strong password.
2. Create a Discord webhook (channel settings > Integrations) and save it:
   `printf '%s' 'WEBHOOK_URL' > secrets/discord_webhook && chmod 644 secrets/discord_webhook`
3. Put your app URLs in `prometheus/prometheus.yml`.
4. `docker compose up -d`
5. From your laptop: `ssh -L 3000:localhost:3000 -L 9090:localhost:9090 user@your-vps`
6. Check http://localhost:9090/targets (all should be UP).
7. In Grafana (http://localhost:3000, user `admin`): Dashboards > New > Import, IDs 1860 (host) and 14282 (containers).

## Test an alert
`docker compose stop node-exporter`, wait about 3 minutes, check Discord, then `docker compose start node-exporter`.

# Fleet Stats Dashboard

Real-time server monitoring dashboard for the Bolex homelab.

## Features

- **8 servers** monitored via SSH every 60 seconds
- **Real-time metrics**: CPU, memory, disk, load, Docker containers, apt updates
- **24h trend graphs** (Chart.js with dark theme)
- **7-day data retention** (SQLite)
- **Auto-refresh** every 60 seconds
- **Mobile-responsive** design

## Servers

| Server | IP | User |
|--------|-----|------|
| PiNet1 | 192.168.2.200 | clawdio |
| PiNet2 | 192.168.2.205 | clawdio |
| Bentomo_Net | 192.168.2.201 | clawdio |
| Nextcloud | 192.168.2.210 | clawdio |
| OpenClaw | 192.168.2.60 | clawdio |
| Bolex-Cloud-1 | 79.72.49.182 | alex |
| Bolex-Cloud-2 | 130.110.233.63 | alex |
| WSL2 | 192.168.2.5 | alex |

## Deployment

### Prerequisites

- Docker & Docker Compose
- SSH keys for all servers (mounted at `/ssh-keys/`)
- SSH config with aliases (`ssh-config`)

### Quick Start

1. Copy the example env file:
   ```bash
   cp .env.example .env
   # Edit .env and set a strong API key
   ```

2. Build and run:
   ```bash
   docker compose up -d
   ```

3. Access the dashboard at `http://<host>:8883/`

### Configuration

- **Port**: Change in `docker-compose.yml` (default: 8883)
- **API Key**: Set in `.env` file (used for data ingestion endpoint)
- **SSH Keys**: Mount your `.ssh` directory at `/ssh-keys/`
- **SSH Config**: The `ssh-config` file defines server aliases
- **Data Retention**: 7 days (configurable in `backend/collector.py`)

## Architecture

```
┌──────────────┐     SSH      ┌──────────┐
│  Collector   │──────────────│ 8 Servers │
│  (Python)    │              └──────────┘
│  Every 60s   │
└──────┬───────┘
       │ SQLite
┌──────┴───────┐
│   FastAPI    │
│   Backend    │
│   :8883/api  │
└──────┬───────┘
       │
┌──────┴───────┐
│   Frontend   │
│   Chart.js   │
│   :8883/     │
└──────────────┘
```

## API Endpoints

- `GET /` — Dashboard frontend
- `GET /api/latest` — Latest metrics for all servers
- `GET /api/history/{server}?hours=24` — Time series data
- `POST /api/ingest` — Push metrics (requires API key)

## License

MIT
# Dozzle (Log Viewer)

  

Real-time Docker container log viewer in the browser.

  

## docker-compose.yml

**File:** `/opt/docker/dozzle/docker-compose.yml`

  

```yaml

services:

  dozzle:

    image: amir20/dozzle:latest

    container_name: dozzle

    restart: unless-stopped

    volumes:

      - /var/run/docker.sock:/var/run/docker.sock:ro

    networks:

      - proxy

  

networks:

  proxy:

    external: true

```

  

## Deploy

```bash

cd /opt/docker/dozzle && docker compose up -d

```

  

## Access

Go to `https://logs.YOUR_DOMAIN` — no login required, shows all container logs in real-time.
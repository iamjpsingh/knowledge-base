# Beszel (Server Monitoring)

Lightweight server monitoring with CPU, RAM, disk, network, and Docker stats.

## Hub - docker-compose.yml

**File:** `/opt/docker/beszel/docker-compose.yml`

  

```yaml

services:

  beszel:

    image: henrygd/beszel

    container_name: beszel

    restart: unless-stopped

    volumes:

      - beszel_data:/beszel_data

    networks:

      - proxy

  

volumes:

  beszel_data:

  

networks:

  proxy:

    external: true

```

  

## Agent - docker-compose-agent.yml

**File:** `/opt/docker/beszel/docker-compose-agent.yml`
  

> [!warning]

> Deploy this AFTER creating account in Beszel UI and getting the key/token.

  

```yaml

services:

  beszel-agent:

    image: henrygd/beszel-agent

    container_name: beszel-agent

    restart: unless-stopped

    volumes:

      - /var/run/docker.sock:/var/run/docker.sock:ro

      - beszel_agent_data:/var/lib/beszel-agent

    environment:

      LISTEN: "45876"

      KEY: "YOUR_BESZEL_PUBLIC_KEY"

      TOKEN: "YOUR_BESZEL_TOKEN"

      HUB_URL: "https://monitor.YOUR_DOMAIN"

    networks:

      - proxy

  

volumes:

  beszel_agent_data:

  

networks:

  proxy:

    external: true

```

  

## Deploy

```bash

# 1. Start hub first

cd /opt/docker/beszel && docker compose up -d

  

# 2. Create account at https://monitor.YOUR_DOMAIN

  

# 3. Add system in UI → get key and token

  

# 4. Update docker-compose-agent.yml with key/token

  

# 5. Start agent

docker compose -f docker-compose-agent.yml up -d

```
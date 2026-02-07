# Portainer CE (Container Management)


Web UI for managing Docker containers, images, volumes, and networks.

Do it in simple way form here

```bash
cat > /opt/docker/portainer/docker-compose.yml << 'EOF'
networks:
  proxy:
    external: true

services:
  portainer:
    image: portainer/portainer-ce:latest
    container_name: portainer
    restart: unless-stopped
    ports:
      - "9443:9443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer-data:/data
    networks:
      - proxy

volumes:
  portainer-data:
EOF

cd /opt/docker/portainer && docker compose up -d
```

Now open in your browser:
```
https://YOUR_SERVER_IP:9443
```

Or do it this way
## docker-compose.yml

**File:** `/opt/docker/portainer/docker-compose.yml`

  

```yaml

services:

  portainer:

    image: portainer/portainer-ce:latest

    container_name: portainer

    restart: unless-stopped

    volumes:

      - /var/run/docker.sock:/var/run/docker.sock

      - portainer_data:/data

    networks:

      - proxy

  

volumes:

  portainer_data:

  

networks:

  proxy:

    external: true

```

  

## Deploy

```bash

cd /opt/docker/portainer && docker compose up -d

```

  

## First Access

1. Go to `https://portainer.YOUR_DOMAIN`

2. Create admin account (must do within 5 minutes of first start)

3. Select **Local** environment
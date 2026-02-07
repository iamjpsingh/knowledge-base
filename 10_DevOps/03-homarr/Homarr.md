


```bash
cat > /opt/docker/homarr/docker-compose.yml << 'EOF'
services:
  homarr:
    container_name: homarr
    image: ghcr.io/homarr-labs/homarr:latest
    volumes:
      - homarr_data:/appdata
    environment:
      - SECRET_ENCRYPTION_KEY=2cf838cf96457369d6714f7a67e86c5fb0911f7d3d9e63f6d94a4b1410f00566
    networks:
      - proxy
    restart: unless-stopped

volumes:
  homarr_data:

networks:
  proxy:
    external: true
EOF

cd /opt/docker/homarr && docker compose up -d
```


Homarr needs a `SECRET_ENCRYPTION_KEY`.  So Generate Then add it here

# Homarr (Dashboard)
  
Customizable dashboard to organize all your services in one place.
  
## Generate Encryption Key

```bash

openssl rand -hex 32

```

## docker-compose.yml

**File:** `/opt/docker/homarr/docker-compose.yml`

```yaml

services:

  homarr:

    image: ghcr.io/homarr-labs/homarr:latest

    container_name: homarr

    restart: unless-stopped

    volumes:

      - homarr_data:/appdata

    environment:

      - SECRET_ENCRYPTION_KEY=YOUR_64_CHAR_HEX_KEY

    networks:

      - proxy

  

volumes:

  homarr_data:

  

networks:

  proxy:

    external: true

```

## Deploy

```bash

cd /opt/docker/homarr && docker compose up -d

```

## Access

Go to `https://dash.YOUR_DOMAIN` and create admin account.
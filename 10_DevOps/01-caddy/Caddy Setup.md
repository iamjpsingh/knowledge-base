# Caddy (Reverse Proxy + Auto SSL)

  

Handles all external traffic, SSL certificates, and routes requests to containers.

Bash Set Up

```bash
cat > /opt/docker/caddy/docker-compose.yml << 'EOF'
networks:
  proxy:
    external: true

services:
  caddy:
    image: caddy:latest
    container_name: caddy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - ./data:/data
      - ./config:/config
    networks:
      - proxy
EOF

cat > /opt/docker/caddy/Caddyfile << 'EOF'
:80 {
    respond "Server is running"
}
EOF

cd /opt/docker/caddy && docker compose up -d
```

Then check in your browser:
```
http://164.68.106.160
```

## docker-compose.yml

**File:** `/opt/docker/caddy/docker-compose.yml`


```yaml

services:

  caddy:

    image: caddy:latest

    container_name: caddy

    restart: unless-stopped

    ports:

      - "80:80"

      - "443:443"

      - "443:443/udp"

    volumes:

      - ./Caddyfile:/etc/caddy/Caddyfile

      - caddy_data:/data

      - caddy_config:/config

    networks:

      - proxy

  

volumes:

  caddy_data:

  caddy_config:

  

networks:

  proxy:

    external: true

```


## Caddyfile

**File:** `/opt/docker/caddy/Caddyfile`

  

```

portainer.YOUR_DOMAIN {

    reverse_proxy portainer:9443 {

        transport http {

            tls_insecure_skip_verify

        }

    }

}

  

dash.YOUR_DOMAIN {

    reverse_proxy homarr:7575

}

  

monitor.YOUR_DOMAIN {

    reverse_proxy beszel:8090

}

  

logs.YOUR_DOMAIN {

    reverse_proxy dozzle:8080

}

  

sub.YOUR_DOMAIN {

    reverse_proxy custom:80

}

  

analytics.YOUR_DOMAIN {

    reverse_proxy matomo:80

}

```

## Deploy

```bash

cd /opt/docker/caddy && docker compose up -d

```

## Adding New Subdomains

1. Add A record in Cloudflare

2. Add block in Caddyfile

3. Restart: `cd /opt/docker/caddy && docker compose restart`
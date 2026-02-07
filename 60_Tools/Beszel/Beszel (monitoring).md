```bash
cat > /opt/docker/beszel/docker-compose.yml << 'EOF'
networks:
  proxy:
    external: true

services:
  beszel:
    image: henrygd/beszel:latest
    container_name: beszel
    restart: unless-stopped
    ports:
      - "8090:8090"
    volumes:
      - ./beszel_data:/beszel_data
    networks:
      - proxy
EOF

cd /opt/docker/beszel && docker compose up -d
```

After that 
go to your ip:8090

and then 

Open the Ui and Create a account and click on the add sever

![[Pasted image 20260207165255.png]]
Fill in:

- **Name:** `vps-main`
- **Host / IP:** `beszel-agent`
- **Port:** `45876` (already set)

It Provide you a docker compose file like this 

```bash
services:
  beszel-agent:
    image: henrygd/beszel-agent
    container_name: beszel-agent
    restart: unless-stopped
    network_mode: host
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./beszel_agent_data:/var/lib/beszel-agent
      # monitor other disks / partitions by mounting a folder in /extra-filesystems
      # - /mnt/disk/.beszel:/extra-filesystems/sda1:ro
    environment:
      LISTEN: 45876
      KEY: 'ssh-ed25519 YOURKEY'
      TOKEN: YOUR TOKEN
      HUB_URL: https://sub.yourdomain.com
```

We need to tweak this slightly — instead of `network_mode: host`, we'll put it on the `proxy` network so the hub can reach it. Run:

```ssh
cat > /opt/docker/beszel/docker-compose-agent.yml << 'EOF'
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
      KEY: "ssh-ed25519 YOUR KEY"
      TOKEN: "YOUR_TOKEN"
      HUB_URL: "https://sub.yourdomain.com"
    networks:
      - proxy

volumes:
  beszel_agent_data:

networks:
  proxy:
    external: true
EOF

cd /opt/docker/beszel && docker compose -f docker-compose-agent.yml up -d
```
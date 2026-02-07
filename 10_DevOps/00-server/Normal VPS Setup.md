# Server Setup

## Update System

```bash

apt update && apt upgrade -y

reboot

```


## Firewall

```bash

ufw allow 22/tcp

ufw allow 80/tcp

ufw allow 443/tcp

ufw --force enable

```

# Create user

```bash
adduser devops
usermod -aG sudo devops
```

## Fail2ban 

```bash

apt install -y fail2ban

systemctl enable fail2ban

systemctl start fail2ban

```


## Install Docker

```bash

curl -fsSL https://get.docker.com | sh

docker --version

docker compose version

usermod -aG docker root 

usermod -aG docker devops

```

## Directory Structure

```bash

mkdir -p /opt/docker/{caddy,portainer,beszel,dozzle,homarr,custom}

mkdir -p /opt/docker/caddy/{data,config}

docker network create proxy

```

# Verify
```bash
echo "=== DOCKER ==="
docker --version
docker compose version 
echo "=== FIREWALL ===" 
ufw status 
echo "=== DONE ==="
```


# System Tuning if want limit (Optional)

```bash

cat >> /etc/sysctl.conf << 'EOF'

net.core.somaxconn = 65535

net.ipv4.tcp_max_syn_backlog = 65535

net.ipv4.ip_local_port_range = 1024 65535

net.ipv4.tcp_tw_reuse = 1

vm.overcommit_memory = 1

fs.file-max = 65535

EOF

  

sysctl -p

  

cat >> /etc/security/limits.conf << 'EOF'

* soft nofile 65535

* hard nofile 65535

EOF

```
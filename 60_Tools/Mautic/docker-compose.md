# Mautic Docker Compose

## File: `/opt/docker/mautic/docker-compose.yml`

```yaml
networks:
  proxy:
    external: true
  mautic-internal:
    driver: bridge

volumes:
  mysql-data:
  rabbitmq-data:
  mautic-config:
  mautic-logs:
  mautic-media-files:
  mautic-media-images:

services:
  mysql:
    image: mysql:8.0
    container_name: mautic-mysql
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - mysql-data:/var/lib/mysql
    networks:
      - mautic-internal
    command: >
      --character-set-server=utf8mb4
      --collation-server=utf8mb4_unicode_ci
      --innodb-buffer-pool-size=1G
      --innodb-log-file-size=256M
      --innodb-flush-log-at-trx-commit=2
      --innodb-flush-method=O_DIRECT
      --max-connections=200
      --tmp-table-size=64M
      --max-heap-table-size=64M
    healthcheck:
      test: mysqladmin ping --silent
      start_period: 30s
      interval: 10s
      timeout: 5s
      retries: 5

  rabbitmq:
    image: rabbitmq:3-management
    container_name: mautic-rabbitmq
    restart: unless-stopped
    environment:
      RABBITMQ_DEFAULT_VHOST: ${RABBITMQ_DEFAULT_VHOST}
      RABBITMQ_DEFAULT_USER: ${RABBITMQ_DEFAULT_USER}
      RABBITMQ_DEFAULT_PASS: ${RABBITMQ_DEFAULT_PASS}
    volumes:
      - rabbitmq-data:/var/lib/rabbitmq
    networks:
      - mautic-internal
    healthcheck:
      test: rabbitmq-diagnostics -q ping
      interval: 10s
      timeout: 30s
      retries: 10

  mautic_web:
    build:
      context: ./build
      dockerfile: Dockerfile
    image: mautic-custom:6-ses
    container_name: mautic-web
    restart: unless-stopped
    depends_on:
      mysql:
        condition: service_healthy
      rabbitmq:
        condition: service_healthy
    volumes:
      - mautic-config:/var/www/html/config:z
      - mautic-logs:/var/www/html/var/logs:z
      - mautic-media-files:/var/www/html/docroot/media/files:z
      - mautic-media-images:/var/www/html/docroot/media/images:z
    environment:
      MAUTIC_DB_HOST: mysql
      MAUTIC_DB_PORT: "3306"
      MAUTIC_DB_DATABASE: ${MYSQL_DATABASE}
      MAUTIC_DB_USER: ${MYSQL_USER}
      MAUTIC_DB_PASSWORD: ${MYSQL_PASSWORD}
      DOCKER_MAUTIC_RUN_MIGRATIONS: "true"
      MAUTIC_MESSENGER_DSN_EMAIL: "amqp://${RABBITMQ_DEFAULT_USER}:${RABBITMQ_DEFAULT_PASS}@rabbitmq:5672/${RABBITMQ_DEFAULT_VHOST}/messages"
      MAUTIC_MESSENGER_DSN_HIT: "amqp://${RABBITMQ_DEFAULT_USER}:${RABBITMQ_DEFAULT_PASS}@rabbitmq:5672/${RABBITMQ_DEFAULT_VHOST}/messages"
      MAUTIC_TRUSTED_PROXIES: '["0.0.0.0/0"]'
    networks:
      - mautic-internal
      - proxy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost"]
      interval: 15s
      timeout: 10s
      retries: 15
      start_period: 90s

  mautic_cron:
    image: mautic-custom:6-ses
    container_name: mautic-cron
    user: root
    restart: unless-stopped
    depends_on:
      mautic_web:
        condition: service_healthy
    volumes:
      - mautic-config:/var/www/html/config:z
      - mautic-logs:/var/www/html/var/logs:z
      - mautic-media-files:/var/www/html/docroot/media/files:z
      - mautic-media-images:/var/www/html/docroot/media/images:z
    environment:
      DOCKER_MAUTIC_ROLE: mautic_cron
      MAUTIC_DB_HOST: mysql
      MAUTIC_DB_PORT: "3306"
      MAUTIC_DB_DATABASE: ${MYSQL_DATABASE}
      MAUTIC_DB_USER: ${MYSQL_USER}
      MAUTIC_DB_PASSWORD: ${MYSQL_PASSWORD}
      MAUTIC_MESSENGER_DSN_EMAIL: "amqp://${RABBITMQ_DEFAULT_USER}:${RABBITMQ_DEFAULT_PASS}@rabbitmq:5672/${RABBITMQ_DEFAULT_VHOST}/messages"
      MAUTIC_MESSENGER_DSN_HIT: "amqp://${RABBITMQ_DEFAULT_USER}:${RABBITMQ_DEFAULT_PASS}@rabbitmq:5672/${RABBITMQ_DEFAULT_VHOST}/messages"
    networks:
      - mautic-internal

  mautic_worker:
    image: mautic-custom:6-ses
    container_name: mautic-worker
    user: root
    restart: unless-stopped
    depends_on:
      mautic_web:
        condition: service_healthy
    volumes:
      - mautic-config:/var/www/html/config:z
      - mautic-logs:/var/www/html/var/logs:z
      - mautic-media-files:/var/www/html/docroot/media/files:z
      - mautic-media-images:/var/www/html/docroot/media/images:z
    environment:
      DOCKER_MAUTIC_ROLE: mautic_worker
      MAUTIC_DB_HOST: mysql
      MAUTIC_DB_PORT: "3306"
      MAUTIC_DB_DATABASE: ${MYSQL_DATABASE}
      MAUTIC_DB_USER: ${MYSQL_USER}
      MAUTIC_DB_PASSWORD: ${MYSQL_PASSWORD}
      MAUTIC_MESSENGER_DSN_EMAIL: "amqp://${RABBITMQ_DEFAULT_USER}:${RABBITMQ_DEFAULT_PASS}@rabbitmq:5672/${RABBITMQ_DEFAULT_VHOST}/messages"
      MAUTIC_MESSENGER_DSN_HIT: "amqp://${RABBITMQ_DEFAULT_USER}:${RABBITMQ_DEFAULT_PASS}@rabbitmq:5672/${RABBITMQ_DEFAULT_VHOST}/messages"
    networks:
      - mautic-internal
```

## Key Notes
- **mautic_web** is on both `proxy` and `mautic-internal` networks (Caddy needs to reach it)
- **cron and worker** use `user: root` (supervisord requires it)
- **MAUTIC_TRUSTED_PROXIES** must be JSON array format: `'["0.0.0.0/0"]'`
- All 3 Mautic containers share the same volumes for config, logs, and media

If Getting the proxies Issues then use this

```bash
# Fix trusted proxies - needs JSON array format
cd /opt/docker/mautic
sed -i 's|MAUTIC_TRUSTED_PROXIES: "0.0.0.0/0"|MAUTIC_TRUSTED_PROXIES: '\''["0.0.0.0/0"]'\''|' docker-compose.yml

# Restart with fix
docker compose up -d

# Wait for healthy
sleep 30

```


Quick Way 

```bash
cat > /opt/docker/mautic/docker-compose.yml << 'COMPOSE'
networks:
  proxy:
    external: true
  mautic-internal:
    driver: bridge

volumes:
  mysql-data:
  rabbitmq-data:
  mautic-config:
  mautic-logs:
  mautic-media-files:
  mautic-media-images:

services:
  mysql:
    image: mysql:8.0
    container_name: mautic-mysql
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - mysql-data:/var/lib/mysql
    networks:
      - mautic-internal
    command: >
      --character-set-server=utf8mb4
      --collation-server=utf8mb4_unicode_ci
      --innodb-buffer-pool-size=1G
      --innodb-log-file-size=256M
      --innodb-flush-log-at-trx-commit=2
      --innodb-flush-method=O_DIRECT
      --max-connections=200
      --tmp-table-size=64M
      --max-heap-table-size=64M
    healthcheck:
      test: mysqladmin ping --silent
      start_period: 30s
      interval: 10s
      timeout: 5s
      retries: 5

  rabbitmq:
    image: rabbitmq:3-management
    container_name: mautic-rabbitmq
    restart: unless-stopped
    environment:
      RABBITMQ_DEFAULT_VHOST: ${RABBITMQ_DEFAULT_VHOST}
      RABBITMQ_DEFAULT_USER: ${RABBITMQ_DEFAULT_USER}
      RABBITMQ_DEFAULT_PASS: ${RABBITMQ_DEFAULT_PASS}
    volumes:
      - rabbitmq-data:/var/lib/rabbitmq
    networks:
      - mautic-internal
    healthcheck:
      test: rabbitmq-diagnostics -q ping
      interval: 10s
      timeout: 30s
      retries: 10

  mautic_web:
    build:
      context: ./build
      dockerfile: Dockerfile
    image: mautic-custom:6-ses
    container_name: mautic-web
    restart: unless-stopped
    depends_on:
      mysql:
        condition: service_healthy
      rabbitmq:
        condition: service_healthy
    volumes:
      - mautic-config:/var/www/html/config:z
      - mautic-logs:/var/www/html/var/logs:z
      - mautic-media-files:/var/www/html/docroot/media/files:z
      - mautic-media-images:/var/www/html/docroot/media/images:z
    environment:
      MAUTIC_DB_HOST: mysql
      MAUTIC_DB_PORT: "3306"
      MAUTIC_DB_DATABASE: ${MYSQL_DATABASE}
      MAUTIC_DB_USER: ${MYSQL_USER}
      MAUTIC_DB_PASSWORD: ${MYSQL_PASSWORD}
      DOCKER_MAUTIC_RUN_MIGRATIONS: "true"
      MAUTIC_MESSENGER_DSN_EMAIL: "amqp://${RABBITMQ_DEFAULT_USER}:${RABBITMQ_DEFAULT_PASS}@rabbitmq:5672/${RABBITMQ_DEFAULT_VHOST}/messages"
      MAUTIC_MESSENGER_DSN_HIT: "amqp://${RABBITMQ_DEFAULT_USER}:${RABBITMQ_DEFAULT_PASS}@rabbitmq:5672/${RABBITMQ_DEFAULT_VHOST}/messages"
      MAUTIC_TRUSTED_PROXIES: '["0.0.0.0/0"]'
    networks:
      - mautic-internal
      - proxy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost"]
      interval: 15s
      timeout: 10s
      retries: 15
      start_period: 90s

  mautic_cron:
    image: mautic-custom:6-ses
    container_name: mautic-cron
    user: root
    restart: unless-stopped
    depends_on:
      mautic_web:
        condition: service_healthy
    volumes:
      - mautic-config:/var/www/html/config:z
      - mautic-logs:/var/www/html/var/logs:z
      - mautic-media-files:/var/www/html/docroot/media/files:z
      - mautic-media-images:/var/www/html/docroot/media/images:z
    environment:
      DOCKER_MAUTIC_ROLE: mautic_cron
      MAUTIC_DB_HOST: mysql
      MAUTIC_DB_PORT: "3306"
      MAUTIC_DB_DATABASE: ${MYSQL_DATABASE}
      MAUTIC_DB_USER: ${MYSQL_USER}
      MAUTIC_DB_PASSWORD: ${MYSQL_PASSWORD}
      MAUTIC_MESSENGER_DSN_EMAIL: "amqp://${RABBITMQ_DEFAULT_USER}:${RABBITMQ_DEFAULT_PASS}@rabbitmq:5672/${RABBITMQ_DEFAULT_VHOST}/messages"
      MAUTIC_MESSENGER_DSN_HIT: "amqp://${RABBITMQ_DEFAULT_USER}:${RABBITMQ_DEFAULT_PASS}@rabbitmq:5672/${RABBITMQ_DEFAULT_VHOST}/messages"
    networks:
      - mautic-internal

  mautic_worker:
    image: mautic-custom:6-ses
    container_name: mautic-worker
    user: root
    restart: unless-stopped
    depends_on:
      mautic_web:
        condition: service_healthy
    volumes:
      - mautic-config:/var/www/html/config:z
      - mautic-logs:/var/www/html/var/logs:z
      - mautic-media-files:/var/www/html/docroot/media/files:z
      - mautic-media-images:/var/www/html/docroot/media/images:z
    environment:
      DOCKER_MAUTIC_ROLE: mautic_worker
      MAUTIC_DB_HOST: mysql
      MAUTIC_DB_PORT: "3306"
      MAUTIC_DB_DATABASE: ${MYSQL_DATABASE}
      MAUTIC_DB_USER: ${MYSQL_USER}
      MAUTIC_DB_PASSWORD: ${MYSQL_PASSWORD}
      MAUTIC_MESSENGER_DSN_EMAIL: "amqp://${RABBITMQ_DEFAULT_USER}:${RABBITMQ_DEFAULT_PASS}@rabbitmq:5672/${RABBITMQ_DEFAULT_VHOST}/messages"
      MAUTIC_MESSENGER_DSN_HIT: "amqp://${RABBITMQ_DEFAULT_USER}:${RABBITMQ_DEFAULT_PASS}@rabbitmq:5672/${RABBITMQ_DEFAULT_VHOST}/messages"
    networks:
      - mautic-internal
COMPOSE

cd /opt/docker/mautic && docker compose up -d && sleep 20 && docker compose ps -a
```


```bash
# Confirm worker isn't restarting anymore 
docker logs mautic-worker --tail 10 
# Reload plugins 
docker compose exec --user www-data mautic_web php /var/www/html/bin/console mautic:plugins:reload
```
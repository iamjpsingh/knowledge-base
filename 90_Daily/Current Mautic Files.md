
mkdir `/opt/docker/mautic/`

.env file

```
# Database
MYSQL_ROOT_PASSWORD=STRONGPASSWORD
MYSQL_DATABASE=mautic
MYSQL_USER=mautic_user
MYSQL_PASSWORD=STRONGPASSWORD

# RabbitMQ
RABBITMQ_DEFAULT_VHOST=mautic
RABBITMQ_DEFAULT_USER=mautic
RABBITMQ_DEFAULT_PASS=STRONGPASSWORD

# Mautic
MAUTIC_URL=https://sub.yourdomain.com
```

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

build file with Custom Docker

```
FROM mautic/mautic:6-apache

USER root

# Install gd extension (required by aws-sdk-php)
RUN apt-get update && apt-get install -y --no-install-recommends \
    libpng-dev libjpeg-dev libwebp-dev libfreetype6-dev \
    && docker-php-ext-configure gd --with-freetype --with-jpeg --with-webp \
    && docker-php-ext-install gd \
    && rm -rf /var/lib/apt/lists/*

# Install the SES plugin via composer
RUN cd /var/www/html && \
    composer require etailors/mautic-amazon-ses:^1.0 -W --no-interaction && \
    chown -R www-data:www-data /var/www/html/vendor && \
    rm -rf /var/www/html/var/cache/*

# PHP production tuning
RUN { \
    echo "memory_limit=512M"; \
    echo "max_execution_time=300"; \
    echo "upload_max_filesize=64M"; \
    echo "post_max_size=64M"; \
    echo "date.timezone=UTC"; \
    echo "opcache.memory_consumption=256"; \
    echo "opcache.max_accelerated_files=20000"; \
    echo "opcache.validate_timestamps=0"; \
    echo "realpath_cache_size=4096K"; \
    echo "realpath_cache_ttl=600"; \
    } > /usr/local/etc/php/conf.d/zz-mautic-production.ini

USER www-data
```



Need the File in this for mat

```bash
/opt/docker/mautic/

/opt/docker/mautic/build/Dockerfile

/opt/docker/mautic/docker-compose.yml



docker-compose.yml
build/dockerfile
```
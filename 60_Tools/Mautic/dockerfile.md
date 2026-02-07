# Mautic Dockerfile

Custom image based on `mautic/mautic:6-apache` with SES plugin and PHP tuning.

## File: `/opt/docker/mautic/build/Dockerfile`

```dockerfile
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

## Why Apache Inside the Container?
The `6-apache` tag means Apache runs **inside** the container to serve PHP. It's not exposed to the internet — Caddy handles external traffic and SSL. The Mautic team recommends Apache over FPM due to bugs in their FPM images.

```
Internet → Caddy (SSL + routing) → Container (Apache serves PHP)
```

## Rebuild After Changes
```bash
cd /opt/docker/mautic
docker compose build --no-cache mautic_web
docker compose up -d
```



or Use this for first time


```bash
cat > /opt/docker/mautic/build/Dockerfile << 'DOCKERFILE'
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
DOCKERFILE

if Your running the dockercompose Alredy


cd /opt/docker/mautic && docker compose down && docker compose build --no-cache mautic_web
```
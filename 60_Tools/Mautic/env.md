# Mautic Environment Variables

## File: `/opt/docker/mautic/.env`

```bash
# Database
MYSQL_ROOT_PASSWORD=CHANGE_ME_ROOT_PASSWORD
MYSQL_DATABASE=mautic
MYSQL_USER=mautic_user
MYSQL_PASSWORD=CHANGE_ME_USER_PASSWORD

# RabbitMQ
RABBITMQ_DEFAULT_VHOST=mautic
RABBITMQ_DEFAULT_USER=mautic
RABBITMQ_DEFAULT_PASS=CHANGE_ME_RABBITMQ_PASSWORD

# Mautic
MAUTIC_URL=https://hub.YOUR_DOMAIN
```

## Security
```bash
chmod 600 /opt/docker/mautic/.env
```

> [!warning]
> Use strong passwords. Never commit this file to git.

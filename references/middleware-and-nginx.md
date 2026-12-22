# Middleware Flags, Data-plane CLIs & Nginx

## Service-specific flags & interactive shells

```bash
opsvault mysql install [--root-pwd xxx]
opsvault redis install [--pwd xxx]
opsvault rabbitmq install [--admin-user admin --admin-pwd xxx]
opsvault minio install [--pwd xxx] [--random-pwd]   # --random-pwd generates + persists a strong password
```

When credential flags are omitted and a password is required, OpsVault auto-generates a strong password, persists it to config, and prints it once — tell the user it was generated and where it is stored; do not repeat it into notes, files, or later messages. Prefer this over passing `--*-pwd` on the command line.

Interactive shells / data-plane CLIs:

```bash
opsvault mysql cli        # mysql client inside the container
opsvault mysql exec ...   # run a one-off mysql command
opsvault redis cli        # redis-cli inside the container
opsvault rocketmq sh      # mqadmin shell
opsvault rocketmq version
opsvault rocketmq dlq stat
```

> These bypass the shell safety gate and hit live data directly. Read queries (`SELECT`, `SHOW`, `INFO`, `GET`, `SCAN`) are **L0**. Writes (`INSERT/UPDATE/ALTER/GRANT`, `SET/DEL/EXPIRE`, `CONFIG SET`) are **L2**. `DROP`, `TRUNCATE`, `DELETE`/`UPDATE` without `WHERE`, `FLUSHALL`, `FLUSHDB`, `mqadmin deleteTopic` are **L3** — take `opsvault bak create <svc>` (or a logical dump) first.

## Nginx (binary only)

Fixed paths (from config): program `/usr/local/nginx`, webroot `/data/wwwroot`, SSL `/data/ssl`, logs `/data/wwwlogs`.

```bash
opsvault nginx install            # source-compile nginx+pcre+openssl, register systemd
opsvault nginx start|stop|restart|reload|status|log
opsvault nginx log rotate         # force logrotate run
opsvault nginx module             # manage compiled-in modules
opsvault nginx upgrade
opsvault nginx uninstall [--purge]

opsvault nginx vhost add --domain example.com --root /data/wwwroot/example
opsvault nginx vhost add --domain api.example.com --proxy 8080
opsvault nginx vhost del --domain example.com [--delete-root]
opsvault nginx vhost list

opsvault nginx ssl apply  --domain example.com
opsvault nginx ssl renew  --domain example.com     # or renew all
opsvault nginx ssl delete --domain example.com
opsvault nginx ssl cron enable|disable|status      # auto-renew cron
```

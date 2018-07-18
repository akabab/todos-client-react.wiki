install node git mariadb (mysql)


# install caddy (https://getcaddy.com/)

```bash
curl https://getcaddy.com | bash -s personal
```

with git plugin (https://caddyserver.com/docs/http.git)

```bash
curl https://getcaddy.com | bash -s personal http.git
```

# mysql

add password to root user with `mysql_secure_installation`

create user

```sql
-- DROP USER <USER>@localhost;
CREATE USER <USER> IDENTIFIED BY <PASSWORD>;
GRANT USAGE ON *.* TO <USER>@localhost IDENTIFIED BY <PASSWORD>;
GRANT ALL privileges ON <DATABASE>.* TO <USER>@localhost;
FLUSH PRIVILEGES;
```

# tmux
`tmux a`

# Caddyfile

#Github webhooks
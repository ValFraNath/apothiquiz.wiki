## Requirements

- nodeJS v14
- mysql or mariadb
- `pm2`

## Create the database

On the VPS, create the database with:

```
[mysql]: CREATE USER 'glowing-octo-guacamole'@'localhost' IDENTIFIED BY '__YOUR_PASSWORD_HERE__';
[mysql]: CREATE DATABASE glowingOctoGuacamole;
[mysql]: GRANT ALL PRIVILEGES ON glowingOctoGuacamole.* TO 'glowing-octo-guacamole'@'localhost';
```

## Configure the server

After pulling the repository, create the `/server/.env` configuration file, and put these informations:

```env
PORT=5035

DB_HOST=localhost
DB_USER=glowing-octo-guacamole
DB_PASSWORD=__YOUR_PASSWORD_HERE__
DB_DATABASE=glowingOctoGuacamole
```

## Launch the app for the first time

In `/server/`, launch the app for the first time using `pm2`
```bash
$ pm2 start index.js --name glowing-octo-guacamole-prod
```

## Serve the app

You can access to the app with `VPS_IP:$POST`, or by setting up a proxy as [nginx](https://www.nginx.com/) in front of the app. This is our nginx configuration.

```conf
server {
    listen [::]:80;
    listen 80;

    server_name __YOUR_URL__

    charset utf-8;
    client_max_body_size 50M;

    location / {
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_pass http://127.0.0.1:__YOUR_PORT__
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_next_upstream error timeout http_502 http_503 http_504;
    }
}
```

## Script to update and restart

This script should be called each time code is pushed to the `main` or `production` branches.
```bash
#!/bin/sh

echo "Pulling code"
git reset --hard
git pull origin production
echo "Building client"
cd client
npm install --production
npm run build
cd ..
echo "Updating server"
cd server
npm install --production
echo "Restart server"
pm2 restart glowing-octo-guacamole-prod
```


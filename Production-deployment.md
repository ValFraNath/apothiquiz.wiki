# Requirements

- nodeJS > v14
- mariadb > v10.4
- `pm2`

# Create the database

On the VPS, create the database with:

```
[mariadb]: CREATE USER 'glowing-octo-guacamole'@'localhost' IDENTIFIED BY '__YOUR_PASSWORD_HERE__';
[mariadb]: CREATE DATABASE glowingOctoGuacamole;
[mariadb]: GRANT ALL PRIVILEGES ON glowingOctoGuacamole.* TO 'glowing-octo-guacamole'@'localhost';
```

# Configure the server

After cloning the repository into something like `/var/www/`, create the `/server/.env` configuration file, and put these informations:

```env
PORT=5035

TOKEN_PRIVATE_KEY=__RANDOM_KEY_HERE__

DB_HOST=localhost
DB_USER=glowing-octo-guacamole
DB_PASSWORD=__YOUR_PASSWORD_HERE__
DB_DATABASE=glowingOctoGuacamole
```

# Launch the app for the first time

In `/server/`, launch the app for the first time using `pm2`

```bash
$ pm2 start index.js --name glowing-octo-guacamole-prod
```

# Serve the app

You can access to the app with `VPS_IP:$POST`, or by setting up a proxy as [nginx](https://www.nginx.com/) in front of the app. This is our nginx configuration.

```conf
server {
    server_name beta.glowing-octo-guacamole.nathanaelhoun.fr;

    charset utf-8;
    client_max_body_size 50M;

    root /home/glowing-octo-guacamole/glowing-octo-guacamole-beta/client/build;

    location / {
        index index.html;
        try_files $uri /index.html =404;
        add_header Cache-Control "no-store, no-cache, must-revalidate";
    }

    location /static {
        expires 1y;
        add_header Cache-Control "public";
    }

    location /api {
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_pass http://127.0.0.1:5035;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_next_upstream error timeout http_502 http_503 http_504;
    }
}
```

You'll have to setup HTTPS/SSL to allow the PWA functionality, and to secure the credential exchanges and [increase the app speed](https://www.httpvshttps.com/).
You can do it with [Cerbot](https://certbot.eff.org/). After installing it, you can just run:

```
# certbot --nginx
# systemctl reload nginx
```

It will update the nginx config and automatically redirect http to https!

# Script to update and restart

This script should be called each time a new Github release is published.

```bash
#!/bin/bash

if [ "$#" -ne 1 ]; then
  echo "Tag not precised"
  exit 1
fi

# This is a version tag
if ! [ "${1:0:1}" = 'v' ]; then
  exit 0
fi

# Assuming tag is newer than current tag

echo "Beginning deployment for release \`$1\`"
cd /home/glowing-octo-guacamole/glowing-octo-guacamole-prod/ || exit 1

echo "Using Node v14"
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm
nvm use default || exit 1

echo "Fetching code from Github"
git fetch origin main || exit 1
git reset --hard origin/main || exit 1
git checkout main || exit 1

echo "Checkout to $1"
git checkout "$1"

echo "Building client"
cd client || exit 1
npm install --production || exit 1
npm run build || exit 1
cd .. || exit 1

echo "Updating server"
cd server || exit 1
npm install --production || exit 1

echo "Restarting production server"
pm2 restart glowing-octo-guacamole-prod || exit 1

exit 0
```

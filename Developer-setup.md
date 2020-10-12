## Requirements
- [NodeJS](https://nodejs.org/en/) (at least v14)
- MySQL or MariaDB

## Scripts needed
- `.git/hooks/pre-commit`
```BASH
#!/bin/sh

cd "$(git rev-parse --show-toplevel)" || exit 1

cd server || exit 1
npm run format
npm run lint
if [ "$?" -neq 0 ]; then
  echo "Error in linting: run 'npm run lint' in server directory to know more"
  exit 1
fi

cd ../client || exit 1
npm run format
npm run lint
if [ "$?" -neq 0 ]; then
  echo "Error in linting: run 'npm run lint' in client directory to know more"
  exit 1
fi

git add "./*glob*"

exit 0
```

## Create the database
```mysql
[mysql]: CREATE USER 'glowing-octo-guacamole'@'localhost' IDENTIFIED BY 'p@ssword';
[mysql]: CREATE DATABASE glowingOctoGuacamoleDev;
[mysql]: GRANT ALL PRIVILEGES ON glowingOctoGuacamoleDev.* TO 'glowing-octo-guacamole'@'localhost';
```

## Run development server

You can use `nodemon` to auto-reload the servers on changes. You can launch two instances, one for `client/` and the other for `server/`
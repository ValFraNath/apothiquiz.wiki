# Requirements

- [NodeJS](https://nodejs.org/en/) (at least v14)
- MySQL or MariaDB

# Create the database

```mysql
[mysql]: CREATE USER 'glowing-octo-guacamole'@'localhost' IDENTIFIED BY 'p@ssword';
[mysql]: CREATE DATABASE glowingOctoGuacamoleDev;
[mysql]: GRANT ALL PRIVILEGES ON glowingOctoGuacamoleDev.* TO 'glowing-octo-guacamole'@'localhost';
```

# Scripts needed

- Install the githook with `./githooks/setup-hooks.sh`
- Insert test data in the database with the scripts in `./server/test/required_data/*.sql`. Note that the database is emptyied after each test.

# Run development server

You can use `nodemon` to auto-reload the servers on changes. You can launch two instances, one for `client/` and the other for `server/`

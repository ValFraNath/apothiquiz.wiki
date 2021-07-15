## Requirements

- [NodeJS](https://nodejs.org/en/) (at least > v14)
- [MariaDB](https://mariadb.org/) > v10.4
- Git
- Bash (or equivalent) to run the git hooks
- A [`.env` file](#set-the-env) with all the mandatory variables

## Git hooks

We use some githooks to automate some tasks: format & lint code, update API documentation.
Install them in your local repository with `./githooks/setup-hooks.sh` (you can  remove the created simlinks in your local repository if they annoy you).
This requires to have the [API docs repository](https://github.com/ValFraNath/apothiquiz-api-docs) cloned next to the main repository

```bash
$ ls -l MAIN_FOLDER
apothiquiz/
apothiquiz-api-docs/
wiki/
[... other files]
```

## Set the `.env`
The `.env` is a file containing all the environment variables required to run the server, [specific to your environment](https://12factor.net/config).
It must be in the `server/` directory.

<details>
<summary><code>.env</code> example content</summary>

```.env
# Database
DB_HOST=localhost
DB_USER=apothiquizUser
DB_PASSWORD=p@ssword
DB_DATABASE=apothiquizDb
DB_DATABASE_TEST=apothiquizTestDb

# Token private keys : for production, these keys must be a random hash !
# https://www.random.org/passwords/?num=5&len=24&format=html&rnd=new or `openssl rand -base64 32`
ACCESS_TOKEN_KEY=ACCESS_TMP 
REFRESH_TOKEN_KEY=REFRESH_TMP

#LDAP AUTH
LDAP_URL='ldap://ldap.univ-fcomte.fr'
LDAP_DOMAIN='ou=people,dc=univ-fcomte,dc=fr'
```
</details>

## Dev environment using Docker (recommended)

Docker allows to keep the same NodeJS and MariaDB easily, without interfering with the rest of your machine.

1. Install [`docker`](https://docs.docker.com/get-docker/) and [`docker-compose`](https://docs.docker.com/compose/install/) on your computer
2. Launch all the services with `docker-compose up` within the cloned repository
3. Access the dev version at `http://localhost:3000`
4. (optional) Seed some molecules in the database by running in another terminal `docker-compose exec -T mariadb_db mariadb -proot apothiquizDb < ./server/test/required-data/molecules.sql`
5. Shutdown the services with ctrl+c and then `docker-compose down`

## Dev environment using plain MariaDB, NodeJS and npm

<details>
<summary>Click to see instructions</summary>

### Create the database

```sql
# Create the apothiquiz user
CREATE USER 'apothiquizUser'@'localhost' IDENTIFIED BY 'p@ssword';

# Create the database
CREATE DATABASE apothiquizDb;
GRANT ALL PRIVILEGES ON apothiquizDb.* TO 'apothiquizUser'@'localhost';

-- Create the database for tests
CREATE DATABASE apothiquizTestDb;
GRANT ALL PRIVILEGES ON apothiquizTestDb.* TO 'apothiquizUser'@'localhost';
```

Insert test data in the database with the scripts in `./server/test/required_data/*.sql`. Note that the database is emptyied after each test (it's why we use a different database for them).

### Install Node.js dependencies

Run `npm install` (or `npm i`) in both `server/` and `client/` directories to install all dependencies with `npm`.

### Run development server

You can use [`nodemon`](https://nodemon.io/) to auto-reload the server on changes.
For the client, use `npm run start` to start the Create-React-App script, which is watching the changes by default

</details>

## Load testing

Use `npm run test:generate-data <number-of-users> <number-of-duels>` to generate fake data in your dev database.
It take approximately 10 minutes for 300 users and 3000 rounds (the default settings).

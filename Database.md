# How to update the database schema

1. Add the new version in the `versions` array in `/server/db/database.js`
2. Add the update SQL script in the `/server/db/updates/` directory, following the naming convention : `db_YYYYMMDD_to_YYYYMMDD.sql`
3. Complete the `structure` object in `server/test/database.test.js`

## Update script template

```sql

-- YOUR SCRIPT HERE

UPDATE `server_informations`
    SET `value` = "YYYY-MM-DD" WHERE `key` = "api_version";
```

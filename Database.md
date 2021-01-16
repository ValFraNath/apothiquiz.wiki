- [Update script template](#update-script-template)

# UML Diagram

_version 2021-01-16_

> This is not up to date !!



---

# Database changelog

| Version    | Changes                                             |
| ---------- | --------------------------------------------------- |
| 2021-01-08 | New schema for molecules & properties               |
| 2021-01-14 | Update the user table to store avatar               |
| 2021-01-16 | `category` and `property` become `property` and `property_value`|


---

# How to update the database

1. Add the new version in the `versions` array in `/server/db/database.js`
2. Add the update SQL script in the `/server/db/updates/` directory, following the naming convention : `db_AAAAMMJJ_to_AAAAMMJJ.sql`
3. Complete the `structure` object in `server/test/database.test.js`

## Update script template

```sql

-- YOUR SCRIPT HERE

UPDATE `server_informations`
    SET `value` = "AAAA-MM-DD" WHERE `key` = "api_version";
```

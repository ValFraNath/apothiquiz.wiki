## UML Diagram
TODO


***


## Versions history

|        Version        | Changes                    
|-----------------------|-
|       2020-10-18      | Tables `molecule`, `class` & `property` implemented

***


## How to update the database

- [ ] Add the new version in the `versions` array in `/server/db/database.js`
- [ ] Add the update SQL script in the `/server/db/updates/` directory, following the naming convention : `db_AAAAMMJJ_to_AAAAMMJJ.sql`

#### Update script template
```sql
START TRANSACTION;

-- YOUR SCRIPT HERE

UPDATE `system` SET `sy_version` = "AAAA-MM-JJ";
COMMIT;
```

              
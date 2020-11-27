- [UML Diagram](#uml-diagram)
- [Database changelog](#database-changelog)
- [How to update the database](#how-to-update-the-database)
  - [Update script template](#update-script-template)

# UML Diagram
*for versions 2020-11-04* 
![Database diagram](./ressources/DbDiagram.png)

---

# Database changelog

| Version    | Changes                                             |
| ---------- | --------------------------------------------------- |
| 2020-10-18 | Tables `molecule`, `class` & `property` implemented |
| 2020-10-21 | Remove the `mo_name` field in the `molecule` table  |
| 2020-10-27 | Rename `mo_ID` to `mo_id`                           |
| 2020-10-31 | Add the `user` table                                |
| 2020-11-04 | Restore foreign keys                                |
| 2020-11-27 | Update `user` and set `duel` & `results` tables     |


---

# How to update the database

1. Add the new version in the `versions` array in `/server/db/database.js`
2. Add the update SQL script in the `/server/db/updates/` directory, following the naming convention : `db_AAAAMMJJ_to_AAAAMMJJ.sql`
3. Complete the `structure` object in `server/test/database.test.js`

## Update script template

```sql

-- YOUR SCRIPT HERE

UPDATE `system` SET `sy_version` = "AAAA-MM-JJ"; -- Insert version
```

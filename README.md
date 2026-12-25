# prisma-db-cheatsheet
This repository will contain useful commands and code for Prisma and databases.

1. Back up DB
```bash
pg_dump -Fc <DB_URL> -f <Date>.dump
```

2. Convert the .dump -> .sql
```bash
pg_restore -f 23_12_2026.sql 23_12_2026.dump
```

## Migrations
When you change the schema.prisma then you have to apply a migration. Here is a safe step-by-step Prisma migration process.
1. Create the migration.sql file and apply to the currently pointing Database(Must be development DB).
```bash
npx prisma migrate dev --name "name"
```
2. Then you can migrate to the production DB.
```bash
npx prisma migrate deploy
```
3. If you encounter any error in the 1st or 2nd step, then just roll back the migration.
```bash
npx prisma migrate resolve --rolled-back "Copy_paste_the_migration_folder_name"
```

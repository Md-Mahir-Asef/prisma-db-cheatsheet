# prisma-db-cheatsheet
This repository will contain useful commands and codes for Prisma and Database.

1. Backup DB
```bash
pg_dump -Fc <DB_URL> -f <Date>.dump
```

2. Convert the .dump -> .sql
```bash
pg_restore -f 23_12_2026.sql 23_12_2026.dump
```

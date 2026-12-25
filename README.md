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

## Interview Questions
1. You have a `users` table and a `quiz_attempts` table. Write an SQL query to find the top 5 users by average score, counting only those with at least 3 attempts.<br>
==>
```sql
SELECT u.user_id, AVG(q.score) AS avg_score
FROM users u
JOIN quiz_attempts q ON q.user_id = u.user_id
GROUP BY u.user_id
HAVING COUNT(*) >= 3
ORDER BY avg_score DESC
LIMIT 5;
```

2. How would you rename a column that the live application is using?<br>
==>
I would use the following step-by-step process.
- Add the new column.
- Write to both columns, then copy the old data across.
- Switch reads to the new column.
- Stop using the old column (make it nullable first if it's required), then drop it.

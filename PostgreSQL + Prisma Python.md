#ACCESS

# PostgreSQL + Prisma Python

- [[#Resources|Resources]]


## Resources

https://www.postgresqltutorial.com/
https://blog.railway.app/p/postgre-backup


# PostgreSQL, Prisma, and Database Migrations Summary

Below is a summary of our discussion, formatted in Markdown for convenient reference.

## PostgreSQL vs. MySQL

- **PostgreSQL** is an object-relational database management system (ORDBMS) that supports advanced data types and performance optimization features.
- **MySQL** is a relational database management system (RDBMS) known for its ease of use and speed for read-heavy operations.
- Both use **SQL (Structured Query Language)** for managing data but have different feature sets and extensions.

## ORDBMS vs. RDBMS

- **ORDBMS** (Object-Relational Database Management System) is a DBMS that supports both relational data and object-oriented features, such as user-defined types, inheritance, and functions.
- **RDBMS** (Relational Database Management System) strictly adheres to the relational model and usually lacks the object-oriented features present in an ORDBMS.

## Features of PostgreSQL Relevant to Python API Development

- **ACID Compliance**: Ensures reliable transactions.
- **Complex Data Types**: Supports arrays, hstore, JSON, and more.
- **Extensible**: Allows defining custom data types, operators, and functions.
- **MVCC (Multi-Version Concurrency Control)**: Provides high concurrent access performance.
- **Procedural Languages Support**: Allows writing stored procedures in languages like PL/pgSQL, which is similar to Oracle's PL/SQL, and even Python.

## PostgreSQL for IT Administrators

- **Backup and Recovery**: Familiarize with `pg_dump` and `pg_restore`.
- **Security**: Understand roles, permissions, and use of SSL.
- **Performance Tuning**: Knowledge of indexes, query plans, and configuration settings.
- **Replication**: Set up and maintain streaming replication for high availability.
- **Monitoring**: Use tools like PgAdmin or command-line utilities to monitor database health.

## Using Prisma and Railway

- **Prisma**: An ORM that simplifies database workflows such as migrations and querying.
- **Railway**: A platform for deploying, managing, and scaling apps, including databases like PostgreSQL.

## Example Database Schema with Prisma vs. Traditional PostgreSQL

### Prisma Schema

```prisma
model User {
  id    Int     @id @default(autoincrement())
  email String  @unique
  name  String
  posts Post[]
  products Product[]
}

model Post {
  id       Int      @id @default(autoincrement())
  title    String
  content  String?
  author   User     @relation(fields: [authorId], references: [id])
  authorId Int
  comments Comment[]
}

model Product {
  id     Int    @id @default(autoincrement())
  name   String
  userId Int?
  user   User?  @relation(fields: [userId], references: [id])
}

model Comment {
  id     Int    @id @default(autoincrement())
  text   String
  post   Post   @relation(fields: [postId], references: [id])
  postId Int
}
```

### Prisma Migration Process

1. Update `schema.prisma` with the new `Product` model.
2. Generate the migration with `npx prisma migrate dev --name add_products`.
3. Review the generated SQL in the migration file.
4. Apply the migration, which will create the `Product` table and relationships.
5. Regenerate Prisma Client with `npx prisma generate`.

## Example Migration File Contents

```sql
CREATE TABLE "Product" (
  "id" SERIAL PRIMARY KEY NOT NULL,
  "name" TEXT NOT NULL,
  "userId" INTEGER,
  CONSTRAINT "Product_userId_fkey" FOREIGN KEY ("userId") REFERENCES "User"("id") ON DELETE SET NULL
);
CREATE INDEX "Product_userId_idx" ON "Product"("userId");
```

Remember to test migrations in a non-production environment before deployment. Reviewing the generated migration file is critical to ensure that the operations performed on the database match your intended schema changes.
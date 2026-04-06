# SQL Practice

This repository contains SQL queries that I practice on my local machine. I use PostgreSQL for practicing SQL queries, and I add queries that I have practiced here. It also contains some SQL queries that I found interesting and want to share with others.

> If you are a Mac user, setup is usually easier. I am a Windows user, so installation can sometimes be challenging.

## Setup

1. Download and install Docker Desktop.

   ```bash
   docker --version
   ```

2. Install the following VS Code extensions:

   - SQLTools
   - SQLTools PostgreSQL/Cockroach Driver

3. In the root of this folder, create a file named `docker-compose.yml` and add the following code:

   ```yaml
   version: "3.9"

   services:
     postgres:
       image: postgres:15
       container_name: sql_class_pg
       restart: always

       environment:
         POSTGRES_USER: postgres
         POSTGRES_PASSWORD: postgres
         POSTGRES_DB: postgres

       ports:
         - "5432:5432"

       volumes:
         - postgres_data:/var/lib/postgresql/data

   volumes:
     postgres_data:
   ```

4. Run the following commands in the terminal to start the PostgreSQL container:

   ```bash
   docker compose up -d
   docker ps
   ```

5. Open the SQLTools extension in VS Code and click the `+` icon to add a new connection. Fill in the details as follows:
   - Connection Name: postgres
   - Server Address: localhost
   - Port: 5432
   - Database Name: postgres
   - Username: postgres
   - Password: postgres (select save as plain text first)

6. Now you can connect to the PostgreSQL database and start practicing SQL queries. You can create a new file with the `.sql` extension and write your queries there.

7. Shortcut to run the query: `Ctrl + E`

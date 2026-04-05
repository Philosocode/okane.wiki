This page contains instructions for how to get the app up and running locally for development.


### Download and install tools
- [.NET 8.0 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) 
- [mise](https://github.com/jdx/mise)
- [Postgres 12+](https://www.postgresql.org/download/) (12+ is required for ICU collations)
- [make](https://www.gnu.org/software/make/)


### Install deps
- clone this repo and `cd` into the root directory
- `mise trust`: trust the `mise` config files
- `make deps`
- `pnpm approve-builds`: Approve `lefthook` (used for pre-commit and pre-push Git hooks)
- `make client/install`
- `make api/restore`
- `dotnet tool install -g dotnet-ef`


### Create an email to receive development emails
- e.g. https://ethereal.email


### Set up the database
- create the database and `okane` role:
```sh
$ psql -U postgres
psql (16.8 (Postgres.app))
Type "help" for help.

postgres=# create role okane with login password 'insertSecurePassword';
CREATE ROLE
postgres=# create database okane owner okane;
CREATE DATABASE
postgres=# \q
```

- `touch mise.local.toml`. This file is used to hold sensitive environment variables
```toml
# mise.local.toml
[env]
DbSettings__ConnectionString = 'Host=localhost;Username=okane;Password=<okaneRole'sPassword>;Database=okane'
EmailSettings__FromEmail = 'test@ethereal.email'
EmailSettings__SmtpHost = 'smtp.ethereal.email'
EmailSettings__SmtpUser = 'CoolUser'
EmailSettings__SmtpPassword = 'password1234'
```
- run migrations: `dotnet ef database update --project Okane.Api`


### Run the app
From the repo root:
- `make api/run`
- `make client/run`
- visit http://localhost:5173


### Aside: how do you view the website on a different device on the same network?
- `make client/run-host`


### Aside: how do you backup and restore the prod database locally?
- Ensure the database is created locally
- Connect to prod and dump the database
```sh
pg_dump --file okane.dump --format=custom --host localhost --dbname okane --username okane --password
```
- Restore the database locally
```sh
pg_restore --verbose --clean --no-acl --no-owner --host localhost --dbname okane okane.dump
```
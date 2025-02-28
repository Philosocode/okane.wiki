This page contains instructions for deploying to Linux. These instructions have been tested on Ubuntu 24.04.2 and Raspberry Pi 3. This guide is focused specifically on what's needed to deploy Okane and assumes that you know how to purchase a domain name, manage DNS records, and set up a Linux server.

### Droplet & DNS
- create a server (e.g. Digital Ocean droplet)
- create the appropriate DNS records pointing to the droplet


### Firewall
- install `ufw`. Expose ports 80, 443, and the API port (default: 5000)
- install `fail2ban`


### Postgres
- install [Postgres 12+](https://www.postgresql.org/download/)

> [!NOTE]
> On Raspberry Pi 3, the latest version of Postgres available for Raspbian Buster was Postgres 11. I followed [this guide](https://web.archive.org/web/20240621210153/https://blog.rustprooflabs.com/2019/07/postgresql-postgis-install-from-source-raspberry-pi) to compile Postgres from source.  
> Make sure to pass the `--with-icu` flag when compiling. If you get an "ICU is not supported in this build" error, try compiling a later major version.

- create an `okane` role with login password
- create an `okane` database with owner `okane`
- restart Postgres: `sudo systemctl restart postgresql`


### DotNet
- [install the .NET 8 **runtime**](https://learn.microsoft.com/en-us/dotnet/core/install/linux-ubuntu-install?tabs=dotnet8&pivots=os-linux-ubuntu-2204#install-the-runtime) (not SDK)
    + alternatively, publish with  `--self-contained true`. Then, you don't need to install the runtime


### Transfer the files to the server
- on your local machine:
    + `make api/publish/linux-64` (Ubuntu) or `make api/publish/linux-arm` (Pi)
    + transfer the files to the server: `rsync -qrP Okane.Api/bin/Release/net8.0/linux-x64/Publish ${SSH_TARGET}:~`
    + `make client/build`
    + transfer the files to the server: `rsync -qrP Okane.Client/dist ${SSH_TARGET}:~`
- on the server:
    + create directory: `/var/www/okane`
    + `sudo mv Publish /var/www/okane/Api`
    + `sudo mv dist /var/www/okane/Client`
- if this isn't your first deployment, run `sudo systemctl restart okane-api`


### Caddy
- install Caddy
- example Caddyfile. Location: `/etc/caddy/Caddyfile`:
```conf
# Set the email address that should be used to contact you if there is a problem with # your TLS certificates.
{
	email you@example.com
}

okane.domain.com {
	encode gzip

	log {
		format console
	}

	handle /api/* {
		@spaRequests host okane.domain.com
		reverse_proxy @spaRequests localhost:5000
	}

	handle {
		root * /var/www/okane/Client
		try_files {path} /index.html
		file_server
	}
}
```
- restart Caddy: `sudo systemctl restart caddy`


### Mail server
- create an account with Mailgun, SendGrid, Amazon SES, etc
- use the credentials in the following step


### Environment variables
- create `/etc/okane.env`
```sh
ASPNETCORE_ENVIRONMENT='Production'
ASPNETCORE_FORWARDEDHEADERS_ENABLED='true'

DbSettings__ConnectionString='Host=localhost;Username=okane;Password=okaneRolePassword'
EmailSettings__SmtpHost='insertHost'
EmailSettings__SmtpPort='587'
EmailSettings__SmtpUser='insertUser'
EmailSettings__SmtpPassword='insertPassword'
EmailSettings__FromEmail='insertFromEmail'
JwtSettings__IssuerSigningKey='generate this with </dev/random head -c 64 | base64'
```

### `systemd`
- create a `systemd` unit file: `sudo vim /etc/systemd/system/okane-api.service`
```conf
[Unit]
# Human-readable name for the service.
Description=Okane API service

# Wait until PostgreSQL is running and the network is "up" before starting the service.
After=postgresql.service
After=network-online.target
Wants=network-online.target

# Configure service start rate limiting. If the service is (re)started more than 5 times
# in 600 seconds then don't permit it to start anymore.
StartLimitIntervalSec=600
StartLimitBurst=5

[Service]
Type=exec
User=phi
Group=phi
EnvironmentFile=/etc/okane.env
WorkingDirectory=/var/www/okane/Api
ExecStart=/usr/bin/dotnet /var/www/okane/Api/Okane.Api.dll
# Automatically restart the service after 10 seconds.
Restart=on-failure
RestartSec=10
SyslogIdentifier=okane-api

[Install]
# Start the service automatically at boot time (the 'multi-user.target' describes a boot
# state when the system will accept logins).
WantedBy=multi-user.target
```
- if you compiled Postgres from source, you may also want to add a `systemd` file to automatically start Postgres:
```conf
[Unit]
Description=PostgreSQL database server
Documentation=man:postgres(1)

[Service]
Type=simple
User=postgres
ExecStart=/usr/local/pgsql/bin/postgres -D /usr/local/pgsql/data
ExecReload=/bin/kill -HUP $MAINPID
ExecStop=/usr/local/pgsql/bin/pg_ctl stop -D /usr/local/pgsql/data
KillMode=mixed
KillSignal=SIGINT
RuntimeDirectory=postgresql
Restart=on-failure
RestartSec=60
SyskogIdentifier=postgresql

[Install]
WantedBy=multi-user.target
```


### Check if the app is running
- visit the site. It should be up-and-running now!
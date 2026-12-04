---
sidebar_position: 1
---

# Production Version

### Docker Compose

- Make sure you have [Docker](https://docs.docker.com/engine/install/) with the [Compose plugin](https://docs.docker.com/compose/install/) installed and operational.
- The image is published at [ghcr.io/plankanban/planka](https://github.com/plankanban/planka/pkgs/container/planka).

## Steps to Install PLANKA

1. **Create a Folder**

   ```bash
   mkdir /opt/planka
   ```

2. **Download the `docker-compose.yml`**

   ```bash
   curl -L https://raw.githubusercontent.com/plankanban/planka/master/docker-compose.yml -o /opt/planka/docker-compose.yml
   ```

3. **Generate a Secret Key**

   ```bash
   openssl rand -hex 64
   ```

4. **Enter the Folder and Edit `docker-compose.yml`**

   ```bash
   cd /opt/planka
   nano docker-compose.yml
   ```

   Paste your generated **SECRET_KEY** and change the **BASE_URL**. PLANKA warns on every start while the key is missing, too short or still the example value.

   > **Security note:** Ensure that your internal services are specified in the outgoing block list (`OUTGOING_BLOCKED_IPS` / `OUTGOING_BLOCKED_HOSTS`). By default, only `localhost` and `postgres` hostnames are blocked. If you are using S3 or other internal integrations, we recommend adding their hostnames to the blocked list as well.

5. **Create an Admin User**

   ```bash
   docker compose run --rm planka npm run db:create-admin-user
   ```

   Sample output:

   ```bash
   Email: YOUR_ADMIN_EMAIL
   Password: YOUR_ADMIN_PASSWORD
   Name: ...
   Username (optional): ...
   ```

6. **Start Services**

   ```bash
   docker compose up -d
   ```

## Access PLANKA

Once the services are running, browse to **BASE_URL** and log in as **YOUR_ADMIN_EMAIL** with the password **YOUR_ADMIN_PASSWORD**.

Running it behind a [reverse proxy](../../configuration/reverse-proxy/nginx.md)? Set `TRUST_PROXY=true` as well. All settings are listed under [Environment Variables](../../configuration/environment-variables.md).

## Weeny Cloud

This community option runs the PLANKA Community image and PostgreSQL on your own Weeny Cloud server. The deployment guide covers initial account setup and the locations of the database and attachments.

[![Deploy on Weeny Cloud](https://weeny.cloud/deploy-on-weeny-cloud.svg)](https://weeny.cloud/deploy/planka)

## Additional Info

If you're not using Docker volumes and prefer to directly link folders (bind mounts), you'll need to adjust the permissions of those folders. This ensures that the default user running the Node.js application (usually called "node" with a user ID of 1000) can make changes to the files and folders inside. Run the following command to adjust the permissions:

```bash
chown -R 1000:1000 /mnt/path
```

---

Running PLANKA for a company? [PLANKA Pro](https://planka.app/pro?ref=docs-install) adds mobile support, SSO, calendar and timeline views, templates and PDF export, and can be trialled for 30 days on your own server.

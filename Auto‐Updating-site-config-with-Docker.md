# Auto-Updating Wallabag Site Configurations (Docker & Docker Compose Supplement)

This guide supplements the official [Wallabag Wiki entry on Auto-Updating Site Configurations](https://github.com/wallabag/wallabag/wiki/Auto%E2%80%90Updating-wallabag's-site%E2%80%90depended-config) by focusing specifically on **Docker** and **Docker Compose** deployments using the upstream repository from [`fivefilters/ftr-site-config`](https://github.com/fivefilters/ftr-site-config) repository.

---

## Overview

By default, Wallabag ships with a static snapshot of `graby-site-config` bundled inside its Docker image. Updating the Docker container does not always pull the latest site configurations immediately. 

By mounting the site configuration directory as a volume on your host system and turning it into a Git repository clone, you gain:
1. Direct control over site-specific parsing rules (`.txt` files).
2. The ability to pull upstream community updates automatically.
3. The option to maintain custom parser rules alongside community rules.

---

## Step-by-Step Setup

### Step 1: Clone the Upstream Repository on the Host

First, locate or create a persistent directory on your Docker host where you want to store the configuration files.

```bash
# Navigate to your persistent data directory (adjust path as needed)
cd /mnt/data/wallabag

# Clone the site-config repository directly
git clone https://github.com/fivefilters/ftr-site-config.git site_config
```

---

### Step 2: Configure `docker-compose.yml`

Bind-mount your host's `site_config` directory to the internal Graby path inside the Wallabag container (`/var/www/wallabag/vendor/j0k3r/graby-site-config`).

Add the following under the `volumes` section of your `wallabag` service:

```yaml
version: '3.8'

services:
  wallabag:
    image: wallabag/wallabag
    # ... other configuration options ...
    volumes:
      - /mnt/data/wallabag/images:/var/www/wallabag/web/assets/images
      # Mount host git repository to Wallabag's graby site_config location:
      - /mnt/data/wallabag/site_config:/var/www/wallabag/vendor/j0k3r/graby-site-config
```

---

### Step 3: Apply Changes & Restart Docker Services

Restart the Wallabag service to apply the new volume mount:

```bash
docker compose up -d wallabag
```

Clear the production cache in Wallabag so the application reloads the rules:

```bash
docker exec -it wallabag php bin/console cache:clear --env=prod
```

---

## Handling Custom Rules & Local Modifications

If you want to create or edit rules locally (e.g., modifying `taz.de.txt` or `deutschlandfunk.de.txt`) without breaking future `git pull` updates, follow these options:

### Option A: Tell Git to Ignore Local Changes to Tracked Files

To modify a file that already exists in the repository without Git flagging uncommitted local changes:

```bash
cd /mnt/data/wallabag/site_config
git update-index --assume-unchanged taz.de.txt
```

*(To reverse this later, run `git update-index --no-assume-unchanged taz.de.txt`).*

### Option B: Use Exclude for New Untracked Files

For newly created `.txt` files not present in upstream:

```bash
echo "custom-domain.de.txt" >> /mnt/data/wallabag/site_config/.git/info/exclude
```

---

## Automating Upstream Updates

Once you switch to a host-mounted volume, **Wallabag will no longer receive site config updates via container image updates**. You are responsible for fetching updates from the upstream repository.

### 1. Create the Update Script

Create a script on your host, for example at `/usr/local/bin/update_wallabag_siteconfig.sh`:

```bash
#!/bin/bash

# Path to your mounted site_config directory
CONFIG_DIR="/mnt/data/wallabag/site_config"
CONTAINER_NAME="wallabag"

echo "[$(date)] Updating Wallabag Site Configs..."
cd "$CONFIG_DIR" || exit 1

# Pull newest rules from GitHub
git pull origin master --ff-only

# Clear Wallabag internal cache to apply changes immediately
docker exec "$CONTAINER_NAME" php bin/console cache:clear --env=prod

echo "[$(date)] Update complete!"
```

Make the script executable:

```bash
chmod +x /usr/local/bin/update_wallabag_siteconfig.sh
```

### 2. Set Up a Cronjob

To check for updates weekly (e.g., every Sunday at 03:00 AM), add a cron task:

```bash
crontab -e
```

Add the following line:

```cron
0 3 * * 0 /usr/local/bin/update_wallabag_siteconfig.sh >> /var/log/wallabag_siteconfig_update.log 2>&1
```

---

## Summary Checklist

- [x] Host directory cloned from `https://github.com/j0k3r/graby-site-config`.
- [x] `docker-compose.yml` updated with volume mount to `/var/www/wallabag/vendor/j0k3r/graby-site-config`.
- [x] Container restarted and cache cleared.
- [x] Local overrides untracked using `git update-index --assume-unchanged`.
- [x] Cronjob configured for automatic upstream sync.

## Credits

This fine guide is from [@schwammtaucher](https://github.com/schwammtaucher) as proposed in [#9076](https://github.com/wallabag/wallabag/issues/9076)
Thank You!
## 1. Install Docker on openSUSE
### 1.1 Install Docker & Docker Compose
Run on your openSUSE system:
```bash
sudo zypper install docker docker-compose
```

This installs:
- docker — the container engine
- docker-compose — tool for running multi-container setups

### 1.2 Enable & Start Docker Service
```bash
sudo systemctl enable --now docker
```

This ensures Docker runs immediately and also after every reboot.

### 1.3 Add Your User to the Docker Group (Optional but Recommended)
Replace YOURUSER with your username:
```bash
sudo usermod -aG docker YOURUSER
```

Log out and log back in (or reboot) for the permission change to take effect.

This lets you run Docker without sudo.

### 1.4 Test Docker Installation
```bash
docker run hello-world
```

Expected result:

A message confirming that Docker is installed and working.

### 1.5 Test Docker Compose
Depending on your openSUSE version, one or both commands should work:
```bash
docker compose version
```

or

```bash
docker-compose version
```

If you see a version, Docker Compose is ready.

## 2. Run a Simple Docker Compose Test
Before installing any real services (Traefik, Nextcloud, Minecraft, Factorio, Terraria), we first verify that Docker Compose works correctly on the openSUSE system.

This step launches a tiny website using Docker to confirm everything is functioning.

### 2.1 Create a Test Website Folder
Inside your home-server directory, create a small test page:

```bash
mkdir -p services/web/test
echo "<h1>Docker Compose Test: OK</h1>" > services/web/test/index.html
```

This file will be served by Docker in the next step.

### 2.2 Create a Minimal docker-compose.yml
In the root of the project (home-server/docker-compose.yml), add:

```yaml
version: "3.9"

services:
  test-web:
    image: nginx:stable
    container_name: test-web
    ports:
      - "8080:80"             # Host port → Container port
    volumes:
      - ./services/web/test:/usr/share/nginx/html:ro
    restart: unless-stopped
```

This configuration:
- Runs nginx (a lightweight web server).
- Makes it available on port 8080 on your server.
- Serves the test page you created.

### 2.3 Start the Test Container
Run:
```bash
docker compose up -d
```

Check the container:
```bash
docker compose ps
```

test-web should be listed as “Up”.

### 2.4 Test in Your Browser
Open:
```code
http://YOUR_SERVER_IP:8080
```

If you see:
```code
Docker Compose Test: OK
```

Then your Docker installation and Compose setup are working correctly.

## 3. Create the Folder Structure for the Home Server
Now that Docker and Docker Compose are working, we prepare the directory structure for all future services.

This makes the project organized, easy to maintain, and ready for expansion.

### 3.1 Create Reverse Proxy Configuration Folder
Traefik (the reverse proxy) will store its config here:

```bash
mkdir -p reverse-proxy/dynamic
```

### 3.2 Create Service Folders
These folders will contain configuration files, templates, and other service-related data.

**Web — group webpage**
```bash
mkdir -p services/web/group-page
```

**Cloud — Nextcloud config (if needed later)**
```bash
mkdir -p services/cloud/nextcloud
```

**Gaming — servers for Minecraft, Factorio, Terraria**
```bash
mkdir -p services/gaming/minecraft
mkdir -p services/gaming/factorio
mkdir -p services/gaming/terraria
```

### 3.3 Create Data Folders (Persistent Storage)
These directories store the actual data for each container.

They survive updates, restarts, or rebuilds of the Docker images.

```bash
mkdir -p data/postgres
mkdir -p data/nextcloud
mkdir -p data/minecraft
mkdir -p data/factorio
mkdir -p data/terraria
```

### Result
Your project directory now has a clean structure:
```text
home-server/
├─ reverse-proxy/
│  └─ dynamic/
├─ services/
│  ├─ web/group-page/
│  ├─ cloud/nextcloud/
│  └─ gaming/
│     ├─ minecraft/
│     ├─ factorio/
│     └─ terraria/
└─ data/
   ├─ postgres/
   ├─ nextcloud/
   ├─ minecraft/
   ├─ factorio/
   └─ terraria/
```

This prepares everything for the next steps: adding real Docker Compose services (Traefik, Webpage, Nextcloud + Postgres, and all game servers).

## 4. Create the .env.example Configuration Template
All services in this project (Traefik, Webpage, Nextcloud, Postgres, Minecraft, Factorio, Terraria) use environment variables for their configuration.

To keep the setup clean and secure, these variables are stored in a file named .env, which is not committed to Git.


In this step, we create .env.example — a template that documents every variable the system needs.

### 4.1 Create the .env.example File
Inside the project root (home-server), create the file:

```bash
nano .env.example
```

Add the following content:
```env
# General
COMPOSE_PROJECT_NAME=home_server
TZ=Europe/Prague

# Reverse proxy (Traefik)
TRAEFIK_HTTP_PORT=80
TRAEFIK_HTTPS_PORT=443
TRAEFIK_DASHBOARD_DOMAIN=traefik.local

# Web - group webpage
GROUP_WEB_DOMAIN=group.local

# Cloud - Nextcloud + Postgres
NEXTCLOUD_DOMAIN=cloud.local
POSTGRES_USER=nextcloud
POSTGRES_PASSWORD=change_me
POSTGRES_DB=nextcloud

# Gaming - Minecraft
MINECRAFT_SERVER_NAME=MyMinecraftServer
MINECRAFT_EULA=TRUE
MINECRAFT_MEMORY=2G

# Gaming - Factorio
FACTORIO_SERVER_NAME=MyFactorioServer
FACTORIO_PORT=34197

# Gaming - Terraria
TERRARIA_SERVER_NAME=MyTerrariaServer
TERRARIA_PORT=7777
```

This file is committed to Git and serves as a reference for anyone setting up the server.

### 4.2 Create Your Real .env File
Copy the template:
```bash
cp .env.example .env
```

Open the real configuration file:

```bash
nano .env
```

Edit at least:
- POSTGRES_PASSWORD → set a strong real password
- Optionally: change domain names
- Optionally: change game server names and resource limits

## 5. Create the Traefik Reverse Proxy Configuration
Traefik is the reverse proxy that routes domain names (e.g., group.local, cloud.local) to the correct Docker services.

In this step, we create the base configuration files that Traefik needs.

### 5.1 Create the Main Traefik Configuration File
Create the file:
```bash
nano reverse-proxy/traefik.yml
```

Add the following content:
```yaml
entryPoints:
  web:
    address: ":80"
  websecure:
    address: ":443"

api:
  dashboard: true

providers:
  docker:
    exposedByDefault: false
  file:
    directory: "/dynamic"
    watch: true
```

This file configures:
- HTTP (port 80) and HTTPS (port 443) entry points
- Enables the Traefik dashboard
- Allows Traefik to read configurations from Docker labels
- Allows loading extra configuration from the reverse-proxy/dynamic/ folder

### 5.2 Create the Dynamic Configuration Folder
Create the placeholder file that will contain middlewares or advanced routing rules later:

```bash
touch reverse-proxy/dynamic/middlewares.yml
```

Traefik expects the /dynamic directory to exist, even if no rules are defined yet.


## 6. Add Traefik to Docker Compose and Start the Reverse Proxy
With the Traefik configuration files prepared in the previous step, we now add Traefik as the first active service in the Docker Compose stack.

This step launches Traefik and gives you access to its dashboard for monitoring routing and containers.

### 6.1 Stop Any Previous Test Stack
If the test web container from Step 2 is still running, stop it:

```bash
docker compose down
```

This ensures the environment starts clean.

### 6.2 Create or Update docker-compose.yml
Create or edit the main Compose file:

```bash
nano docker-compose.yml
```

Insert the following content:
```yaml
version: "3.9"

services:
  traefik:
    image: traefik:v3.0
    container_name: traefik
    restart: unless-stopped
    command:
      - "--api.insecure=true"
    ports:
      - "${TRAEFIK_HTTP_PORT}:80"
      - "${TRAEFIK_HTTPS_PORT}:443"
      - "8080:8080"      # Traefik dashboard
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./reverse-proxy/traefik.yml:/traefik.yml:ro
      - ./reverse-proxy/dynamic:/dynamic:ro
    environment:
      - TZ=${TZ}

networks:
  default:
    name: ${COMPOSE_PROJECT_NAME}_net
```

This configuration:
- Runs Traefik in a Docker container
- Maps ports 80, 443, and 8080
- Loads Traefik config from reverse-proxy/
- Gives Traefik access to Docker labels for routing
- Creates a dedicated project network

### 6.3 Start Traefik
Launch the Traefik service:

```bash
docker compose up -d
```

Check that it is running:
```bash
docker compose ps
```

The traefik container should show a status of “Up”.

### 6.4 Open the Traefik Dashboard
In your browser, visit:

```code
http://YOUR_SERVER_IP:8080
```

You should now see the Traefik dashboard, confirming that:
- Traefik is running
- Networking is working
- Docker integration is functional


```bash
```
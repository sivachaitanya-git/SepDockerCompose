# 💾 Docker Persistent Volumes – Step-by-step with Nginx

> **Goal:** show that data written inside a container is **lost** when the container is removed, then fix it with **volumes**.
> Everything runs on the Ubuntu VM. Open `http://<VM-PUBLIC-IP>:<port>` in a browser, or use `curl` on the VM.

**Ports used in this lab:** 8081, 8082, 8083, 8084. Open them in the VM's firewall (Azure network security group or AWS security group) if you want to use the browser, or just use `curl localhost:<port>` on the VM.

---

## 0. Theory in 1 minute

```
              Container
   ┌──────────────────────────────┐
   │  Writable layer  (temporary) │  ← deleted with "docker rm" ❌
   ├──────────────────────────────┤
   │  Image layers   (read-only)  │
   └──────────────────────────────┘
              │ mount
              ▼
   ┌──────────────────────────────┐
   │  VOLUME  (lives on the host) │  ← survives "docker rm" ✅
   └──────────────────────────────┘
```

| Type | Syntax | Data lives in | Best for |
|---|---|---|---|
| **No volume** | – | Container's writable layer | Temporary files only |
| **Named volume** | `-v web-data:/usr/share/nginx/html` | `/var/lib/docker/volumes/web-data/_data` (managed by Docker) | Databases, app data, production |
| **Bind mount** | `-v /home/azureuser/site:/usr/share/nginx/html` | A folder **you** choose on the host | Development, config files, live editing |

Nginx serves web pages from **`/usr/share/nginx/html`** inside the container, so that is the folder we will make persistent.

---

## Step 1 – The problem: data without a volume is lost

```bash
# 1. Run nginx with no volume
docker run -d --name web-nov -p 8081:80 nginx:alpine

# 2. Check the default page
curl -s localhost:8081 | grep -i "<h1>"
#   <h1>Welcome to nginx!</h1>

# 3. Change the page INSIDE the container
docker exec web-nov sh -c 'echo "<h1>Hello class! I will be gone soon 😢</h1>" > /usr/share/nginx/html/index.html'
curl -s localhost:8081
#   <h1>Hello class! I will be gone soon 😢</h1>

# 4. Stop and start: the change is STILL there (the container was not removed)
docker restart web-nov
curl -s localhost:8081
#   <h1>Hello class! I will be gone soon 😢</h1>

# 5. Remove the container and create a new one
docker rm -f web-nov
docker run -d --name web-nov -p 8081:80 nginx:alpine
curl -s localhost:8081 | grep -i "<h1>"
#   <h1>Welcome to nginx!</h1>        ← 💥 our change is GONE
```

**Lesson:** `stop`/`restart` keeps the data. `rm` deletes the writable layer and the data with it. In real life containers are removed **all the time**: upgrades, redeploys, crashes, scaling.

```bash
docker rm -f web-nov    # clean up
```

---

## Step 2 – The fix: a named volume

```bash
# 1. Create a named volume
docker volume create web-data
docker volume ls
#   DRIVER    VOLUME NAME
#   local     web-data

# 2. Run nginx with the volume mounted on the web root
docker run -d --name web1 -p 8082:80 \
  -v web-data:/usr/share/nginx/html \
  nginx:alpine
```

**Point out:** the volume was empty, yet nginx still shows its welcome page.
When an **empty named volume** is mounted on a folder that already has files in the image, Docker **copies those files into the volume** the first time. Bind mounts do **not** do this (see Step 4).

```bash
curl -s localhost:8082 | grep -i "<h1>"
#   <h1>Welcome to nginx!</h1>

# 3. Change the page
docker exec web1 sh -c 'echo "<h1>I am PERSISTENT 💾 - written at $(date)</h1>" > /usr/share/nginx/html/index.html'
curl -s localhost:8082
#   <h1>I am PERSISTENT 💾 - written at ...</h1>
```

### 🔥 The test: destroy the container

```bash
docker rm -f web1
docker ps -a | grep web1          # nothing: the container no longer exists

# Create a BRAND NEW container on the same volume
docker run -d --name web2 -p 8082:80 \
  -v web-data:/usr/share/nginx/html \
  nginx:alpine

curl -s localhost:8082
#   <h1>I am PERSISTENT 💾 - written at ...</h1>     ← ✅ data survived!
```

---

## Step 3 – Where does the data live on the server?

```bash
docker volume inspect web-data
#   "Mountpoint": "/var/lib/docker/volumes/web-data/_data"

sudo ls -l /var/lib/docker/volumes/web-data/_data
#   50x.html  index.html

sudo cat /var/lib/docker/volumes/web-data/_data/index.html
#   <h1>I am PERSISTENT 💾 - written at ...</h1>
```

### Edit from the host, see it in the container

```bash
echo "<h1>Edited directly on the HOST 🖥️</h1>" | sudo tee /var/lib/docker/volumes/web-data/_data/index.html
curl -s localhost:8082
#   <h1>Edited directly on the HOST 🖥️</h1>
```

Container path and host path are **the same files**:

```
Container:  /usr/share/nginx/html/index.html
                        ⇅  (same file)
Host:       /var/lib/docker/volumes/web-data/_data/index.html
```

> ⚠️ Editing files under `/var/lib/docker` is fine for a demo, but in real life change data **through the container**, or use a bind mount (next step).

---

## Step 4 – Bind mount: a folder you choose

```bash
# 1. Create a folder in your home directory with your own page
mkdir -p ~/mysite
cat > ~/mysite/index.html <<'EOF'
<html>
  <body style="font-family:sans-serif;text-align:center;margin-top:80px">
    <h1>🚀 Served from a BIND MOUNT</h1>
    <p>Edit ~/mysite/index.html on the VM and refresh!</p>
  </body>
</html>
EOF

# 2. Mount that folder into nginx
docker run -d --name web-bind -p 8083:80 \
  -v ~/mysite:/usr/share/nginx/html \
  nginx:alpine

curl -s localhost:8083 | grep "<h1>"
#   <h1>🚀 Served from a BIND MOUNT</h1>

# 3. Live edit: change the file on the host, NO restart needed
sed -i 's/BIND MOUNT/BIND MOUNT - edited live ✏️/' ~/mysite/index.html
curl -s localhost:8083 | grep "<h1>"
#   <h1>🚀 Served from a BIND MOUNT - edited live ✏️</h1>
```

**Point out:**
- A bind mount **hides** what the image had in that folder. `50x.html` is not there: `docker exec web-bind ls /usr/share/nginx/html` shows only `index.html`.
- If `~/mysite` were empty, nginx would return **403 Forbidden**. There is no copy-up for bind mounts.
- The path on the host must be **absolute**. `~` and `$(pwd)` are fine because the shell expands them. In Compose, `./mysite` is relative to the compose file.

---

## Step 5 – Read-only mounts (security)

The web server only needs to **read** the pages, so mount them read-only:

```bash
docker run -d --name web-ro -p 8084:80 \
  -v ~/mysite:/usr/share/nginx/html:ro \
  nginx:alpine

docker exec web-ro sh -c 'echo hacked > /usr/share/nginx/html/index.html'
#   sh: can't create /usr/share/nginx/html/index.html: Read-only file system   ← ✅ protected
```

---

## Step 6 – Share one volume between two containers

```bash
# web2 is still running on volume web-data (port 8082).
# Start a "writer" container that updates the page every 2 seconds.
docker run -d --name writer -v web-data:/data alpine \
  sh -c 'while true; do echo "<h1>⏰ Updated by the writer container: $(date +%T)</h1>" > /data/index.html; sleep 2; done'

curl -s localhost:8082 ; sleep 3 ; curl -s localhost:8082
#   <h1>⏰ Updated by the writer container: 10:15:02</h1>
#   <h1>⏰ Updated by the writer container: 10:15:04</h1>     ← nginx serves what the other container writes

docker rm -f writer
```

**Use case:** a sidecar pattern, for example one container generates reports or a static site and nginx serves them.

---

## Step 7 – Backup and restore a volume

```bash
# BACKUP: start a throwaway container that mounts the volume and tars it to the current folder
docker run --rm -v web-data:/source:ro -v "$(pwd)":/backup alpine \
  tar czf /backup/web-data-backup.tar.gz -C /source .
ls -lh web-data-backup.tar.gz

# DISASTER 💥: delete the container AND the volume
docker rm -f web2
docker volume rm web-data

# RESTORE into a new volume
docker volume create web-data
docker run --rm -v web-data:/target -v "$(pwd)":/backup alpine \
  tar xzf /backup/web-data-backup.tar.gz -C /target

docker run -d --name web3 -p 8082:80 -v web-data:/usr/share/nginx/html nginx:alpine
curl -s localhost:8082
#   ✅ the page from before the "disaster" is back
```

---

## Step 8 – The same thing with Docker Compose

Create `nginx-volume-demo/docker-compose.yml`:

```bash
mkdir -p ~/nginx-volume-demo && cd ~/nginx-volume-demo
mkdir -p site
echo "<h1>Hello from Compose + bind mount 🐳</h1>" > site/index.html

cat > docker-compose.yml <<'EOF'
services:
  web-named:
    image: nginx:alpine
    ports:
      - "8085:80"
    volumes:
      - web-content:/usr/share/nginx/html        # named volume

  web-bind:
    image: nginx:alpine
    ports:
      - "8086:80"
    volumes:
      - ./site:/usr/share/nginx/html:ro          # bind mount, read-only

volumes:
  web-content:                                   # declared here, Compose creates it
EOF

docker compose up -d
docker exec nginx-volume-demo-web-named-1 sh -c 'echo "<h1>Compose named volume survives 💾</h1>" > /usr/share/nginx/html/index.html'
curl -s localhost:8085
curl -s localhost:8086
```

### `down` vs `down -v` – the most important difference

```bash
docker compose down            # removes containers and network, KEEPS volumes
docker compose up -d
curl -s localhost:8085         # ✅ "Compose named volume survives 💾"

docker compose down -v         # ⚠️ also DELETES named volumes
docker compose up -d
curl -s localhost:8085 | grep "<h1>"   # 💥 back to "Welcome to nginx!"
```

> The volume is named **`nginx-volume-demo_web-content`**: Compose puts the project (folder) name in front.
> The bind-mounted `./site` folder is **never** deleted by `down -v`; it is just a folder on your disk.

Ports 8085 and 8086 are used here. Open them in the firewall too if you want to show this part in the browser.

---

## Step 9 – Cleanup

```bash
docker rm -f web-nov web1 web2 web3 web-bind web-ro writer 2>/dev/null
docker volume rm web-data 2>/dev/null
cd ~/nginx-volume-demo && docker compose down -v && cd ~
rm -rf ~/mysite ~/nginx-volume-demo ~/web-data-backup.tar.gz

docker volume ls                   # check what's left
docker volume prune                # removes ALL volumes not used by any container (careful!)
```

---

## 📋 Summary

| Command | Data after it runs |
|---|---|
| `docker stop` / `docker restart` | ✅ kept (even without a volume) |
| `docker rm` (no volume) | ❌ lost |
| `docker rm` (with volume) | ✅ kept in the volume |
| `docker compose down` | ✅ kept |
| `docker compose down -v` | ❌ named volumes deleted (bind-mount folders are kept) |
| `docker volume rm` / `prune` | ❌ deleted for good, unless you made a backup |

**Key points:**
1. Containers are **disposable**; data should not be.
2. **Named volume** = Docker manages where the data goes. Use it for databases (like `db-data` in GiggleCalc).
3. **Bind mount** = you choose the folder. Use it for code and config during development.
4. Add **`:ro`** when the container only needs to read.
5. **Back up** volumes. A volume protects against `docker rm`, not against `docker volume rm` or a lost disk.
6. In production on the cloud, use managed storage: Azure Disk or Azure Files, or Kubernetes **PersistentVolumes** (PV/PVC). The same idea, at cluster scale.

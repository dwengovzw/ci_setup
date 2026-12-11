# Production deploy: switch to the image built from the app's Dockerfile

A one-time runbook for the first production deploy after these branches:
- **Blockly-for-Dwenguino:** `feat/dwenguino-v3`, which contains the A1 security fixes, the A2 Dockerfile and Dwenguino V3 support.
- **ci_setup:** `feat/repo-dockerfile`.

After this deploy, later deploys only need the steps in [Normal deploys](#normal-deploys-after-this-one).

What changes on production:
- The image is built from `Dockerfile` in the app repository and **contains no `.env`**. The settings come from `/var/environments/prod.env` **on the production server**, through `env_file:` in `docker-compose.production.yml`.
- `/var/environments` is no longer mounted into the app container.
- The compile toolchains (Dwenguino, Halberd, Dwenguino V3) are inside the image. The container starts in seconds instead of downloading toolchains first.
- The container reports `healthy` or `unhealthy` (`/healthz`). Logs are much quieter (`LOG_LEVEL=info`).
- No database migration is needed. Saved programs get an optional `board` field; old ones count as Dwenguino.

Plan about 45 minutes, in the evening or during a holiday, never during school hours.

> ⚠️ **Never run `docker volume prune`, `docker system prune -a`, `docker compose down -v`, or recreate the
> `mongodb_server` container.** The live database is in an anonymous volume. Every compose command below names the
> `blockly_production` service and uses `--no-deps`, so MongoDB is never touched.

---

## 1. Before the deploy day (development machine and CI server)

> Once `feat/repo-dockerfile` is merged, the Jenkins jobs expect a `Dockerfile` in the app branch they build. Until
> `unified` contains it, the nightly staging job ("T and I build") fails at `docker build` and leaves the running
> staging container as it is. **Do not start the production job before `unified` contains the Dockerfile.**

1. **Merge the app branches, in this order:**
   1. `feat/dwenguino-v3` into `develop`. The old Jenkinsfiles still work with the new code.
   2. Check `/staging/develop` after the development pipeline ran: open the IDE, compile for Dwenguino, Halberd and Dwenguino V3.
   3. `develop` into `unified`.
2. **Merge `feat/repo-dockerfile` into `kiks-server-deploy`** (ci_setup). Check in each Jenkins job's configuration which ci_setup branch it reads its Jenkinsfile from. If the CI server uses a local checkout of ci_setup, `git pull` it.
3. **Env files on the CI server** need no changes. Development and staging read them with Docker Compose (`jenkins/app.compose.yml`), which understands the dotenv format: quotes, values over several lines, `NAME =value`.
4. **Run the development and staging pipelines** and check both sites: the IDE loads, logging in works, a saved program opens, and compiling works for all three boards.
   ```bash
   docker ps --format '{{.Names}}\t{{.Status}}'   # the app containers should show (healthy)
   ```

## 2. On the deploy day: production server (`ssh ubuntu@blockly.dwengo.org`)

### 2.1 Checks (read-only)
```bash
df -h /                                   # need at least 8 GB free (new image 4.5 GB + the old one as rollback)
docker ps --format '{{.Names}}\t{{.Image}}\t{{.Status}}'
ls -l /var/environments/prod.env          # must exist ON THIS SERVER
docker compose version                    # must be v2 ("Docker Compose version v2.x")
```

**`prod.env` must be the right file.** Until now the app used the `prod.env` from the **CI server**, which Jenkins baked into the image. From now on the app reads the copy **on the production server**. Compare the two:
```bash
sha256sum /var/environments/prod.env      # run on both servers; the hashes must match
```
If they differ, or the file is missing here, copy the CI server's version over (`scp`, then `chmod 600`). Also check, on the production server:
- `grep -E '^NODE_ENV=' /var/environments/prod.env` shows `production` (or nothing; the image defaults to `production`).
- `grep -E '^COOKIE_SECURE=' /var/environments/prod.env` shows `true`.
- **Docker Compose v2 is required.** `prod.env` contains quoted values; Compose v2 reads them like dotenv. If only the old `docker-compose` (v1) exists, install the plugin first (`sudo apt install docker-compose-plugin`) and use `docker compose` in every command below.

No new settings are required. Everything added since the last deploy has a default; see `backend/.env.example` in the app repository.

### 2.2 Fresh database backup and rollback point
```bash
# Database dump, copied off the server afterwards. Do not use ~/auto_dump.sh here: it deletes the previous dump first.
docker exec mongodb_server mongodump --archive --gzip > ~/before-deploy-$(date +%F).archive.gz
ls -lh ~/before-deploy-*.archive.gz       # should not be tiny
# on your own machine:  scp ubuntu@blockly.dwengo.org:before-deploy-*.archive.gz .

# Keep the current image under its own name, so pulling :latest cannot remove it
docker tag tomneutens/blockly_production_server:latest blockly_production_server:before-repo-dockerfile

# Keep the current compose file
cd /home/ubuntu/deploy
cp docker-compose.production.yml docker-compose.production.yml.before-repo-dockerfile
```

### 2.3 Build the new image
Start the **production** pipeline in Jenkins. It builds `unified` and pushes `tomneutens/blockly_production_server:latest` and `:sha-<commit>` to Docker Hub. Write down the `sha-…` tag from the build log; it is your rollback point for later deploys.

### 2.4 Update the compose file on the server
```bash
cd /home/ubuntu/deploy
git pull        # if this folder is a git clone of ci_setup; otherwise copy the new docker-compose.production.yml here
diff docker-compose.production.yml.before-repo-dockerfile docker-compose.production.yml
```
The diff should only show `env_file: /var/environments/prod.env` added and the `/var/environments` volume removed for `blockly_production`. The `mongodb` and `backup` services must be unchanged.

### 2.5 Switch over (about 1 minute of downtime)
```bash
docker login -u tomneutens                # if the server is not logged in to Docker Hub anymore
docker compose -f docker-compose.production.yml pull blockly_production
docker compose -f docker-compose.production.yml up -d --no-deps blockly_production
```

### 2.6 Check
```bash
docker ps --filter name=blockly_production_server --format '{{.Status}}'   # wait for "(healthy)", up to ~1 min
curl -s http://127.0.0.1:12033/healthz                                      # {"status":"ok"}
docker logs --tail 30 blockly_production_server                             # "Connected to the MongoDB database." and no errors
docker exec blockly_production_server ls /var/environments 2>&1             # should say: No such file or directory
```
In the browser, on https://blockly.dwengo.org:
- [ ] The IDE loads, and the board selector shows Dwenguino, Dwenguino V3 and Halberd.
- [ ] Log in (LeerID and/or GitHub), open a saved program, save it again.
- [ ] Compile for the Dwenguino (`.hex` download), the Halberd and the Dwenguino V3 (`.uf2` download, then the dialog with steps).
- [ ] The teacher dashboard opens.

If everything works: done. Remove the rollback image after a week or two (`docker image rm blockly_production_server:before-repo-dockerfile`).

### 2.7 Rollback (if something is wrong)
```bash
cd /home/ubuntu/deploy
cp docker-compose.production.yml.before-repo-dockerfile docker-compose.production.yml
sed -i 's#image: tomneutens/blockly_production_server:latest#image: blockly_production_server:before-repo-dockerfile#' docker-compose.production.yml
docker compose -f docker-compose.production.yml up -d --no-deps blockly_production
```
The old image still contains its own `.env` and starts as before. It downloads the Halberd toolchain at start-up, so give it a few minutes. Afterwards, find the cause on staging before trying again.

---

## Normal deploys (after this one)
1. Merge into `unified` and run the production pipeline in Jenkins. Note the `sha-…` tag.
2. On the production server:
   ```bash
   cd /home/ubuntu/deploy
   docker compose -f docker-compose.production.yml pull blockly_production
   docker compose -f docker-compose.production.yml up -d --no-deps blockly_production
   docker ps --filter name=blockly_production_server --format '{{.Status}}'   # (healthy)
   ```
3. **Rollback:** set `image:` in `docker-compose.production.yml` to `tomneutens/blockly_production_server:sha-<previous>` and run the `up -d` line again.
4. **Settings change:** edit `/var/environments/prod.env` on the production server, then run the `up -d` line with `--force-recreate` added. A plain `docker restart` does not reload `env_file`.

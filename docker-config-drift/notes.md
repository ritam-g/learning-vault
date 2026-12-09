# Configuration Drift and How Docker Images Solve It

> One line: Docker packs the OS libraries, runtime, dependencies and code into one **immutable image**, so every environment runs the exact same thing.

---

## 1. What is configuration drift?

- Servers start identical, then slowly become **different over time**.
- Nobody plans it. It happens through small changes:
  - manual installs (`apt install`, `npm i -g`)
  - quick hot-fixes over SSH on prod
  - OS or package updates at different times
  - different people setting up different machines
- Result: dev, test and prod have different OS, runtime and library versions.
- Classic symptom: **"It works on my machine"** but fails in prod.

### Example

| Environment | Node | Library | OS           |
| ----------- | ---- | ------- | ------------ |
| Dev laptop  | 18   | v1.0    | Windows      |
| Test server | 16   | v2.1    | Ubuntu 20    |
| Prod server | 14   | v3.0 (hot-fixed by hand) | Ubuntu 18 |

Same code, three different results.

---

## 2. Why drift is dangerous

- Bugs that cannot be reproduced locally.
- Deployments that pass in test and fail in prod.
- "Snowflake servers": unique, hand-tuned, nobody dares to touch or rebuild them.
- Hard to scale: a new server will not match the old one.
- Hard to rollback: you do not know what the old state was.
- Security risk: some servers miss patches.

---

## 3. How Docker solves it

### Core idea: build once, run anywhere

1. Write a **Dockerfile** (the recipe).
2. `docker build` creates an **image** (a frozen snapshot).
3. `docker push` stores it in a **registry**.
4. Every environment does `docker pull` and runs a **container** from the same image.

```
Dockerfile --build--> Image --push--> Registry --pull--> Dev / Test / Prod containers
```

### Why this removes drift

- **Immutable**: an image is read-only. Nobody can change it after it is built.
- **Self-contained**: the image includes OS libs, runtime, dependencies and code. The host only needs Docker.
- **Versioned**: `myapp:1.0`, `myapp:1.1`. A tag always points to one known state (use the digest `@sha256:...` for an exact guarantee).
- **Reproducible**: the Dockerfile is code, stored in git, reviewable.
- **Disposable containers**: to change something, you build a new image and replace the container. You never patch a running one.

---

## 4. Key concepts

| Term       | Meaning                                                              |
| ---------- | -------------------------------------------------------------------- |
| Dockerfile | Text recipe that describes how to build the image                    |
| Image      | Read-only template (layers). The frozen snapshot                     |
| Container  | A running instance of an image (plus a thin writable layer)          |
| Layer      | One step of the Dockerfile. Cached and reused                        |
| Registry   | Storage for images (Docker Hub, AWS ECR, GitHub GHCR)                |
| Tag        | Human name for a version (`1.0`, `latest`)                           |
| Digest     | Exact content hash of an image. Cannot change                        |

---

## 5. Example Dockerfile

```dockerfile
# Layer 1: base OS + Node runtime, pinned version
FROM node:18-alpine

WORKDIR /app

# Layer 2: dependencies (cached unless package files change)
COPY package*.json ./
RUN npm ci --omit=dev

# Layer 3: application code
COPY . .

CMD ["node", "server.js"]
```

Tips:
- Pin versions (`node:18-alpine`, not `node:latest`).
- Copy `package.json` first so the dependency layer is cached.
- Use `npm ci` (exact lockfile versions) instead of `npm install`.

---

## 6. Image layers

- Each instruction creates a **read-only layer**.
- Unchanged layers are **reused from cache**: fast builds and small pulls.
- A running container adds a **thin writable layer** on top. It is lost when the container is deleted.

```
[ writable container layer ]   temporary
[ app code                 ]   read-only
[ node_modules             ]   read-only
[ Node 18 runtime          ]   read-only
[ base OS (alpine)         ]   read-only
```

---

## 7. What about environment-specific config?

- The image must stay the **same** everywhere, so config goes **outside** the image.
- Inject it at runtime:
  - environment variables: `docker run -e DB_URL=...`
  - env file: `docker run --env-file prod.env myapp:1.0`
  - mounted config files or volumes
  - secrets managers (Docker/Kubernetes secrets, Vault, cloud secrets)
- Never bake passwords or API keys into the image.

```
Same image  myapp:1.0
   + dev.env   -> dev container
   + prod.env  -> prod container
```

---

## 8. Updating and rollback

- **Update**: change code -> build `myapp:1.1` -> stop old container -> run new one.
- **Rollback**: run `myapp:1.0` again. It is guaranteed identical to before.
- Rule: **replace, never patch.** No SSH into a container to fix things by hand.

---

## 9. Useful commands

```bash
docker build -t myapp:1.0 .              # build image
docker run -d -p 3000:3000 --env-file prod.env myapp:1.0
docker push myregistry/myapp:1.0         # upload
docker pull myregistry/myapp:1.0         # download on any server
docker image ls                          # list images
docker history myapp:1.0                 # see layers
docker diff <container>                  # show drift inside a running container
docker run --read-only myapp:1.0         # block writes to the container filesystem
```

---

## 10. Limits (Docker does not fix everything)

- Drift can still happen **inside a running container** if people `docker exec` and change things. Avoid it, or use `--read-only`.
- `FROM node:latest` or unpinned `apt-get install` makes builds differ **between build days**. Pin versions.
- The **host kernel** and Docker version can still differ (containers share the host kernel).
- Config and data drift can still happen outside the image (env vars, volumes, databases).
- Related tools: Docker Compose and Kubernetes keep the *deployment* config declarative; Terraform / Ansible handle *infrastructure* drift.

---

## 11. Quick recap

- Drift = environments slowly become different.
- Docker = one immutable image, same everywhere.
- Config = injected at runtime, never baked in.
- Change = build a new image and replace. Rollback = run the old tag.
- Mindset shift: **servers are cattle, not pets.**

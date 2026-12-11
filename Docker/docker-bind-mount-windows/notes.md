# Docker Bind Mount on Windows: Live Reload Fix

**TL;DR:** Mount your `src` folder into the container, and turn on polling so the file watcher notices changes.

```powershell
docker run --rm -it -p 3000:3000 -v "${PWD}/src:/app/src" -e CHOKIDAR_USEPOLLING=true my_app
```

---

## 1. Goal

- Run the Node.js/TypeScript app inside Docker.
- Edit files on Windows **without rebuilding** the image.
- Have the dev server **restart automatically** on save.

---

## 2. The Problem

Two separate jobs are involved:

| Job | What it does | Status |
|---|---|---|
| **Bind mount** | Makes Windows files visible inside the container | Worked |
| **File watcher** | Detects changes and restarts the server | Not reliable |

The container started fine and printed `Server running on port 3000`, but saving a file on Windows did not reliably trigger a restart.

**Why?** With Docker Desktop, files are shared across the Windows/Linux boundary, and file-change notifications don't always make it through.

> A working mount does not guarantee that auto-restart works. They are different things.

---

## 3. The Fix

Add one environment variable:

```powershell
-e CHOKIDAR_USEPOLLING=true
```

This makes the watcher **poll** (check files repeatedly) instead of waiting for filesystem events. After that, `tsx watch` caught the change:

```text
[tsx] change in ./src/server.ts Restarting...
Server running on port 3000
```

---

## 4. The Command Explained

```powershell
docker run --rm -it -p 3000:3000 -v "${PWD}/src:/app/src" -e CHOKIDAR_USEPOLLING=true my_app
```

| Part | Meaning |
|---|---|
| `--rm` | Delete the container when it stops |
| `-it` | Keep an interactive terminal attached |
| `-p 3000:3000` | Map Windows port 3000 to container port 3000 |
| `-v "${PWD}/src:/app/src"` | Mount local `src` to `/app/src` in the container |
| `-e CHOKIDAR_USEPOLLING=true` | Turn on polling for file watching |
| `my_app` | Image name |

---

## 5. Workflow

**Build** (only when dependencies or the Dockerfile change):

```powershell
docker build -t my_app .
```

**Run** (every time):

```powershell
docker run --rm -it -p 3000:3000 -v "${PWD}/src:/app/src" -e CHOKIDAR_USEPOLLING=true my_app
```

**Test it:**

1. Leave the container running.
2. Edit and save a file in `src`.
3. Look for `[tsx] change ... Restarting...` in the terminal.

---

## 6. Do I Need to Rebuild?

| What you changed | Rebuild? |
|---|---|
| Files inside `src` | No |
| `package.json` or lockfile | Yes |
| Dockerfile | Yes |
| Other files copied into the image (not mounted) | Yes |
| The `dev` script in `package.json` | Yes (it isn't covered by the `src` mount) |

---

## 7. What Didn't Work

| Attempt | Result |
|---|---|
| `-v ./src:/app/src` | Valid syntax, but didn't fix change detection |
| Absolute-path `--mount` syntax | Makes the path explicit, but didn't fix detection |
| `--poll` on the `tsx` command | Failed: `node: bad option: --poll` |
| Installing Nodemon locally | Doesn't affect an already-built image; also unnecessary |
| **`CHOKIDAR_USEPOLLING=true`** | **Worked** |

---

## 8. Key Takeaways

- **Bind mount** = shares files between Windows and the container.
- **Polling** = checks files repeatedly for changes.
- **`tsx watch`** = restarts the dev server when a change is detected.
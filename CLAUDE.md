# SoccerSignup

Weekly pickup-soccer signup sheet at **https://soccer.barada.dev**. Express + React (Vite),
SQLite through drizzle. Runs on the baradapi Pi (`ssh baradapi`) through Coolify.

## Deploying

**`git push` to `main` is the deploy.** Nothing else. GitHub Actions builds a `linux/arm64`
image on a native arm runner, pushes it to `ghcr.io/rafikee/soccersignup:latest`, and calls
the Coolify API, which pulls the image on the Pi and restarts the container. Moved off
Pi-side source builds on 2026-12-01.

```bash
~/.claude/skills/newapp/scripts/watch-deploy.sh soccersignup     # follow the build + deploy
~/.claude/skills/newapp/scripts/verify-app.sh soccersignup 832pi89oafvjuihzdwepy1b4 5000 soccer.barada.dev
gh workflow run build-and-deploy -R rafikee/SoccerSignup         # deploy with no code change
```

Run `verify-app.sh` from inside this repo. A 200 from the URL proves nothing on a redeploy,
because the container being replaced answers 200 too. The digest checks are what count.

**Never `docker build` on the Pi, and never deploy by hand.** Source builds peg the Pi's
load past 20 and drop SSH.

## Four names for one app

| Thing | Name |
|---|---|
| GitHub repo | `rafikee/SoccerSignup` |
| GHCR image | `ghcr.io/rafikee/soccersignup` (image names must be lowercase) |
| Coolify app | `soccer-signup-ghcr`, in project "Soccer Signup" |
| Hostname | `soccer.barada.dev` |

The pipeline scripts take one `<app>` argument and use it for both the repo and the image,
so pass **`soccersignup`**. GitHub treats repo names case-insensitively, which is why that
works for `gh`. `verify-app.sh` matches the argument against this checkout's origin URL
with a case-sensitive glob, so **origin here is set to the lowercase URL**
(`https://github.com/rafikee/soccersignup.git`). A fresh clone from the mixed-case URL will
skip check 2 until origin is changed the same way.

## This app's values

| | |
|---|---|
| Public URL | `https://soccer.barada.dev` |
| Image | `ghcr.io/rafikee/soccersignup:latest` (public) |
| Coolify app UUID | `832pi89oafvjuihzdwepy1b4` |
| Ports | host `5000` → container `5000` |
| Data | bind mount `/opt/coolify/soccer-signup/data` → `/app/data` |
| Server | `baradapi` (Pi 5) |

The old source-build app `q1dwpz3ou2k02ze8pamcu023` was deleted on 2026-12-01, along with
its 864 MB image on the Pi and the Coolify push webhook on this repo. GitHub Actions is the
only thing that deploys this app.

## Production data

The database is `/opt/coolify/soccer-signup/data/soccer.db` on the Pi, in WAL mode.
**Almost all of it lives in `soccer.db-wal`**: the `.db` file is one 4 KB page and the WAL
is ~300 KB, so a copy that takes only `soccer.db` is an empty database. Copy all three
files, or use `sqlite3 .backup`.

```bash
curl -s https://soccer.barada.dev/api/weeks | jq length      # 47 on 2026-12-01
```

`server/db.ts` runs `CREATE TABLE IF NOT EXISTS` at startup, so a fresh empty data
directory comes up working. Against the existing database it changes nothing.

**Backed up nightly since 2026-12-01.** `/opt/coolify/soccer-signup` was added to the Pi's
restic path list that day; before that this database had no backup at all. A copy taken
right before the migration is also in `data/data-prod-backup-20261201-pre-ghcr.tgz` in this
checkout (gitignored), with a second copy next to the live directory on the Pi.

## When a deploy doesn't take

```bash
cd ~/dev/SoccerSignup && ~/.claude/skills/newapp/scripts/verify-app.sh soccersignup 832pi89oafvjuihzdwepy1b4 5000 soccer.barada.dev
```

Eight checks from the image outward; the first failure names the layer. A 502 with a
healthy container means the host port isn't bound or the tunnel ingress is wrong.
`running:unknown` in Coolify is normal for an app with no healthcheck.

Full pipeline docs: `~/dev/baradapi-ghcr-runbook.md` (how this app was migrated, with the
gotcha catalogue). Changing the port or hostname touches three places: Coolify
`ports_mappings`, `/etc/cloudflared/config.yml` on the Pi, and the Cloudflare DNS record.

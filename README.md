# TVT26KMO-Linux

Course assignments for Linux server administration (cPouta/OpenStack).

## Structure

- `week1/` — basic web page
- `week2/` — Flask + SQLite visitor counter (now MariaDB on Server A)
- `week3/` — server status report script + cron
- `week4/` — server cloning, hourly backups, MariaDB replication
- `week5/` — LLM chat with CI/CD (separate repository: https://github.com/saarijk/TVT26KMO-Linux-LLM)
- `week6/` — Docker + SearXNG, DNS and HTTPS (Server B)

## Week 4 — Server cloning, backups and replication

Two servers in cPouta:

- **Server A** (master): `195.148.31.130`
  - Week 2 app at `http://195.148.31.130/viikko2/` (increments counter)
  - Week 3 report at `http://195.148.31.130/viikko3/`
- **Server B** (read-only replica): `86.50.23.104`
  - Week 4 page at `http://86.50.23.104/viikko4/` (displays replicated counter)

### How Server B was created

B was launched from a snapshot of A (`serverB-week4`). The same `.pem` key was reused; a new Floating IP was assigned. MariaDB was installed separately on B because the snapshot predated MariaDB setup on A.

### What's in `week4/`

| File | Purpose |
|---|---|
| `backup.sh` | Hourly rsync of A's `/var/www/html` to B's `/var/backups/website/` |
| `cron.txt` | Crontab line for the hourly schedule |
| `replication-config-sanitized.cnf` | A's and B's MariaDB settings (no passwords) |
| `index.php` | B's `/viikko4/` read-only counter page (public copy; real password only on B) |

### Backups

- Script: `backup.sh`, run by root's cron (`0 * * * *`) on A
- Destination: `/var/backups/website/html-<timestamp>/` on B, mode 700, owned by `backupuser`
- Access: `backupuser`'s SSH key is restricted with `from="195.148.31.130"` on B
- Log: `/var/log/website-backup.log` on A

### Database replication

- A: `server-id=1`, binary log on, `binlog_format=row`
- B: `server-id=2`, `read_only=ON`, replica of A
- Replication user `repl@86.50.23.104` has only `REPLICATION SLAVE` on A
- Read-only user `replica_ro@localhost` on B has only `SELECT` on `visitor_counter.*`

### Why replication ≠ backup

Replication mirrors changes — including deletions and corruption — within seconds. Historical backups are point-in-time snapshots that let you roll back. Replication provides availability and read scaling; backups provide recoverability.

### Links

- Server A: http://195.148.31.130/
- Server B: http://86.50.23.104/

## Week 5 — CI/CD pipeline and self-hosted LLM chat

Built in its own repository, because GitHub Actions only reads workflows from the repository root.

- Chat: http://195.148.31.130/viikko5/
- Documentation and test results: http://195.148.31.130/viikko5/docs
- Repository: https://github.com/saarijk/TVT26KMO-Linux-LLM

Deployed to Server A, since the chat writes to MariaDB and Server B's database is a read-only replica.

## Week 6: Docker, SearXNG, DNS and HTTPS

Done on Server B (`86.50.23.104`).

**Task A: Docker and SearXNG**
- SearXNG: `searxng/searxng:latest` in Docker, published as `127.0.0.1:8080:8080` (Docker proxy), memory limited to 512 MB, restart policy `unless-stopped`
- Reverse proxy: Nginx `location ^~ /salainenhakukone/` forwards to the container
- Screenshots: `week6/` (`docker ps`, `docker stats`, `ss`) and http://86.50.23.104/viikko6/
- SearXNG: http://86.50.23.104/salainenhakukone/

**Task B: DNS, HTTPS and virtual hosts**
- `srv091.dyn.oulu.net` points to `86.50.23.104` (HTTP and HTTPS)
- `fip-86-50-23-104.kaj.poutavm.fi` is a second, HTTP-only site on the same server
- Config and pages: `week6/nginx/` and `week6/sites/`

### Task A: How the container was started

```bash
sudo docker run -d --name searxng \
  --restart unless-stopped \
  --memory 512m \
  -p 127.0.0.1:8080:8080 \
  -v /opt/searxng/config:/etc/searxng \
  -v /opt/searxng/data:/var/cache/searxng \
  -e SEARXNG_BASE_URL=http://86.50.23.104/salainenhakukone/ \
  searxng/searxng:latest
```

| Option | Purpose |
|---|---|
| `-d` | run in the background |
| `--restart unless-stopped` | start again after a reboot or crash |
| `--memory 512m` | memory limit, so it can't starve MariaDB |
| `-p 127.0.0.1:8080:8080` | publish through Docker's proxy, on localhost only (Nginx is the only way in) |
| `-v ...` | keep settings and cache on disk |
| `SEARXNG_BASE_URL` | tells SearXNG its public address includes `/salainenhakukone/` |

### Task A: Nginx reverse proxy

Added inside the `server { }` block of `/etc/nginx/sites-available/default`:

```nginx
location = /salainenhakukone {
    return 301 /salainenhakukone/;
}

location ^~ /salainenhakukone/ {
    proxy_pass http://127.0.0.1:8080/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Scheme $scheme;
    proxy_set_header X-Script-Name /salainenhakukone;
}
```

### Task B: DNS name

I chose `srv091.dyn.oulu.net` from the course list and marked it as taken. The name is updated with a request to the Hurricane Electric dynamic DNS service (`https://dyn.dns.he.net/nic/update`) that sends the hostname, the name's password and the server's public IP (`86.50.23.104`). The password was typed into a shell variable with `read -s`, so it is not stored in the repository or in shell history. The server's answer was `good 86.50.23.104`, and `nslookup srv091.dyn.oulu.net` returns the same IP.

### Task B: HTTPS with the wildcard certificate

- The wildcard certificate (`*.dyn.oulu.net`, issued by Let's Encrypt, valid until 23 February 2027) comes from the course link.
- I listed the archive before extracting it, and checked that the key matches the certificate by comparing their public-key hashes.
- Installed to `/etc/ssl/dyn-oulu/`: the certificate is `644`, the private key is `600` and owned by root. The key is **not** in this repository.
- TCP 443 is open in the cPouta security group.

### Task B: two virtual hosts

One Nginx, two `server` blocks (`week6/nginx/week6-vhosts`). Nginx chooses the site by the hostname in the request.

| Name | Protocols | Document root | Content |
|---|---|---|---|
| `srv091.dyn.oulu.net` | HTTP and HTTPS | `/var/www/srv091` | `week6/sites/srv091/index.html` |
| `fip-86-50-23-104.kaj.poutavm.fi` | HTTP only | `/var/www/fip` | `week6/sites/fip/index.html` |

The two sites have different document roots and different HTML. The grading text also lists a bullet for the same page behind both names; because the task text asks for different content, I served different pages.

Requests by plain IP still go to the original default site, so `/viikko2/`, `/viikko4/`, `/viikko6/` and `/salainenhakukone/` are unchanged.

### Problems and fixes

- A wrong digit in the `fip-...` `server_name` made Nginx fall back to the default site. `nginx -T | grep server_name` showed the loaded name, and fixing the typo solved it.
- Updating packages restarted services on B. I checked that replication and Week 2 were still healthy afterwards.
---
layout: doc
title: "Installing Bongo from the binary release"
nav_title: "Install"
permalink: /docs/install/
source: https://github.com/bongo-project/bongo/blob/main/docs/install.md
---
{% raw %}
# Installing Bongo from the binary release

This guide installs and runs a Bongo mail + calendar server from a release zip —
no Docker, no build toolchain. Everything (web assets, templates, translations)
is embedded in a single self-contained binary.

If you would rather run under Docker + Traefik, see
[`../deploy/README.md`](https://github.com/bongo-project/bongo/blob/main/deploy/README.md) instead.

---

## 1. What's in the zip

Download the zip for your architecture from the
[GitHub releases page](https://github.com/bongo-project/bongo/releases), or
build the same zips from a source checkout with `make dist` (they land in
`dist/`).

```
bongo_<version>_linux_<arch>/
  bongo                # the server binary
  bongo-import            # mail import tool (mbox/maildir/eml/IMAP/Thunderbird)
  bongo.example.hcl       # fully annotated example configuration
  bongo.service        # systemd unit template
  INSTALL.md              # this guide
  README.md               # what this release is and what is not finished yet
  LICENSE                 # licence text
  THIRD_PARTY_NOTICES.md  # licences of bundled third-party components
```

`<arch>` is `amd64` (Intel/AMD x86-64) or `arm64` (ARM 64-bit, e.g. Raspberry
Pi 4/5, AWS Graviton). Pick the zip matching your machine — check with
`uname -m` (`x86_64` -> amd64, `aarch64` -> arm64).

The binaries are statically linked and have **no runtime dependencies** — no
libc, no database server, nothing to install alongside them.

---

## 2. Prerequisites

**To try it locally** you need nothing but the binary.

**To run a real, internet-facing mail server** you also need, outside this
software:

- A host that allows **outbound TCP port 25** (many cloud/VPS providers block
  it — if yours does, use an SMTP relay; see step 7).
- A **static IP** with a matching **PTR (reverse DNS)** record pointing at your
  mail hostname (e.g. `mail.example.com`).
- Control of your domain's **DNS** to publish A / MX / SPF / DKIM / DMARC
  records (the admin UI generates the exact records for you).
- A **TLS certificate** for the mail hostname (e.g. from Let's Encrypt).
  Without one, IMAP and POP3 fall back to a self-signed certificate (fine for
  testing; real clients will not trust it), and SMTP offers no STARTTLS at all,
  so authenticated submission on port 587 is unavailable because AUTH is only
  offered over TLS.
- Ports open: `25`, `587` (SMTP), `465` (SMTP over implicit TLS; needs `smtp.tls`, otherwise it is not started), `143`, `993` (IMAP), optionally `110`, `995`
  (POP3), and `443` (web UI). Binding ports below 1024 needs root or a
  capability grant (see step 6).

### Sizing

Measured with v0.19.1 on a 2 vCPU (shared), 4 GB virtual server with no
swap, antivirus off. Each stage ran once, so treat the figures as indicative;
`docs/design/load-test-results-v0.19.md` has the conditions.

- **CPU is the first limit,** mostly spent on new logins (TLS handshake and
  password check): about 16 to 17 new logins per second. That machine served
  6,000 accounts with 3,480 connected clients and 5 messages/s of inbound mail
  without errors, and delivered and indexed about 27 messages/s with no
  clients connected.
- **Memory.** Plan for about 1.5 GB with several hundred clients (1.35 GB after
  24 hours with about 870 clients), plus about 100 KB per open IMAP
  connection. The server has no memory ceiling of its own;
  without swap, running out stops it. The container in
  `deploy/docker-compose.yml` is limited to 2 GB (`mem_limit`); raise it on a
  larger machine.
- **Disk.** The search index takes several times the space of the mail it
  indexes: 15 to 32 KB per 4 KB message, and a full rebuild after an unclean
  stop can grow it to 2.5 times that until it merges. Leave room for it. Keep the data directory on local SSD or NVMe; Bongo
  refuses new mail with a temporary error while free space is below
  `storage.min_free_mb` (default 1,024 MB), and accepts it again once space
  returns (free space is checked every 10 s). It does the same when free
  inodes fall below `storage.min_free_inodes` (default 100,000; not checked on
  a file system that reports no inode count). `min_free_mb = 0` no longer
  turns this check off on its own: the inode floor keeps the monitor running,
  and both must be 0 to disable it. On ext4 inodes are fixed when
  the file system is made: see "Filesystem guidance" in `docs/storage.md`
  before formatting a volume for a large store. An older binary (before
  v0.19.0) refuses a config file that sets `storage.min_free_inodes`, as it
  does any key it does not know; upgrade every node before setting it.
- **Deleted mail.** By default the message files of deleted mail stay on disk
  for good: the clean-up is off until you set `storage.blob_gc`, because it
  deletes data. Start with `"dryrun"`, which only logs what it would remove
  (every 15 minutes), then set `"on"`. A changed value needs a restart. With
  the clean-up on, a file goes when nothing has referred to it for about an
  hour and three quarters.
- **Restarts.** A clean stop and start takes seconds. After an unclean stop
  (power loss, `kill -9`, out of memory) every search and folder index is
  rebuilt before the server accepts connections: 16 minutes for 10,000 small
  accounts and 61 minutes for 300,000 messages on that machine. Let `systemctl stop` finish rather than killing
  the process; `deploy/bongo.service` keeps systemd's default stop timeout
  (90 s).

---

## 3. Install the files

```bash
unzip bongo_<version>_linux_<arch>.zip
cd bongo_<version>_linux_<arch>

# Binaries onto PATH
sudo install -m 0755 bongo bongo-import /usr/local/bin/

# Config directory
sudo mkdir -p /etc/bongo
sudo cp bongo.example.hcl /etc/bongo/bongo.hcl

# Data + log directories
sudo mkdir -p /var/lib/bongo /var/log/bongo
```

Every key, its default and its reload class are listed in
[`configuration.md`](https://github.com/bongo-project/bongo/blob/main/docs/configuration.md).

The server discovers its config file in this order:
`--config` flag > `BONGO_CONFIG` env var > `./bongo.hcl` > `/etc/bongo/bongo.hcl`.
A file named by the flag or the variable that does not exist is an error.
Putting it at `/etc/bongo/bongo.hcl` means you can just run `bongo serve`.

---

## 4. Quickest possible test (no config, no DNS)

To confirm the binary runs on your machine before doing any real setup:

```bash
bongo serve --dev
```

Dev mode uses ephemeral storage, runs the mail protocols on high ports, and
auto-creates a login of `admin@localhost` / `admin`. The mail protocols' TLS
ports use a self-signed certificate. The web UI is always served over
plain **http** in dev mode (no TLS, so no certificate warning) at
<http://localhost:8080>.

Dev mode listens on this computer only. To reach it from another computer you
have to pass `--bind` and choose the password yourself:

```bash
read -rs BONGO_DEV_ADMIN_PASSWORD && export BONGO_DEV_ADMIN_PASSWORD
bongo serve --dev --bind 0.0.0.0
```

Without that variable the server refuses to start on such an address. Even then
use a network you trust, since the password crosses it in clear. Stop it with Ctrl-C — nothing is
persisted.

---

## 5. Configure a real server

Edit `/etc/bongo/bongo.hcl`. Every option is documented inline in the example.
The minimum you must change for a real single-domain server:

1. **Hostname** — set `smtp.hostname` to your mail host, e.g.
   `hostname = "mail.example.com"`.
2. **TLS certificates** — point the cert/key at your certificate. IMAP (993) and
   POP3 (995) read theirs from the `cluster.tls` block; SMTP reads `smtp.tls`;
   the web UI reads `web.tls`. Use the same fullchain/key for all three:
   ```hcl
   cluster { tls { cert_file = "/etc/bongo/certs/fullchain.pem"
                   key_file  = "/etc/bongo/certs/privkey.pem" } }
   smtp    { tls { cert_file = "/etc/bongo/certs/fullchain.pem"
                   key_file  = "/etc/bongo/certs/privkey.pem" } }
   web     { tls { cert_file = "/etc/bongo/certs/fullchain.pem"
                   key_file  = "/etc/bongo/certs/privkey.pem" } }
   ```
   A renewed certificate needs no restart: Bongo reloads the files on SIGHUP
   and within a minute of a change (see `docs/config-reload.md`).
   (To have Bongo obtain the certificate itself over ACME instead, see
   `docs/acme.md`.)
   Without a certificate the web UI, IMAP and POP3 use one the server makes
   itself, which browsers and mail clients do not trust.
   (Behind a TLS-terminating reverse proxy instead? Set `web.plain_http = true`
   and `web.behind_tls_proxy = true`, change `web.port` to `8080`, and list the
   proxy's address in `server.trusted_proxies`; without it `X-Forwarded-For`
   and `X-Forwarded-Proto` are ignored, so rate limits and lockout see the
   proxy's IP and HSTS is not sent.)
3. **Session secret** — generate one and keep it out of the file:
   ```bash
   openssl rand -base64 32
   ```
   Export it as `BONGO_WEB_SESSION_SECRET` (the systemd unit reads it from an
   environment file — see step 6). The same secret is needed to create the first
   admin (step 8).
4. **DNS** — publish A, `MX -> mail.example.com`, SPF (`v=spf1 mx ~all`) and
   DMARC (`p=none` to start) records, plus the PTR for the mail host. The admin
   UI's per-domain page generates the exact record set (and a BIND zone).

### DKIM (recommended)

Generate a signing key and enable the `smtp.dkim` block:

```bash
sudo mkdir -p /etc/bongo/secrets
sudo openssl genrsa -out /etc/bongo/secrets/dkim.key 2048
sudo openssl rsa -in /etc/bongo/secrets/dkim.key -pubout -outform DER 2>/dev/null \
  | openssl base64 -A            # this is the p= value for the DNS TXT record
```

```hcl
smtp {
  dkim {
    selector         = "mail"
    domain           = "example.com"
    private_key_file = "/etc/bongo/secrets/dkim.key"
  }
}
```

Publish the public key as a TXT record at `mail._domainkey.example.com`
(`v=DKIM1; k=rsa; p=<base64 from above>`).

Alternatively, once the server is running, generate a key per domain in the web
UI under **Admin → Domains → Manage**. The page shows the DNS TXT record to
publish, and no key file or `smtp.dkim` block is needed for that domain.

---

## 6. Run as a service (systemd)

The included `bongo.service` runs the server as a dedicated user, restarts on
failure (backing off to one attempt every 5 minutes on systemd 254 or later), and
grants the capability to bind low ports without running as root.

```bash
# Dedicated system user
sudo useradd --system --home /var/lib/bongo --shell /usr/sbin/nologin bongo || true
sudo chown -R bongo:bongo /var/lib/bongo /var/log/bongo /etc/bongo

# Secret in an environment file (root-only)
echo "BONGO_WEB_SESSION_SECRET=$(openssl rand -base64 32)" | sudo tee /etc/bongo/bongo.env >/dev/null
sudo chmod 600 /etc/bongo/bongo.env

# Install and start the unit
sudo cp bongo.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now bongo

# Watch it come up
journalctl -u bongo -f
```

---

## 7. External SMTP relay (smarthost)

If your host blocks outbound port 25, or you must send through a provider
(SendGrid, Mailgun, your ISP's smarthost), enable the relay block in
`bongo.hcl`. All outbound mail then goes through that server instead of
direct-to-MX:

```hcl
smtp {
  relay {
    enabled  = true
    host     = "smtp.provider.com:587"   # host:port of the smarthost
    username = "you@example.com"         # SMTP AUTH username (omit for none)
    password = "your-app-password"       # SMTP AUTH password
    # allow_insecure_auth = false        # only for a trusted link with no STARTTLS
  }
}
```

How it works: Bongo connects to the smarthost, performs opportunistic STARTTLS,
and sends `AUTH PLAIN` **only after TLS succeeds**. If the link cannot be
encrypted it refuses to send the credentials unless you explicitly set
`allow_insecure_auth = true` (use only on a trusted private network). Permanent
(5xx) recipient rejections are reported back; transient failures are retried
from the outbound queue.

When `enabled = false`, Bongo delivers directly to each recipient's MX. The
`mta_sts_enabled` / `dane_enabled` options (also in the relay block) harden that
direct-to-MX path and are ignored when a smarthost is in use.

Direct delivery connects to public addresses only. If other mail servers of yours
have private addresses in your DNS, set `allow_private_networks = true` in the
relay block; until then mail to them stays in the queue and the log names the
setting.

---

## 8. Create the first admin user

Production does not auto-create a login. With the server running, create one by
calling its internal endpoint (authenticated with the session secret):

```bash
bongo user create \
  --email you@example.com \
  --admin \
  --http-addr http://127.0.0.1:8081
```

`--http-addr` must point at the running node's control listener
(`server.control_addr`, default `http://127.0.0.1:8081`, always plain HTTP and
loopback only). The `/internal/*` routes are not served on the public web
port. If you change `server.control_addr`, pass the new address here, because
the CLI does not read the server config.
The secret must match the node's `web.session_secret`. It is read from the
environment variable `BONGO_WEB_SESSION_SECRET`, or from the file named by
`--session-secret-file` (`-` is standard input). The command asks for the new
password; in a script, use `--password-file`. The older `--password` and
`--session-secret` are deprecated and print a warning, because other accounts on
the server can read the arguments of a running command. Then log in to the web UI.

You do not need to add your primary domain: on startup the server adds it as a
managed domain, taking `smtp.dkim.domain` or, if that is unset, the registered
domain of `smtp.hostname` (`example.com` for `mail.example.com`). Add any
further domains under **Admin → Domains**; they are managed at runtime, not in
the config file.

### Listing users, domains and aliases

Three read-only commands list what the server holds, without the web UI. They
use the same control listener and session secret as `user create`:

```bash
bongo user list   [--domain example.com] [--json]
bongo domain list [--json]
bongo alias list  [--domain example.com] [--json]
```

- `user list` prints email, display name, enabled or disabled, global admin and
  the domains the account administers.
- `domain list` prints each hosted domain with its status, `alias_of` (set for a
  domain alias), catch-all target, user and storage quota, usage and whether a
  DKIM key exists. The key itself is never shown.
- `alias list` prints **address** aliases (an alias address and the account it
  delivers to), not domain aliases. Domain aliases are in the `ALIAS OF` column
  of `domain list`.
- `--domain` keeps only addresses ending in `@example.com`; subdomains do not
  match. `--json` prints a JSON array with the same fields as the table.
- `--http-addr` and `--session-secret-file` work as for `user create`; `--http-addr`
  accepts `host:port` or `http://host:port`. If the server cannot be reached
  the command prints one line naming the control address and exits non-zero.

The data comes from the node's own Pebble store, never from passwords, TOTP
secrets, recovery codes, DKIM keys or session material. A follower may lag the
leader by a few log entries. Each list is sorted and capped at 100000 rows; if
it is cut, the command still prints what it has, warns on stderr and exits
non-zero (narrow it with `--domain`). An older node that lacks these routes
answers 404, which the command reports as such.

### Locked out of two-factor authentication

A user who has lost both the authenticator app and the recovery codes cannot
sign in to the web UI. An administrator turns two-factor authentication off for
them under **Admin → Users →** the user **→ Reset two-factor**. A domain
administrator can do this for users of their domains, but not for a global
administrator. When no administrator can sign in, run the reset on the server,
with the same control listener and session secret as `user create`:

```bash
bongo user reset-2fa --email user@example.com \
  --http-addr http://127.0.0.1:8081
```

`--email` must be the account's primary address; an alias is refused. The
reset clears the authenticator secret, the recovery codes and the
**Require app passwords** switch, and ends every web session of the account.
App passwords keep working. The user signs in with the account password and can
set up two-factor authentication again; if the server requires two-factor
authentication for everyone, they are asked to at once. The command exits
non-zero when the address is not an account's primary address or two-factor
authentication is not on.

---

## 9. Importing existing mail

`bongo-import` ingests mail from mbox, maildir, `.eml`, IMAP and Thunderbird
profiles. See [`importing.md`](/docs/importing/).

Cron jobs and web applications on the same host can send mail through
`bongo sendmail`, a sendmail-compatible submission client. See
[`sendmail.md`](/docs/sendmail/).

---

## 10. Upgrading

Read the [compatibility policy](/docs/compatibility/) first: it gives the supported
upgrade path (v0.17.0 and later go straight to 1.0), the support window and why
downgrading is unsupported.

Stop the service, copy the data directory, replace the two binaries and start it
again. The copy is the only way back, and it holds all mail and password hashes,
so keep it private ([`node-restore.md`](https://github.com/bongo-project/bongo/blob/main/docs/node-restore.md)):

```bash
# Check your settings with the new version first; it also lists deprecated keys.
sudo sh -c 'set -a; . /etc/bongo/bongo.env; exec ./bongo config check -c /etc/bongo/bongo.hcl'
sudo systemctl stop bongo
sudo sh -c 'umask 077; tar czf /root/bongo-data-$(date +%F).tgz -C /var/lib/bongo .'
sudo install -m 0755 bongo bongo-import /usr/local/bin/
sudo systemctl start bongo
bongo version   # confirm the new version
```

`bongo config check` loads the file exactly as `bongo serve` does and exits 1 if
the new version would refuse it. The first command loads `bongo.env` because the
session secret is there; without it the check reports the secret as missing.
From 1.0 the server also refuses values that older versions silently replaced
with a default, such as a misspelt log level or a size without a unit (`25M`). Deprecated keys are warnings (exit 0); the
output names each with its replacement and never prints a value. It does not
open the data directory or start a listener.

**Some upgrades rebuild the search indexes at the first start.** The server
accepts no connections until the rebuild has finished, and logs its progress
(`fsm rebuild: progress`). Plan the upgrade for a quiet time and do not stop the
server during it. A supervisor that restarts a server because its health check
fails must wait for the rebuild too. In our tests 300,000 messages took about an
hour on a small server. This happens when you upgrade to v0.23.4 or later from any older release.

From v0.22 or older, read "Before you upgrade" in the
[v0.23.0 release notes](https://github.com/bongo-project/bongo/releases/tag/v0.23.0)
too: several defaults changed, such as HTTPS without a certificate and delivery
to private addresses.

---

## 11. Version check

Once a day Bongo asks the project whether a newer release exists. If one does,
global administrators see a banner on `/admin` with a link to the release notes;
a security release is shown in the error style and says so. Domain admins do
not see it.

- **Who asks.** Only the leader of a `server` role cluster, so a three-node
  cluster makes one request a day, not three. The first check runs 5 to 60
  minutes after a node becomes leader, but never sooner than 24 hours after the
  last recorded check; later checks run 24 hours plus 0 to 2 hours after the
  previous one. A failed check is not retried sooner than that.
- **What it sends.** The running version and a random instance ID, nothing
  else. See [privacy.md](/docs/privacy/).
- **What it shows.** The answer is validated before it is stored and again
  before it is shown: the version must be a semantic version and the release
  notes link must be an `https` URL on the same host as the check URL.
  Anything else is discarded and logged at debug level (component
  `update-check`). `/admin/version` also reports when the last check ran and
  its result, to global admins.
- **On the dashboard.** `/admin` shows the running version, whether it is up to
  date, when the last check ran and why it failed if it did. **Check now** makes
  the check at once, at most once a minute; the next automatic one follows a day
  later. It is not offered when the check is turned off or the build is not a
  release.
- **Dev mode and edge/agent roles never check.**
- **Mixed versions.** A node running an earlier release ignores the check. If it
  becomes leader, checks pause until an upgraded node leads again.

Configuration (both keys need a restart):

```hcl
server {
  update_check     = true  # set to false to turn the check off
  update_check_url = "https://update.bongo-project.org/v1/check"
}
```

With `update_check = false` no request is ever made. `update_check_url` must be
an `https` URL on port 443 or 8443 without user information, query or fragment.
{% endraw %}

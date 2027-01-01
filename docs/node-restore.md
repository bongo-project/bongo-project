---
layout: doc
title: "Restoring a whole node"
nav_title: "Restoring a whole server"
permalink: /docs/node-restore/
source: https://github.com/bongo-project/bongo/blob/main/docs/node-restore.md
---
{% raw %}
# Restoring a whole node

This page is the disaster-recovery runbook for a single node. It restores
accounts, mail, calendars, contacts, sharing grants, domains, aliases, groups and
web-editable settings onto a new node, from a cold copy of the data directory.

The integration test `TestNodeRestoreEndToEnd` (`test/integration/node_restore_test.go`)
runs these steps. It starts a node and seeds two accounts, mail in three folders
with flags, a calendar event, a contact, an accepted calendar share and a
web-editable setting. It stops the node, copies the data directory with `tar` and
deletes the original. It then starts a second node on an empty directory and new
ports, and reads everything back over IMAP, CalDAV, CardDAV and the web. A second
restore of the same archive leaves out the indexes and the clean-shutdown marker.
Run it with `make test-integration` or
`go test -race -tags=integration -run TestNodeRestoreEndToEnd ./test/integration/`.

## Node copy or per-user restore

| | Node copy (this page) | `bongo restore user` ([backup](/docs/backup/)) |
|---|---|---|
| Use for | the node is lost or its disk is damaged | one account lost mail |
| Restores | everything in the data directory | mail and tag definitions of one account |
| Calendars, contacts, grants, rules, settings | restored | not restored |
| Password hash and TOTP secret | restored | never touched; the account must exist |
| Mail goes to | the original folders | a new folder `Restored {run UTC}/{folder}` |
| Node state | the node is stopped while copying | the node stays online |

A per-user backup cannot rebuild a node. It holds no domains, aliases, settings
or password hashes.

## Take the copy

1. Stop the node and wait until it has exited. A clean stop writes the
   clean-shutdown marker `derived-indexes.clean` and releases the Pebble lock.
   Do not copy a running node: a copy of Pebble taken while it runs is not
   consistent.

   ```bash
   cd deploy
   docker compose stop bongo        # with systemd: sudo systemctl stop bongo
   ```

2. Archive `storage.data_dir` (`/data` in the compose file, `./data` on the
   host). The directory holds Pebble (which also holds the Raft log), the blobs,
   the spool, the Raft snapshots and the SQLite and Bleve indexes. With the
   systemd install the directory is `/var/lib/bongo`: use that after `-C`.

   ```bash
   sudo tar czf bongo-data-$(date +%F).tgz -C ./data .
   sudo chmod 600 bongo-data-*.tgz
   ```

3. `storage.pebble.wal_dir` and `cluster.raft.data_dir` are not read by a
   `server` node today, so they need no archive.

4. Start the node again.

   ```bash
   docker compose start bongo       # with systemd: sudo systemctl start bongo
   ```

The archive is as sensitive as the data directory. It holds password hashes,
TOTP secrets, all mail in clear, DKIM private keys, ACME account keys, the rspamd
password and sealed remote-account credentials. Keep the archive mode at 0600,
and encrypt it before it leaves the machine.

## Carry over what is not in the archive

| Item | Where it lives | Without it |
|---|---|---|
| `server.name` | config file | the node is a different Raft member; keep the old name |
| `web.session_secret` (`BONGO_WEB_SESSION_SECRET`) | config file or environment | sessions are invalid and `bongo` commands that sign requests with it are refused |
| `fetch.credentials_key` (`BONGO_FETCH_CREDENTIALS_KEY`) and `previous_credentials_keys` | config file or environment, never in the data directory | sealed remote-account passwords cannot be opened; the accounts show `needs_password` |
| DKIM private key (`smtp.dkim.private_key_file`) | file outside the data directory | outgoing mail is unsigned |
| TLS certificates (`smtp.tls`, `web.tls`, `cluster.tls` files) | files outside the data directory | the protocols serve a self-signed certificate |
| The config file | host | the node does not start |

Copy these separately from the archive and store them as carefully.

## Restore

1. Install the same `bongo` version, or a newer one, on the new host.
2. Create the empty data directory with mode 0700, owned by the user that runs
   `bongo` (UID 10001 in the compose file).

   ```bash
   mkdir -m 0700 data
   sudo chown 10001:10001 data
   ```

3. Extract the archive into it. `p` keeps the modes (0700 directories, 0600
   files).

   ```bash
   sudo tar xzpf bongo-data-2026-12-16.tgz -C ./data
   ```

4. Put the config file, the session secret, the fetch credentials key, the DKIM
   key and the certificates in place. Keep `server.name` unchanged. The host,
   IP address and ports may change.
5. Start the node and watch the log until it reports `bongo started`.

   ```bash
   docker compose up -d
   docker compose logs -f bongo
   docker compose exec bongo wget -qO- http://127.0.0.1:8080/health/ready
   ```

## What the start does

- With the whole data directory restored, the start finds the marker
  `derived-indexes.clean` at the applied index and keeps the SQLite and Bleve
  indexes (log line `fsm: derived indexes complete, skipping rebuild`).
- When the indexes or the marker are missing, the start rebuilds both from Pebble
  and the blobs before any listener opens (log line `fsm: derived indexes
  rebuilt`). A large mailbox makes this take a while.
- If you restore only `pebble/` and `blobs/`, the start notices that the
  `metadata/` or `search/` directory is missing and rebuilds even when a current
  `derived-indexes.clean` is present. Deleting the marker as well is harmless.

## Check the restore

1. Sign in over IMAP with an original password. The same password works because
   the password hash is in the archive.
2. Compare folders and message counts with the old node.
3. Open the web UI, the calendar and the contacts page. Open a calendar that
   another account shared; an accepted share is still accepted.
4. Open **Admin > Settings**. Values saved in the web UI are back; a value that
   the config file sets still wins over the stored one.
5. Check domains, aliases and the DNS records for the new host.

## Not covered

- A copy taken while the node runs.
- A cluster of several nodes. See the [multi-node checklist](/docs/multi-node-cluster-checklist/).
- Mail that arrived after the copy. It is not in the archive.
{% endraw %}

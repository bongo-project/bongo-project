---
layout: doc
title: "Compatibility policy for 1.x"
nav_title: "Compatibility and upgrades"
permalink: /docs/compatibility/
source: https://github.com/bongo-project/bongo/blob/main/docs/compatibility.md
---
{% raw %}
# Compatibility policy for 1.x

This document states what Bongo keeps stable within the 1.x series, what it does
not promise, how to upgrade, how long a release is supported and why downgrading
is unsupported. It applies from 1.0.0. Releases before 1.0 follow the pre-1.0
rule in [`SECURITY.md`](https://github.com/bongo-project/bongo/blob/main/SECURITY.md).

1.0 is a single-node release. Clustering is not part of the 1.0 promise.

## Stable surfaces

Within 1.x these surfaces do not break. A change to any of them that would need
an operator or a client to act waits for 2.0. The one exception is a security
fix that cannot be made any other way (see Security fixes).

### Configuration keys

The keys in the HCL configuration file (`internal/config/config.go`, annotated
in [`deploy/bongo.example.hcl`](https://github.com/bongo-project/bongo/blob/main/deploy/bongo.example.hcl)) are never removed and never change meaning within 1.x.
A key that is to be retired is deprecated first: the server logs a WARN when it
is set, for at least one minor release, and keeps honouring it. A deprecated key
is removed no earlier than 2.0. Run `bongo config check -c /etc/bongo/bongo.hcl`
before an upgrade to list the deprecated keys your file sets, with their
replacements; it also validates the file. New keys have a
default that keeps existing behaviour. See [`install.md`](/docs/install/) for how
the file is found and [`config-reload.md`](/docs/config-reload/) for which keys
reload without a restart. [`configuration.md`](https://github.com/bongo-project/bongo/blob/main/docs/configuration.md) lists every key
with its default and reload class; keys it marks experimental belong to the
incomplete edge and agent roles and are outside this promise.

### Data directory

A 1.x release starts on the data directory (`storage.data_dir`) that an earlier
1.x release left behind and upgrades it in place, with no manual step. This
covers the Pebble database, the blob store and the derived indexes.

How the data is laid out inside the directory is not part of the promise and
can change in a minor release, for example if a layout turns out not to scale.
A release that changes it moves the existing data itself, at the first start or
in a background pass, as v0.19 did when it moved blobs to the two-level
`{2 hex}/{2 hex}/{sha256}` paths and per-user index files into buckets. The
release notes say when a release moves data and how long the move is expected
to take. [`storage.md`](/docs/storage/) describes the current layout.

SQLite and Bleve are derived indexes and are rebuilt from Pebble and the blobs
when needed, automatically. Their file formats are not part of the promise.

### Pebble key space and protobufs

The key space ([`design/keyspace.md`](https://github.com/bongo-project/bongo/blob/main/docs/design/keyspace.md)) and the messages in
`proto/bongo/v1/` are internal and can change in a minor release, under the same
rule as the data directory: the upgrade converts existing data automatically.
Every change states in its design note how the upgrade converts the data and
what an older binary does with the new form. Do not read or write Pebble
directly; use the CLI, the web interface and the mail and calendar protocols.

### HTTP routes users bookmark

These paths keep working for browsers, mail clients and calendar clients:

- `/login`, `/login/2fa`, `/logout`
- `/`, `/summary`, `/mail/{mailbox}` (for example `/mail/INBOX`),
  `/mail/{mailbox}/{uid}`, `/compose`, `/search`
- `/calendar`, `/calendar/{year}/{month}`, `/calendar/week/{year}/{week}`,
  `/calendar/day/{year}/{month}/{day}`, `/calendar/agenda`, `/tasks`, `/contacts`
- `/settings` and `/settings/security`
- `/admin` and its pages (`/admin/users`, `/admin/domains`, `/admin/aliases`,
  `/admin/queue`, `/admin/settings`)
- `/caldav/`, `/carddav/`, `/.well-known/caldav` and `/.well-known/carddav`
- `/.well-known/autoconfig/mail/config-v1.1.xml`, `/mail/config-v1.1.xml`,
  `/autodiscover/autodiscover.xml` and `/.well-known/mobileconfig`
- published calendar feeds at `/pub/calendar/{owner}/{calendar}/{token}.ics`
- `/device-link/{user}/{token}`
- `/health/live` and `/health/ready`

Form and fragment endpoints that the pages post to and the HTMX fragments are
part of the web UI, not of this list.

### Command line

The `bongo` commands and their flags are stable: `serve`, `user` (`create`,
`list`, `reset-2fa`), `domain` (`list`), `alias` (`list`), `address`
(`orphans`, `repair`), `mail` (`dangling`, `purge-dangling`), `queue`
(`status`, `retry`, `drop`), `backup` (`user`, `search`), `restore` (`user`),
`cluster` (`status`, `snapshot`), `config` (`check`), `sendmail` and
`version`. `bongo-import` and its source subcommands are stable in the same
way. A command may gain flags and
subcommands. Output meant for people may gain columns or lines; use the exit
code for scripting.

### Control listener

`server.control_addr` (a loopback `host:port`, default `127.0.0.1:8081`) is the
control listener that `bongo user create` and the other administrative commands
reach through `--http-addr`. It serves plain HTTP on a loopback address only, and the server
refuses a non-loopback value. Its `/internal/*` endpoints are stable for the CLI
of the same version and are not a public API. Never expose the control listener
or put its routes on the public web port.

## Security fixes

A security fix may tighten a default, a limit or the validation of a
configuration value in a patch or minor release when no compatible fix closes
the hole. It does not remove a configuration key, and it does not change how
stored mail and calendar data is upgraded. The release notes describe such a
change under "Before you upgrade" and name the setting that restores the old
behaviour, if there is a safe one. v0.23.0 made a change of this kind: outgoing
mail is not delivered to private network addresses unless
`smtp.relay.allow_private_networks` is set.

## Not covered

These can change in any release:

- the internal Go packages (everything under `internal/`); Bongo has no
  importable Go API;
- the markup, CSS and JavaScript of the web UI, including element ids and HTMX
  fragment routes; do not script the UI by scraping it;
- the names and labels of metrics, unless listed as stable below;
- the layout inside the data directory, the Pebble key space and the protobuf
  messages, provided the upgrade converts existing data (see Data directory).

### Metrics

`/metrics` is served only to private and loopback clients. Every metric is
experimental unless this section lists it as stable. No metric is listed as
stable yet, so all `bongo_*` names, labels and help text may change in a minor
release.

## Upgrade path

- v0.17.0 and later upgrade straight to 1.0. The upgrade from v0.17.0 is tested
  in CI: `TestUpgradeFromV017` in `test/integration/upgrade_test.go` seeds a
  data directory with v0.17.0, stops it and starts the current build on it.
- An install older than v0.17.0 upgrades to v0.17.x first, starts it once, and
  then upgrades to 1.0.

Before any upgrade, stop the server and copy its whole data directory
([`node-restore.md`](https://github.com/bongo-project/bongo/blob/main/docs/node-restore.md), "Take the copy"). It is the only way back
(see Downgrade). A per-user backup ([`backup.md`](/docs/backup/)) cannot restore a
server. Read the release notes for new configuration. If you run
more than one node, upgrade every node before using a new config block or
feature, because an older node does not understand them. Steps for replacing the
binaries or the image are in [`install.md`](/docs/install/) section 10 and
[`../deploy/README.md`](https://github.com/bongo-project/bongo/blob/main/deploy/README.md).

## Support window

From 1.0.0:

- the latest 1.x minor release receives all fixes;
- the previous minor release receives security fixes only;
- anything older is not maintained.

Before 1.0.0 the rule in [`SECURITY.md`](https://github.com/bongo-project/bongo/blob/main/SECURITY.md) stands: only the latest
tagged release receives security fixes.

## Downgrade

Downgrading is unsupported. Newer releases write data that older ones cannot
read. The way back is to restore the copy of the data directory taken before the
upgrade ([`node-restore.md`](https://github.com/bongo-project/bongo/blob/main/docs/node-restore.md)). Known traps:

- v0.19.0 and later move message files and per-user indexes to a new directory
  layout. v0.18 and earlier cannot find the moved files.
- Blobs written with `storage.compress_blobs` on cannot be read by v0.18 or
  earlier. Mail stored that way is unreadable after a rollback.
- New config blocks stop an older binary at startup: `limits`, `pipeline.retry`,
  and any other block it does not know. The `antispam.rspamd` keys
  `learn_enabled`, `learn_url` and `learn_password` are keys, not a block, but an
  older binary rejects them as unknown keys, which also stops startup. The same
  goes for any key a newer release added, such as
  `smtp.relay.allow_private_networks` (v0.23.0).
- An older binary stores a new synthetic Raft command as a literal key, so the
  command has no effect and leaves a stray key. The per-feature notes in
  [`design/`](https://github.com/bongo-project/bongo/blob/main/docs/design) and [`design/keyspace.md`](https://github.com/bongo-project/bongo/blob/main/docs/design/keyspace.md) say what
  each addition does on an older binary.

This list is not exhaustive. Restore the copy instead of trying to reverse an
upgrade by hand.
{% endraw %}

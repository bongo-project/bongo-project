---
layout: doc
title: "Load test: v0.19.1"
permalink: /load-test/
---

# Load test: v0.19.1

The Bongo project repeated its load test on the same kind of server as the
[first run in November 2026](/load-test/november-2026/), from 4 to 14 December
2026. The run measured delivered mail, not only mail accepted by SMTP. Fixes
found during the run are in v0.19.1.

A shorter test on 22 December 2026 measured the CPU cost of delivery on v0.21.0
and on the development version of v0.22.0:
[Load test: delivery cost, December 2026](/load-test/december-2026/).

Two tests on 26 and 27 December 2026 measured delivery at 50 messages per second
and 25,000 clients connecting within one minute, on v0.23.0:
[Load test: v0.23.0](/load-test/v0.23.0/).

## Status of these numbers

- Each stage ran once. The comparison with November is between single runs on
  shared vCPUs, so the percentages are indicative. The load generator had a
  different CPU in each.
- The stages ran on development builds of v0.19.1 (up to commit `bbb036b2`).
  The tagged release adds Go 1.27.5, dependency updates and a translation
  review, and no change to the code measured here.
- Antivirus scanning was off in every stage. Antispam was on.

## Setup

| | |
|---|---|
| Server | Hetzner cx23: 2 shared vCPU (x86), 4 GB RAM, no swap, 38 GB local disk |
| Load generator | Hetzner cpx32: 4 shared vCPU (AMD), 8 GB RAM, on a private network. The November run used a cx33 (4 shared vCPU, 8 GB RAM) |
| Bongo | Development builds of v0.19.1 |
| Config | `deploy/loadtest.example.hcl`: antispam on, antivirus off, outbound mail to a test sink |
| Test domain | `bongo.test` (reserved by RFC 6761) |

The traffic model is the same as in November: 50% of accounts hold an IMAP IDLE
connection, 5% run an IMAP fetch and flag cycle every 30 seconds, 2% use CalDAV
and CardDAV every 60 seconds, 1% use POP3 every 60 seconds. A probe sends a
message every 5 seconds and measures delivery and search delay.

## Comparison with November

| Measure | November (v0.15) | v0.19.1 |
|---|---|---|
| Delivered and indexed, mail only | About 16 messages per second | About 27 messages per second |
| Client operations, 1,500 accounts | 24,002 at 92% CPU | 31,614 at about 50% CPU |
| Client operations, 3,000 accounts | 46,855 at 84% CPU | 65,032 at about 50% CPU |
| Client operations, 6,000 accounts | 87,124 at 100% CPU, 6 errors | 125,139 at about 83% CPU, 0 errors |
| IMAP login p50, 1,500 accounts | 0.5 seconds | 0.11 seconds |
| IMAP login, 6,000 accounts | p50 16.8 seconds | p50 0.16 seconds, p99 1.5 seconds |
| Open IMAP connections held | 15,000 | 20,000 |
| Clean stop under load | 5.0 seconds | 1.1 seconds |
| Full index rebuild, 10,000 accounts | 68 minutes | 16 minutes |
| 24-hour soak | Degraded after about 3 hours at 5 messages per second | 24 hours, 0 errors, every accepted message stored |

The same mixed workload ran 30% to 45% more client operations at about half
the CPU. The first limit is still CPU, now mostly spent on new logins (TLS
handshake and bcrypt).

## Results by stage

| Stage | Result |
|---|---|
| Mail only, ramp to 50 messages per second | 31,499 accepted with no errors. Delivered and indexed at about 27 per second; the backlog cleared 5.6 minutes after sending stopped |
| Mixed traffic, 1,500 accounts, SMTP ramp to 25 per second | 36,182 client operations, 0 errors, 0 IDLE reconnects. Accepted 17.4 messages per second; 116 messages left to index at the end, cleared in about 8 minutes |
| Open IMAP connections | 20,000 held with 0 errors at 16.7 new logins per second, login p99 0.92 seconds, about 100 KB of memory each. At 25,000 the login queue overflowed and clients timed out, as in November |
| Account scale | 6,000 accounts (3,480 clients) with 0 errors. At 10,000 accounts (5,800 clients) the CPU was saturated: 92 errors in about 210,000 operations and delivery delays of about 2 minutes, with no accepted message lost |
| Storage scale, 300,000 messages of 4 KB in 1,000 accounts | Bulk load at 32 messages per second. 7.07 GB on disk. IMAP accepting 4 seconds after a start, web 12 seconds. Backup 162 seconds (3.57 GB compressed) |
| 24-hour soak | See below |

## 24-hour soak

1,500 accounts: 750 IMAP IDLE connections, 75 active IMAP clients, 30 CalDAV
and CardDAV clients, 15 POP3 clients, and SMTP to 200 mailboxes at 10 messages
per second for 1 hour, 5 per second for 8 hours and 3 per second for 15 hours.

| Measure | Result |
|---|---|
| SMTP | 341,997 accepted; 0 rejected, deferred or timed out |
| Stored | Every accepted message stored and indexed (359,277 including probe mail) |
| Client operations | 1,344,488, 0 errors, 0 IDLE reconnects |
| SMTP latency, p50 / p99 | 11 to 33 ms / 377 to 475 ms, depending on the rate |
| Probe delivery delay | p50 0.69 seconds, p99 1.0 seconds, the same in every part of the 24 hours; all 17,280 delivered and found by search |
| Server log | 0 errors, 9 warnings about slow operations |
| Memory | Go heap stable at 250 to 300 MB. Resident memory rose from about 390 MB to 1.35 GB and stayed at 1.1 GB after the load stopped |
| CPU | At a constant 3 messages per second, CPU use rose from about 91% to 120% of the 200% available as the data grew |

## Failure cases

| Case | November | v0.19.1 |
|---|---|---|
| Restart under load | Mail protocols back after 2.8 seconds, web after 43 seconds | Mail protocols back after 4.0 seconds, web after 49 seconds; all IDLE clients reconnected; no errors logged |
| Disk below the free-space threshold, then full, for 15 minutes | SMTP deferred mail in the window; no accepted message lost | 2,700 messages deferred in the window, 3,599 accepted outside it; no accepted message lost; no restart |
| Outbound relay down for 30 minutes | 2,250 messages, each delivered once | 2,550 messages, each delivered once; queue cleared 16 minutes after the relay returned |
| Unclean stop | Index rebuild in 68 minutes, no listener open | Index rebuild in 16 minutes, no listener open |

## Fixed during this run (in v0.19.1)

| Problem |
|---|
| The spool read every queued file for each delivery, so a backlog slowed delivery further |
| Rebuilding search indexes after an unclean stop ran a 4 GB server out of memory |
| Search indexing wrote one segment per message and limited delivery to about 16 messages per second |
| With the index queue full, delivery indexed mail inline and slowed to about 14 messages per second |
| FETCH ENVELOPE parsed the whole message |
| IMAP IDLE sessions re-read the whole mailbox on every new message |
| CalDAV and CardDAV ran a bcrypt check on every request |

## Known limits

- **Search index growth after a rebuild.** At 300,000 messages the search
  index grew from 4.54 GB to 11.17 GB after a full rebuild. A server near its
  disk limit can run out of space after an unclean stop.
- **Rebuild downtime.** A rebuild keeps every listener closed: 16 minutes at
  10,000 accounts, 61 minutes at 300,000 messages.
- **Web after a restart.** A migration on every start holds the web interface
  back about 45 seconds.
- **Full disk.** IMAP flag changes are still written when the disk is full.
- **Relay recovery.** Queued mail waits for its own retry time after a relay
  returns, rather than going out at once.
- **Login rate.** About 16 to 17 new logins per second on 2 vCPUs. Above that,
  connections queue in the kernel and time out.

On this machine the practical limit for this traffic model is about 6,000
accounts.

## Not measured in this run

- The effect of antivirus scanning.
- How the limits move with more CPU, or on dedicated hardware.
- Memory beyond 24 hours.

## Repeating the run

The load tool is `scripts/loadgen` in the
[source repository](https://github.com/bongo-project/bongo). The runbook is
[docs/load-testing.md](https://github.com/bongo-project/bongo/blob/main/docs/load-testing.md).

No other mail server was tested, so this page makes no comparison.

---
layout: doc
title: "Load tests"
permalink: /load-test/
---

# Load tests

The Bongo project runs load tests on a small rented server and publishes the
results. This page has the latest figure for each measure and the version it was
measured on. Not every measure is repeated for every release.

All figures are for a Hetzner cx23 server: 2 shared vCPU, 4 GB RAM and local disk.
Antispam was on in the mail tests. Antivirus scanning was off.

## Latest figures

| Measure | Result | Version |
|---|---|---|
| Mail delivery | Kept up with 50 messages per second for 30 minutes, in three runs. 60 was the limit | [v0.23.2](/load-test/v0.23.2/) |
| Received to found by search, at 50 per second | 95% within 1.7, 6.8 and 7.6 seconds in three runs, none missing. On a faster processor, v0.23.0 took 1.7 seconds | [v0.23.2](/load-test/v0.23.2/) |
| Open IMAP connections | 25,000 held, using up to 2.4 GB of memory | [v0.23.2](/load-test/v0.23.2/) |
| 25,000 clients connecting within one minute | All connected in under 6 minutes, no timeouts | [v0.23.2](/load-test/v0.23.2/) |
| CPU time per delivered message | 22 to 23 ms on Intel Skylake. About 14 ms on AMD EPYC with v0.23.0 | [v0.23.2](/load-test/v0.23.2/) |
| Accounts with mixed mail, calendar and contact traffic | 6,000 accounts with no errors. At 10,000 the CPU was saturated | [v0.19.1](/load-test/v0.19.1/) |
| 24-hour soak, 1,500 accounts | 341,997 messages accepted, 0 errors, every accepted message stored | [v0.19.1](/load-test/v0.19.1/#24-hour-soak) |
| Disk use compared with raw mail | 1.4 times with 2,000 messages per account, 2.2 times with 10 | [v0.23.2](/load-test/v0.23.2/) |
| Full disk, and a 30-minute relay outage | No accepted message lost | [v0.19.1](/load-test/v0.19.1/#failure-cases) |

The v0.23.2 test is the final load test before 1.0. The provider assigns the processor
of a cx23 server, and it affects the results: the v0.23.2 test ran on Intel Skylake, the
v0.23.0 test on AMD EPYC.

## Known limits

These apply to v0.23.2. The figures are from the v0.19.1 test unless another
version is named.

- **Memory limits the number of connections.** On v0.23.0 the server ran out of
  memory at about 40,000 open IMAP connections. The default limit is 1,024
  (`imap.max_connections`).
- **An unclean stop needs an index rebuild.** Mail and web stay closed until it
  is done: 16 minutes at 10,000 accounts, 61 minutes at 300,000 messages.
- **The search index is larger after a rebuild.** At 300,000 messages it grew
  from 4.54 GB to 11.17 GB. The server refuses new mail before the disk is full.
- **The web interface starts after the mail protocols.** After a restart it
  was available about 45 seconds later than mail.
- **Mail queued during a relay outage waits for its next retry.** That is at most
  30 minutes after the relay returns.
- **Flag changes, moves and deletes are still accepted when the disk is full,** so
  that users can free space.

## Not measured

- The effect of antivirus scanning.
- Servers with more CPU, or with dedicated CPU.
- Mail delivery at 50 messages per second with mail clients connected.
- Runs longer than 24 hours.

## All tests

| Test | Date | What it measured |
|---|---|---|
| [v0.23.2](/load-test/v0.23.2/) | 30 and 31 December 2026 | Final test before 1.0: delivery from 30 to 100 messages per second, 25,000 clients connecting within one minute, and disk use |
| [v0.23.0](/load-test/v0.23.0/) | 26 and 27 December 2026 | Delivery at 50 messages per second, and 25,000 clients connecting within one minute |
| [Delivery cost](/load-test/december-2026/) | 22 December 2026 | CPU time per message on v0.21.0 and the development version of v0.22.0 |
| [v0.19.1](/load-test/v0.19.1/) | 4 to 14 December 2026 | Full series: mail, clients, connections, accounts, storage, 24-hour soak and failure cases |
| [First run](/load-test/november-2026/) | November 2026 | The first full series, on v0.15 |

## Repeating the tests

The load tool is `scripts/loadgen` in the
[source repository](https://github.com/bongo-project/bongo). The runbook is
[docs/load-testing.md](https://github.com/bongo-project/bongo/blob/main/docs/load-testing.md).

No other mail server was tested, so these pages make no comparison.

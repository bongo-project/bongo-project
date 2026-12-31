---
layout: doc
title: "Load test: v0.23.2"
permalink: /load-test/v0.23.2/
---

# Load test: v0.23.2

On 30 and 31 December 2026 the Bongo project ran the final load test before 1.0 on the
published v0.23.2 release. It covers mail delivery, 25,000 mail clients that connect
within one minute, and disk use.

## Summary

- The server kept up with 50 messages per second. 60 was the limit, and from 70 it
  fell behind.
- The search target was met in one of three runs: 95% of the messages found by search
  within 5 seconds. The other two took 6.8 and 7.6 seconds.
- No message was lost at 50 messages per second. After an overload, every message was
  stored. In one overload run 8 messages were not yet searchable when they were counted.
- All 25,000 clients connected in under 6 minutes, with no timeouts.
- Mail used 1.4 to 2.2 times its own size on disk, including the search index.

## Status of these numbers

- The server had shared vCPUs and an Intel Skylake processor. The
  [v0.23.0 test](/load-test/v0.23.0/) used the same plan with a faster AMD EPYC
  processor, so v0.23.0 was measured again on the Intel server.
- Mail and clients were tested separately.
- Antivirus scanning was off. Antispam was on in the mail tests.

## Setup

| | |
|---|---|
| Server | Hetzner cx23: 2 shared vCPU (Intel Skylake), 4 GB RAM, local disk |
| Load generator | Hetzner ccx13: 2 dedicated vCPU, 8 GB RAM, on a private network |
| Mail tests | 1,500 mailboxes with 50 messages each. 8 KB messages to 1,499 mailboxes in turn |
| Connection test | 5,000 accounts with 5 messages each. 25,000 IMAP clients from 4 addresses |

## Delivery at 50 messages per second

Each run lasted 30 minutes and accepted 89,999 messages without an error.

| Measure | v0.23.2 (3 runs) | v0.23.0 (2 runs) | v0.23.0 on AMD (2 runs) |
|---|---|---|---|
| Received to found by search, p50 | 0.9 seconds | 0.9 seconds | 0.4 seconds |
| Received to found by search, p95 | 1.7, 6.8 and 7.6 seconds | 2.2 and 4.0 seconds | 1.6 and 1.7 seconds |
| Messages missing from search | 0 | 0 | 0 |
| CPU time per message | 22 to 23 ms | 22 ms | About 14 ms |
| CPU use, average of 2 cores | 1.1 | 1.1 | 0.7 |
| Memory, maximum | 1,316 MB | 1,359 MB | 1,294 MB |

Both versions used the same CPU time per message on the Intel server. The runs show no
sign that v0.23.2 is slower than v0.23.0, but they vary too much to exclude a small
difference.

## Higher rates

The rate rose from 30 to 100 messages per second in steps of 10 minutes. The test ran
three times.

| Messages per second | Longest wait for the search index | Result |
|---|---|---|
| 30 and 40 | Under 1 second | Keeps up |
| 50 | 9 to 21 seconds | Keeps up, with short delays |
| 60 | 33 to 74 seconds | At the limit |
| 70 and above | 5 minutes and more, growing | Falls behind |

When about 50,000 messages were waiting, the server answered new mail with a temporary
error, so that the sender tries again later. It refused no message for good. Memory
stayed under 2 GB. The queues were empty about half an hour after the load ended.

| Run | Stored | Missing from search |
|---|---|---|
| 1 | 368,028 | 0 |
| 2 | 353,370 | 8, counted before the index had caught up |
| 3 | 351,275 | 0 |

The data of run 2 was overwritten before the 8 messages could be checked again.

## 25,000 clients connecting within one minute

| Measure | Run 1 | Run 2 |
|---|---|---|
| Clients connected | 25,000 of 25,000 | 25,000 of 25,000 |
| Time until all were connected | About 5.75 minutes | About 5.5 minutes |
| Clients that timed out | 0 | 0 |
| Memory, maximum | 2.4 GB of 4 GB | 2.4 GB of 4 GB |

A client that is refused during the rush waits and tries again. On the AMD server,
v0.23.0 needed about 4.5 minutes.

## Disk use

| | 5,000 accounts with 10 messages | 50 accounts with 2,000 messages |
|---|---|---|
| Raw mail | 3.40 GiB | 7.18 GiB |
| On disk | 7.56 GiB | 9.95 GiB |
| Disk compared with raw mail | 2.22 times | 1.39 times |
| Per account | 1.55 MiB | 204 MiB |
| of which message files | 0.71 MiB | 148 MiB |
| of which search index | 0.80 MiB | 54 MiB |
| of which other data | 0.04 MiB | 2.6 MiB |

An account without mail used less than 1 KB once the database had compacted its data.
The mail was synthetic and loaded in bulk.

## Before and after the storage and performance work

| Measure | Before | v0.23.2 |
|---|---|---|
| Delivery on 2 shared vCPU | About 16 messages per second in the first test, 27 on v0.19 | 50, with the limit at about 60 |
| 25,000 clients connecting | At most 13,675 connected on v0.19 | All connected, no timeouts |
| Disk compared with raw mail | 6.3 to 7.9 times on v0.18.0 | 1.4 to 2.2 times |

The v0.18.0 disk figures come from a smaller test on macOS.

## Repeating the run

The runbook is
[docs/load-testing.md](https://github.com/bongo-project/bongo/blob/main/docs/load-testing.md).
The technical report is
[docs/design/load-test-results-v0.23.2.md](https://github.com/bongo-project/bongo/blob/main/docs/design/load-test-results-v0.23.2.md).

No other mail server was tested, so this page makes no comparison.

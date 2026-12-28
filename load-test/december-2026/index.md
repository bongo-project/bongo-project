---
layout: doc
title: "Load test: delivery cost, December 2026"
permalink: /load-test/december-2026/
---

# Load test: delivery cost, December 2026

On 22 December 2026 the Bongo project measured how much CPU the delivery of a
message costs, first on v0.21.0 and then on the development version that became
v0.22.0. Three changes between the two were made because of this test. The full
series with clients, connections and a 24-hour soak is the
[v0.19.1 load test](/load-test/v0.19.1/).

## Status of these numbers

- Each run was done once per version, on a server with shared vCPUs.
- The second version is a development build (commit `f17a085d9967`), not a
  tagged release.
- The runs measured incoming mail only. No IMAP, POP3, CalDAV or CardDAV clients
  were connected.
- Antivirus scanning was off. Antispam was on.
- These are not the final figures for 1.0. The final load test runs on a tagged
  release.

## Setup

| | |
|---|---|
| Server | Hetzner cx23: 2 shared vCPU, 4 GB RAM, local disk |
| Load generator | Hetzner ccx13: 2 dedicated vCPU, 8 GB RAM, on a private network |
| Data at the start | 1,500 mailboxes with 50 messages each, the same copy before every run |
| Load | 31,500 messages of 8 KB: 25 per second for 10 minutes, then 50 per second for 5.5 minutes |

Each version received the load in two ways. In one run all mail went to 4
mailboxes. In the other it went to 1,499 mailboxes in turn, which is harder: the
server keeps 512 search indexes open, so almost every delivery has to open
another one.

## Mail to 1,499 mailboxes

| Measure | v0.21.0 | Development version |
|---|---|---|
| Accepted / errors | 31,499 / 0 | 31,499 / 0 |
| CPU time per delivered message | About 130 ms | 16 ms |
| SMTP response, p50 / p99 | 655 / 2,228 ms | 13 / 82 ms |
| Delivery delay, p50 / p95 | 249 / 487 seconds | 0.2 / 0.6 seconds |
| Test messages found by search | 5 of 181 | 186 of 186 |
| Most messages waiting for delivery | 21,254 | 72 |
| CPU use, average of 2 cores | 1.5 | 0.5 |
| Memory, maximum | 957 MB | 821 MB |

v0.21.0 delivered about 11 messages per second in this run and fell behind from
the first minute. Its delivery delay covers only the 83 of 186 test messages that
arrived before the measurement gave up.

## Mail to 4 mailboxes

| Measure | v0.21.0 | Development version |
|---|---|---|
| Accepted / errors | 31,499 / 0 | 31,499 / 0 |
| CPU time per delivered message | 28 ms | 12 ms |
| SMTP response, p50 / p99 | 35 / 344 ms | 12 / 78 ms |
| Delivery delay, p50 / p95 | 0.5 / 4.9 seconds | 0.4 / 0.5 seconds |
| Received to found by search, p50 / p95 | 0.8 / 6.5 seconds | 0.8 / 0.8 seconds |
| Most messages waiting for delivery | 283 | 117 |
| CPU use, average of 2 cores | 1.0 | 0.4 |
| Memory, maximum | 233 MB | 226 MB |

## What changed

| Change | Effect |
|---|---|
| Small search indexes are merged less often | In the 1,499-mailbox run on v0.21.0, merging took most of the CPU |
| The character set that a message names is used when it fits the text | The server guesses the character set only when the label is missing or cannot be right |
| Filling in missing message headers reads only the headers | The rest of the message is no longer parsed for it |

## Limits of this test

- **The new limit is not known.** The development version kept up with 50
  messages per second at about half of the CPU. Higher rates were not tested.
- **Mail without a usable character set label** costs as much as before, or
  slightly more. The test messages all had a correct label.
- **The text of the test messages** is random words, so the search indexes are
  larger than those of real mail.

## Repeating the run

The runbook is
[docs/load-testing.md](https://github.com/bongo-project/bongo/blob/main/docs/load-testing.md).
The list of 1,499 recipients was a local change and is not part of the published
test tool. The technical report is
[docs/design/load-test-results-phase63.md](https://github.com/bongo-project/bongo/blob/main/docs/design/load-test-results-phase63.md).

No other mail server was tested, so this page makes no comparison.

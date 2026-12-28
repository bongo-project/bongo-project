---
layout: doc
title: "Load test: v0.23.0"
permalink: /load-test/v0.23.0/
---

# Load test: v0.23.0

On 26 and 27 December 2026 the Bongo project ran two tests on the published
v0.23.0 release: a mail delivery target set for 1.0, and 25,000 mail clients
that connect within one minute. Both passed.

## Status of these numbers

- The delivery test ran twice, for 30 minutes each time. The main connection
  test ran once, for 15 minutes.
- The server had shared vCPUs.
- Mail and clients were tested separately. No mail clients were connected during
  the delivery test, and no mail was sent during the connection test.
- Antivirus scanning was off. Antispam was on in the delivery test.
- These are not the final figures for 1.0. The final load test runs on the last
  release before 1.0.

## Setup

| | |
|---|---|
| Server | Hetzner cx23: 2 shared vCPU, 4 GB RAM, local disk |
| Load generator | Hetzner ccx13: 2 dedicated vCPU, 8 GB RAM, on a private network |
| Delivery test | 1,500 mailboxes with 50 messages each. 8 KB messages at 50 per second to 1,499 mailboxes in turn |
| Connection test | 5,000 accounts with 5 messages each. 25,000 IMAP clients from 4 addresses, default connection limits for 2 vCPU |

## Delivery at 50 messages per second

The target is 50 messages per second, with 95% of the messages found by search
within 5 seconds and no message missing from search.

| Measure | Run 1 | Run 2 |
|---|---|---|
| Accepted / errors | 89,999 / 0 | 89,999 / 0 |
| Received to found by search, p50 / p95 | 0.4 / 1.7 seconds | 0.4 / 1.6 seconds |
| Received to found by search, maximum | 6.6 seconds | 6.6 seconds |
| Messages missing from search | 0 | 0 |
| SMTP response, p50 / p99 | 11 / 123 ms | 11 / 123 ms |
| Delivery delay, p50 / p95 | 0.2 / 0.9 seconds | 0.3 / 0.9 seconds |
| CPU use, average of 2 cores | 0.7 | 0.7 |
| Memory, maximum | 1,294 MB | 1,288 MB |

On the same kind of server, v0.17.0 delivered about 16 messages per second and
v0.19 about 27.

## 25,000 clients connecting within one minute

This is what a server meets when all mail clients reconnect after a restart. A
client that is refused waits and tries again.

| Measure | Result |
|---|---|
| Clients connected | 25,000 of 25,000 |
| Time until all were connected | About 4.5 minutes |
| Clients that timed out | 0 |
| Refused while connecting, then tried again | 178,998 |
| Refused at login, then tried again | 76,766 |
| Memory, maximum | 2.4 GB of 4 GB |

All clients stayed connected until the end of the test. In the v0.19 test, 25,000
clients spread over 20 minutes reached at most 13,675 connections, with 485,074
timeouts.

## Limits of this test

- **The maximum delivery rate is not known.** Rates above 50 messages per second
  were not tested.
- **Memory limits the number of connections.** In an earlier attempt, a second
  group of clients was started by mistake. The server ran out of memory at about
  40,000 connections.
- **Each account had five clients.** The server remembers a successful login for
  5 minutes, so 25,000 separate accounts would take longer to connect.

## Repeating the run

The runbook is
[docs/load-testing.md](https://github.com/bongo-project/bongo/blob/main/docs/load-testing.md).
The technical report is
[docs/design/load-test-results-v0.23.0.md](https://github.com/bongo-project/bongo/blob/main/docs/design/load-test-results-v0.23.0.md).

No other mail server was tested, so this page makes no comparison.

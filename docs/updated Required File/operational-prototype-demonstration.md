# Operational Prototype Demonstration

## Goal
Show reading, flow identification, per-flow limiting, and the CSV report.

## Preparation
Build with `make build VERSION=dev`. Prepare a capture with TCP and UDP traffic where at least one flow has more than 10 packets.

## Script
1. `bin/pcap-sampler --help`
2. `bin/pcap-sampler --input demo.pcap --output sampled.pcapng --report flows.csv`
3. Open `flows.csv`: show seen, saved, discarded and the summary row.
4. Open `sampled.pcapng` in Wireshark: show that no flow exceeds 10 packets.
5. Repeat with `--limit 2`.
6. Run from stdin: `bin/pcap-sampler --input - --output s.pcapng --report s.csv < demo.pcap`
7. Show an error: `--limit 0`.

## Rehearsal result (21 December 2026, Linux, synthetic capture)
20 packets in: 14 saved, 5 discarded, 1 dropped as unclassifiable. One flow of 15 packets was cut to 10 and one of 4 was kept whole.

## Feedback from review

Client Reviewed and Approved.
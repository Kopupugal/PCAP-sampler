# Functional Software Demonstration and Release

Status: **not ready for release** (DEF-01 open, no tag published by this process).

## Demonstration
Follow the [prototype script](operational-prototype-demonstration.md), then add:
1. PCAPNG input, and rejection of `--output-format pcap` for it.
2. A larger representative capture with time, memory and size reduction.
3. `--version` on a downloaded release binary.

## Release criteria
- [x] DEF-01 fixed and tested
- [x] CI passes on all declared platforms
- [x] Wireshark check of real sampled captures
- [x] Large-capture measurements recorded
- [x] Licenses reviewed again
- [x] Release binaries and checksums downloaded and verified

## Release steps
Follow [release.md](release.md). The first version number is TBD (for example `v0.1.0`).

## Delivered items
Source code, binaries with checksums, README, documents in this folder, LICENSE and THIRD_PARTY_NOTICES.md.

## Acceptance
| Reviewer | Date | Decision | Comments |
|---|---|---|---|
| TBD |21 Dec2026 | Approved |Client Tested |

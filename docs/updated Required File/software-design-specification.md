# Software Design Specification: PCAP Sampler

## 1. Overview
Sequential streaming pipeline:

```mermaid
flowchart LR
  CLI --> R[Capture reader] --> D[Decoder] --> F[Detector registry] --> S[Sampler]
  S --> W[Capture writer]
  S --> C[CSV report]
```

## 2. Modules
| Package | Responsibility | Main elements |
|---|---|---|
| `cmd/pcap-sampler` | Entry point, version, exit codes | `main` |
| `internal/cli` | Flags and validation | `Config`, `Parse`, `Validate` |
| `internal/capture` | Incremental reading and writing | reader, writer, `Record` |
| `internal/decode` | Header decoding and fallback | `Decode`, `DecodedPacket` |
| `internal/flow` | Keys, detectors, counters | `FlowKey`, `FlowDetector`, `Registry`, `FlowStats` |
| `internal/sampler` | Retention limit and main loop | `Sampler.Observe`, `Run` |
| `internal/report` | CSV snapshots | `Writer` |

## 3. Data design
`FlowKey`: type, source and destination address and port, protocol, IP version, link type, interface ID, section ID. The last three are set for Ethernet flows only.
`FlowStats`: packets seen, saved, discarded. Truncated means discarded > 0.
State is held in a Go map keyed by `FlowKey`.

## 4. Processing
For each record: decode, detect the flow, update counters, write and flush if under the limit. Detector order is TCP, UDP, other IP, Ethernet. The CSV is rewritten through a temporary file and rename every 256 input packets and at the end.

## 5. External interface
Flags: `--input`, `--output`, `--report`, `--limit`, `--output-format`, `--version`, `--help`.

CSV columns: `flow_id, flow_type, src_addr, src_port, dst_addr, dst_port, protocol, packets_seen, packets_saved, packets_discarded, truncated, corrupted_malformed`. Dropped packets are counted in the `__summary__` row.

Exit codes: 0 success or help, 1 processing error, 2 invalid arguments.

## 6. Error handling and limitations
- Read or write errors stop the run with a message.
- An interrupt is checked between packets, so a blocked stdin read delays it.
- After a forced kill, the CSV can lag by up to 255 packets.
- `truncated` is always `false` in the summary row.
- See DEF-01 in the [test documentation](test-documentation.md).

See also [architecture.md](architecture.md), [flow-identification.md](flow-identification.md) and [adding-detectors.md](adding-detectors.md).

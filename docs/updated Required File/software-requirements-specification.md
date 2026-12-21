# Software Requirements Specification: PCAP Sampler



## 1. Purpose and scope
A Go command-line tool that reduces packet captures by keeping the first N packets of each directional flow, and reports what was kept and discarded. Live capture and a graphical interface are out of scope.

## 2. Users
Network engineers, testers and analysts who need smaller captures that still cover every flow.

## 3. Functional requirements
| ID | Requirement |
|---|---|
| FR-01 | Read classic PCAP and PCAPNG files. |
| FR-02 | Read capture data from standard input (`--input -`). |
| FR-03 | Key TCP and UDP flows by IP version, protocol, addresses and ports. |
| FR-04 | Key other IP traffic by addresses and protocol number. |
| FR-05 | Key non-IP Ethernet traffic by MAC addresses, EtherType, link type, section and interface. |
| FR-06 | Treat each direction as a separate flow. |
| FR-07 | Keep the first N packets per flow (default 10, configurable, greater than 0). |
| FR-08 | Fall back to a lower layer for unclassifiable packets; drop and count them if none is valid. |
| FR-09 | Write PCAPNG by default; allow PCAP output for PCAP input; reject PCAPNG to PCAP. |
| FR-10 | Write a CSV report with seen, saved and discarded counts per flow, plus a summary row. |
| FR-11 | Reject missing arguments and input/output/report paths that conflict. |
| FR-12 | On interrupt or termination, leave a usable capture and report. |
| FR-13 | Print version and usage information. |

## 4. Non-functional requirements
| ID | Requirement |
|---|---|
| NFR-01 | Process packets one at a time; do not load the whole capture. |
| NFR-02 | Validate packet boundaries before using header fields. |
| NFR-03 | Build and test on Linux, macOS and Windows with Go 1.22 or later. |
| NFR-04 | Keep modules independently testable and detectors extensible. |
| NFR-05 | Use dependencies with licenses compatible with MIT. |

## 5. Constraints
Go and GoPacket v1.1.19. Memory grows with the number of unique flows. Some PCAPNG metadata is not preserved.

## 6. Acceptance criteria
All requirements have passing tests or a recorded check, sampled output opens in Wireshark, and counts in the CSV match the output. Numeric performance targets: **Agreed & Accepted by Client**.

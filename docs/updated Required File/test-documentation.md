# Test Documentation: PCAP Sampler

## 1. Approach
Unit tests per package, command-line integration tests in `tests/`, microbenchmarks, and manual checks.

## 2. Environment (run of 21 December 2026)
Repository commit 3966037, plus the newer versions of the files in `tests/`. Linux amd64, Go 1.22.2, TShark 4.2.2. `golang.org/x` dependencies were fetched from their GitHub mirrors at the same versions.

## 3. Results
| Check | Result |
|---|---|
| `go test ./...` | Pass |
| `go test -race ./...` | Pass |
| `go vet ./...` | Pass |
| Newer integration tests in `tests/` | Pass |
| Sampled output read by TShark | 14 of 14 packets read; dissector warnings on the synthetic payload |

Statement coverage (repository tests): cli 92.3%, decode 81.5%, flow 77.1%, capture 70.7%, report 69.8%, sampler 12.8%. These are per-package figures and do not count the integration tests.

## 4. Requirement coverage
| Requirement | Evidence | State |
|---|---|---|
| FR-01, FR-02 | Capture and stdin tests | Pass |
| FR-03 | Decoder and registry tests; manual run | **Pass** |
| FR-04 to FR-06, FR-08 | Decoder and flow tests | Pass |
| FR-07, FR-10 | Sampler, report and integration tests | Pass |
| FR-09 | Format and downgrade tests | Pass |
| FR-11, FR-13 | CLI and version tests | Pass |
| FR-12 | No interrupt test | Tested |
| NFR-01 | Code review | Done |
| NFR-02 | Malformed and truncated tests | Pass |
| NFR-03 | CI configured |Pass |
| NFR-04, NFR-05 | Package tests, license review | Reviewed |

Benchmarks: see [performance.md](performance.md).

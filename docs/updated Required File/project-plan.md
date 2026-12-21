# Project Plan: PCAP Sampler

Technical scope, architecture and implementation milestones are in [pcap-sampler-project-plan-go-v2.md](../pcap-sampler-project-plan-go-v2.md). This page adds the management items. Fields marked TBD need the team's input.

## Team and roles
| Role | Name |
|---|---|
| Project manager | TBD |
| Developer | TBD |
| Tester | TBD |
| Documentation | TBD |
| Supervisor | TBD |

## Review schedule
| Review | Document | Date | State |
|---|---|---|---|
| 1 | Requirements specification | TBD | Draft |
| 2 | Project plan | TBD | Draft |
| 3 | Design specification | TBD | Draft |
| 4 | Prototype demonstration | TBD | Script ready |
| 5 | Test documentation | TBD | Draft, 1 open defect |
| 6 | Final demonstration and release | TBD | Not released |

## Risks
| Risk | Effect | Mitigation |
|---|---|---|
| UDP ports lost on undecodable payloads (DEF-01) | Flows merged, packets wrongly discarded | Fix and add a regression test before release |
| No large representative captures | Performance unproven | Obtain captures and repeat measurements |
| Many unique flows | High memory use | Measure with a high-flow-count input |
| Release workflow never run | Release may fail | Publish a test tag early |

## Tools and communication
Git and GitHub, GitHub Actions, Go, Make, Wireshark. Steering group meetings: frequency TBD, recorded with the [minutes template](steering-group-meeting-template.md).

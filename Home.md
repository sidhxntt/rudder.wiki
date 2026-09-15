# Rudder

Welcome. This is the guided entry point for Rudder: a self-hosted deployment
control plane with a Railway-style canvas, a terminal peer, GitHub-driven
delivery, and a Kubernetes-oriented runtime model.

The documentation is deliberately candid about evidence:

- **Implemented**: source/configuration is present in this repository.
- **Verified**: a test, evidence record, or documented acceptance run supports the
  claim. Read the cited verification rather than treating the label as a blanket
  production guarantee.
- **Planned / mapped**: a future design, including AWS/Azure provider mapping;
  it is not an existing deployment.

## GitHub Wiki publication

The published [Rudder GitHub Wiki](https://github.com/sidhxntt/rudder/wiki)
is generated from this repository documentation. These Markdown files remain
the source of truth; follow [the Wiki publishing guide](https://github.com/sidhxntt/rudder/wiki/Wiki-Publishing) to
render and push updates without maintaining a second hand-edited copy.

## Start here: no prior Rudder knowledge required

1. [Overview](https://github.com/sidhxntt/rudder/wiki/Overview) — what Rudder is, the problem it addresses, its
   concepts, and the vocabulary used everywhere else.
2. [Architecture](https://github.com/sidhxntt/rudder/wiki/Architecture) — desired state, runtime adapters, source
   to release flow, security boundaries, and GCP topology.
3. [Features](https://github.com/sidhxntt/rudder/wiki/Features) — manual/automatic deployment, Railway-style UI,
   Vercel-style release URLs, CLI, Advisor, Ask Rudder, and observability.
4. [Engineering challenges](https://github.com/sidhxntt/rudder/wiki/Engineering-Challenges) — the principal problem
   in every phase, why it was difficult, how it was solved, and what remains.
5. [Technology stack](https://github.com/sidhxntt/rudder/wiki/Technology-Stack) — what each component does and why it was
   selected.
6. [Configuration](https://github.com/sidhxntt/rudder/wiki/Configuration) — local, GitHub, runtime, GKE, backup,
   CLI, and optional AI settings.
7. [GKE operations](https://github.com/sidhxntt/rudder/wiki/GKE-Operations) — preflight, provisioning boundary,
   bootstrap, verification, capacity, and recovery.
8. [Conclusion](https://github.com/sidhxntt/rudder/wiki/Conclusion) — the overall narrative, evidence boundary, and
   current product limits.
9. [Engineering implementation guide](https://github.com/sidhxntt/rudder/wiki/Engineering-Implementation-Guide) — source-level
   ownership, runtime flow, security boundary, and verification for every
   feature group.

## Project framing and setup

| Document | Use it for |
|---|---|
| Project overview | Canonical goal, data model, interfaces, non-goals, and original acceptance decisions, consolidated in this documentation set. |
| [Engineering challenges](https://github.com/sidhxntt/rudder/wiki/Engineering-Challenges) | Plain-language Phase 0–9 problems, treatments, evidence, and remaining boundaries. |
| [Configuration](https://github.com/sidhxntt/rudder/wiki/Configuration) | Local, GitHub, Advisor/OpenAI, Kind, GKE, backup, and CLI settings. |
| [GKE operations](https://github.com/sidhxntt/rudder/wiki/GKE-Operations) | GCP landing-zone preflight, Terraform boundary, bootstrap, verification, capacity, and recovery. |
| [Phase 4 evidence](https://github.com/sidhxntt/rudder/wiki/Phase-4-Evidence) | Dated controlled-beta acceptance evidence and remaining gates. |
| [Multi-cloud mapping](https://github.com/sidhxntt/rudder/wiki/Multi-Cloud) | GCP-as-reference mapping to AWS/Azure; explicitly planned, not provisioned adapters. |
| Architecture decisions | Why key alternatives such as WireGuard and direct cluster ownership were rejected; see the Phase 2–4 narratives. |
| Operational handoff | GKE operational context is consolidated in the Phase 4 and multi-cloud narratives. |

## Phases: how the platform was built

The project was intentionally divided into demoable increments. Start with the
phase sequence below, then follow the detailed narrative below.
Each phase document covers its plan, implementation design, infrastructure and
cost implications, challenges, remedies, verification evidence, and remaining
limits.

| Phase | Topic | Detailed document |
|---:|---|---|
| 0 | Baseline and project contract | [Phase 0](https://github.com/sidhxntt/rudder/wiki/Phase-0) |
| 1 | Single-host deployment | [Phase 1](https://github.com/sidhxntt/rudder/wiki/Phase-1) |
| 2 | Multi-host Docker runtime | [Phase 2](https://github.com/sidhxntt/rudder/wiki/Phase-2) |
| 3 | Kubernetes runtime on Kind | [Phase 3](https://github.com/sidhxntt/rudder/wiki/Phase-3) |
| 4 | GKE production landing zone | [Phase 4](https://github.com/sidhxntt/rudder/wiki/Phase-4) |
| 5 | Environments and PR previews | [Phase 5](https://github.com/sidhxntt/rudder/wiki/Phase-5) |
| 6 | Operations and observability | [Phase 6](https://github.com/sidhxntt/rudder/wiki/Phase-6) |
| 7 | Frontends and permanent releases | [Phase 7](https://github.com/sidhxntt/rudder/wiki/Phase-7) |
| 8 | Advisor and read-only AI assistance | [Phase 8](https://github.com/sidhxntt/rudder/wiki/Phase-8) |
| 9 | Operator CLI parity | [Phase 9](https://github.com/sidhxntt/rudder/wiki/Phase-9) |

### Evidence and verification

Each detailed phase narrative records its relevant tests, evidence, live
acceptance evidence, and operational limitations. Treat those records as
point-in-time evidence rather than a blanket production guarantee.

## Operational references

- [Phase 3 Kubernetes runtime](https://github.com/sidhxntt/rudder/wiki/Phase-3)
- [Phase 4 GKE landing zone](https://github.com/sidhxntt/rudder/wiki/Phase-4)
- [GKE operations](https://github.com/sidhxntt/rudder/wiki/GKE-Operations)
- [Phase 4 controlled-beta evidence](https://github.com/sidhxntt/rudder/wiki/Phase-4-Evidence)
- [Phase 6 operations](https://github.com/sidhxntt/rudder/wiki/Phase-6)

## Finding a specific capability

| If you want to understand… | Read… |
|---|---|
| GitHub OAuth, App access, signed webhooks, Packages, and preview environments | [Engineering challenges](https://github.com/sidhxntt/rudder/wiki/Engineering-Challenges#github-has-four-separate-jobs-in-rudder), [Features](https://github.com/sidhxntt/rudder/wiki/Features), and [Phase 5](https://github.com/sidhxntt/rudder/wiki/Phase-5) |
| The hardest problem and solution in every phase | [Engineering challenges](https://github.com/sidhxntt/rudder/wiki/Engineering-Challenges) and the linked Phase 0–9 retrospectives |
| Why the CLI is not a second control plane | [Phase 9](https://github.com/sidhxntt/rudder/wiki/Phase-9) and [architecture](https://github.com/sidhxntt/rudder/wiki/Architecture) |
| AI summary, Advisor, build diagnosis, or Ask Rudder | [Phase 8](https://github.com/sidhxntt/rudder/wiki/Phase-8) and [features](https://github.com/sidhxntt/rudder/wiki/Features) |
| Stable versus deployment-pinned URLs | [Phase 7](https://github.com/sidhxntt/rudder/wiki/Phase-7) |
| Logs, metrics, rollback, backups, and stateful workloads | [Phase 6](https://github.com/sidhxntt/rudder/wiki/Phase-6) |
| Kubernetes isolation, GKE, Workload Identity, and CloudNativePG | [Phase 3](https://github.com/sidhxntt/rudder/wiki/Phase-3), [Phase 4](https://github.com/sidhxntt/rudder/wiki/Phase-4), and [multi-cloud mapping](https://github.com/sidhxntt/rudder/wiki/Multi-Cloud) |
| Runtime, GitHub, backup, CLI, and AI configuration | [Configuration](https://github.com/sidhxntt/rudder/wiki/Configuration) |
| GKE preflight, bootstrap, verification, capacity, and recovery | [GKE operations](https://github.com/sidhxntt/rudder/wiki/GKE-Operations) and [Phase 4 evidence](https://github.com/sidhxntt/rudder/wiki/Phase-4-Evidence) |
| What transfers to AWS or Azure | [Multi-cloud mapping](https://github.com/sidhxntt/rudder/wiki/Multi-Cloud) |

## Documentation maintenance rule

When changing behavior, update the relevant phase document and this index if
navigation changes. Never turn a future design into a present-tense guarantee:
mark what is implemented, what has live evidence, and what is an intended next
step separately.

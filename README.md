# Cloud Native Systems Roadmap

A practical, systems-first roadmap for learning cloud-native engineering from virtualization foundations through Kubernetes, observability, and security hardening.

## Learning Sequence

Recommended path:

1. **Phase 1:** Virtualization and Cloud Lab Base
2. **Phase 2:** Packaging Apps and Service Communication
3. **Phase 4:** Kubernetes and Automation (Orchestration)
4. **Phase 3:** High Availability and Distributed Systems
5. **Phase 5:** Observability (Metrics, Logs, Traces)
6. **Phase 6:** Cloud Security and Platform Hardening

## Repository Layout

```text
.
├─ docs/
│  ├─ roadmap.md
│  └─ phases/
│     ├─ phase-1-virtualization.md
│     ├─ phase-2-packaging-and-communication.md
│     ├─ phase-3-high-availability.md
│     ├─ phase-4-kubernetes-and-automation.md
│     ├─ phase-5-observability.md
│     └─ phase-6-security-and-hardening.md
└─ labs/
   ├─ phase-1-virtualization/
   ├─ phase-2-packaging-and-communication/
   ├─ phase-3-high-availability/
   ├─ phase-4-kubernetes-and-automation/
   ├─ phase-5-observability/
   └─ phase-6-security-and-hardening/
```

## Capstone Goal

Build a local cloud-native platform that includes:

- Kubernetes orchestration
- Cilium networking
- CI/CD-built microservices
- Redis + Postgres data layer
- Vault + OPA internal controls
- Prometheus + Grafana observability

See `docs/roadmap.md` for the full plan and resources.

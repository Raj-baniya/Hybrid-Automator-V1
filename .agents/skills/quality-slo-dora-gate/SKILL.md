---
name: quality-slo-dora-gate
version: 1.0.0
description: Enforces ISO/IEC 25010:2023 product standards, Decimal math, and SRE SLO thresholds.
---

# Quality, SLO & DORA Gate Skill

- **ISO/IEC 25010:2023:** Zero placeholder stubs, modular 1-4 file increments, commercial-safe licenses only.
- **Precision Math:** All financial/metric arithmetic uses `Decimal` via `app.core.math_gate`.
- **SRE SLOs:** Conductor availability >= 99.9%; Runner cold boot p95 < 1.5s; undeclared egress blocked 100%; plaintext secret leakage 0%; retail checkout expiry p99 < 5 ms; IPC heartbeat kill <= 6.0s; byte-exact Undo restoration 100%.

# PRD — VeilTrace Workbench

> This file has moved. See the current product requirements in [`osint-workbench/docs/PRD.md`](osint-workbench/docs/PRD.md).

**VeilTrace (formerly Zero-Trace) — Private OSINT Workbench** — 24 August 2026 — v1.3 — Browser-only, no backend.

The canonical PRD is `docs/PRD.md`. It covers overview, problem, goals, users, architecture, privacy, full feature specs (DNS, RDAP, Certs, Wayback, Username 18, Gravatar, Dorks, Phone Intel, Image EXIF, Exposure suite, Graph & Correlate, Timeline, Reports, Mobile shell), data source transparency matrix, desktop & mobile UX, PWA, security, metrics, roadmap (v1.0 → v2), delivery, collaboration, risks, and glossary.

For legacy reference, the original OSINT Toolkit PRD described a Python FastAPI + React + Claude recon toolkit with domain/email/username/metadata modules. That scope is now fully implemented as a static browser workbench in `osint-workbench/` with `Vite + React 19 + @xyflow/react + Zustand + IndexedDB`.

# LifeGameLab Wiki

Willkommen im technischen Wiki von LifeGameLab.

## Einstieg
- [Product SoT](./Product-SoT.md)
- [Architecture SoT](./Architecture-SoT.md)
- [Repository Structure and Module Map](./Repository-Structure-and-Module-Map.md)
- [Determinism and Contracts](./Determinism-and-Contracts.md)
- [Runtime and UI](./Runtime-and-UI.md)
- [Testing and Evidence](./Testing-and-Evidence.md)
- [Playwright Debug Loop and Visual Testing](./Playwright-Debug-Loop-and-Visual-Testing.md)
- [LLM Governance and Preflight System](./LLM-Governance-and-Preflight-System.md)
- [Workflow and Contribution](./Workflow-and-Contribution.md)
- [Roadmap](./Roadmap.md)
- [Glossary](./Glossary.md)

## Projektkern
LifeGameLab ist ein deterministisches Browser-RTS mit einem Worker-First-Start.

- Ein Match beginnt mit genau einem Worker.
- Entscheidungen entstehen aus Konsequenz statt Menuefuehrung.
- Gleiche Seeds + gleiche Inputs liefern denselben Simulationsverlauf.

## Systemueberblick
```mermaid
flowchart LR
  PLAYER["Player Input"] --> UI["UI Dispatch"]
  UI --> KERNEL["Deterministic Kernel"]
  KERNEL --> CONTRACTS["Contracts + Gates"]
  CONTRACTS --> SIM["Simulation"]
  SIM --> RENDER["Renderer"]
```

## Aktueller Head (2026-03-20)
- Slice-B-MapSpec-Baseline aktiv.
- Slice-C-Minimal-UI aktiv.
- Worker-Migration weit fortgeschritten.
- Kernel-Hardening gegen nicht-serialisierbare/zyklische Inputs aktiv.

## Source of Truth
Fuer verbindliche Aussagen gelten:
- `docs/PRODUCT.md`
- `docs/ARCHITECTURE.md`
- `docs/STATUS.md`
- `src/project/contract/manifest.js`

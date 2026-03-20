# Workflow and Contribution

## Pflichtlesereihenfolge
1. `docs/WORKFLOW.md`
2. `docs/llm/ENTRY.md`
3. `docs/llm/OPERATING_PROTOCOL.md`
4. `docs/ARCHITECTURE.md`
5. `docs/STATUS.md`

## Pflichtkette vor kritischen Aenderungen
1. `llm-preflight classify`
2. `llm-preflight entry`
3. `llm-preflight ack`
4. `llm-preflight check`

## Harte Verbote
- Kein Hook-/Guard-Bypass.
- Kein `--no-verify`.
- Keine Legacy-Loeschung ohne geschlossene Removal-Gates.

## Contributor-Docs
- `CONTRIBUTING.md`
- `SECURITY.md`
- `CODE_OF_CONDUCT.md`
- `SUPPORT.md`

Source of truth: `RUNBOOK.md`, `docs/llm/*`

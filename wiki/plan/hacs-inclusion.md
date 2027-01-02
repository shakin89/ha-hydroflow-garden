---
type: plan
name: hacs-inclusion
sources:
  - hacs.json
  - .github/workflows/validate.yml
last_ingest: 2027-01-02
---

# Plan: inclusione nella lista predefinita di HACS

PR [hacs/default#14272](https://github.com/hacs/default/pull/14272). **Chiusa: unita, approvata il 2026-11-26**
(verificato il 2027-01-02).

## Revisioni

| Data | Richiesta | Correzione |
|---|---|---|
| 2026-11-17 | l'integrazione scriveva `irrigation_unlimited.yaml` | configurazione a runtime ([[design/iu-sync]]), v0.4.0 |
| 2026-11-17 | sovrascriveva una dashboard dell'utente sullo stesso URL | scrive solo la propria ([[design/dashboard]]), v0.4.0 |
| 2026-11-22 | mancava l'escape HTML nei template `button-card` | helper `esc()`, v0.4.2 |

## Lezioni

- Mai scrivere YAML nella cartella di configurazione, mai sovrascrivere oggetti dell'utente.
- Nelle PR di hacs/default non si richiede la re-review (il template dice che la PR viene chiusa) e non si
  commenta senza motivo.

## Open questions / gaps

_none_

---
type: design
name: observability
sources:
  - custom_components/hydroflow_garden/notify.py
  - custom_components/hydroflow_garden/logfile.py
  - custom_components/hydroflow_garden/diagnostics.py
  - custom_components/hydroflow_garden/runtime.py
  - custom_components/hydroflow_garden/dashboard.py
last_ingest: 2027-01-02
---

# Design: observability

## Purpose

Far sapere cosa è successo e cosa non va.

## Constraints

I destinatari delle notifiche possono identificare telefono o account: la diagnostica li oscura.

## Decisions

- `async_notify` usa entità `notify`, servizi legacy e, se richiesto, notifica persistente. Un canale che
  fallisce non blocca gli altri.
- Log in testo semplice, stesso formato dell'epoca YAML, con rotazione per dimensione. Default
  `logs/irrigation.log`, 50 MB, 3 copie; con 0 copie il file è troncato.

## Interfaces

Riga di log: `<ts> [<evento>] ctrl=<nome> [seq=…] zone=<zona> [entity=…] [duration=<n>s] [type=…]`.
Eventi: `ctrl_start`, `ctrl_finish`, `valve_on`, `valve_off`, `preflight_fail`, `preflight_cancel`, `HA RESTART`.

Repair issue: `iu_config_outdated`, `missing_cards`, `dashboard_url_taken`.

Diagnostica: versione, data e opzioni della entry, dati dei controller, `engine_running`, previsioni, valori.

Risoluzione dei problemi: [README](../../README.md#troubleshooting).

## Open questions / gaps

- La diagnostica include nomi ed entity id dei controller senza oscurarli.

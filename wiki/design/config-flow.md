---
type: design
name: config-flow
sources:
  - custom_components/hydroflow_garden/config_flow.py
  - custom_components/hydroflow_garden/const.py
  - custom_components/hydroflow_garden/__init__.py
last_ingest: 2027-01-02
---

# Design: config-flow

## Purpose

Tutta la configurazione dalla UI. Significato dei campi: [README](../../README.md#global-settings-configure).

## Constraints

- Una sola entry. Fino a 99 zone e 9 programmi per controller.
- Id controller univoco e non modificabile dopo la creazione.

## Decisions

- Opzioni globali in `entry.options` (default in `HUB_DEFAULTS`); ogni controller è un subentry `controller`.
- `_assign_ids`: un id vuoto prende il massimo esistente + 1, senza rinumerare gli altri.
- Programmi proposti: Mattina 06:00 e Sera 20:00, nella lingua di HA.

## Interfaces

- `IrrigationManagerConfigFlow` (`user`, `import`), `HubOptionsFlow`, `ControllerSubentryFlow`
  (`user`, `reconfigure`).
- Errori: `id_overflow`, `no_zones`, `no_programs`, `duplicate_id`, `already_configured`.
- Import una tantum da `configuration.yaml` (`hydroflow_garden:` con `options`, `controllers`, `values`).
  Con una entry già presente il blocco è ignorato con un warning.

## Open questions / gaps

- `_assign_ids` parte dal massimo degli id presenti: se si cancella la riga con id più alto, la riga aggiunta
  dopo riceve quello stesso id e ritrova i vecchi valori. La docstring dice che gli id non vengono riusati.
  Dedotto dal codice, da verificare.

---
type: design
name: data-model
sources:
  - custom_components/hydroflow_garden/model.py
  - custom_components/hydroflow_garden/values.py
  - custom_components/hydroflow_garden/const.py
  - custom_components/hydroflow_garden/runtime.py
last_ingest: 2027-01-02
---

# Design: data-model

## Purpose

Descrivere la topologia (controller, zone, programmi) e i valori che l'utente regola.

## Constraints

- La chiave di un valore è `eid(ctrl, *parti)` = `iu_<ctrl>_<parti>`. È object_id e unique_id dell'entità, ed è
  il nome dell'helper YAML da cui viene letto il primo valore. **Il formato non si cambia.**
- Id di zona e di programma fanno parte delle chiavi: cambiarli crea una zona o un programma nuovi.
- `WEEKDAY_CODES` e `MONTH_CODES` entrano negli object_id: non si cambiano.

## Decisions

- I valori stanno in un solo `ValueStore`, non nel restore state delle entità: lettura sincrona e un solo file.
  Il salvataggio è ritardato di 2 s (`SAVE_DELAY`).
- Ordine del primo valore: `values` dell'import YAML, helper `input_*` con lo stesso object_id, default dello spec.
- Opzioni ed enum sono codici neutri (`fixed`, `rain`, ...). Le etichette italiane precedenti alla 0.3 sono
  convertite al caricamento con `LEGACY_OPTIONS`.
- L'ordine dei controller è il campo `order`, assegnato alla creazione: gli indici `c<N>` di IU non si spostano
  per rinomine.

## Interfaces

- `Controller`: `id`, `name`, `iu_controller_id`, `entity_id` (pompa), `max_zone_duration`, `zones`, `programs`,
  `fill_switches`, `fill_lead_minutes`, `fill_duration_minutes`, `availability_entity`,
  `preflight_timeout_minutes`.
- `Zone`: `id`, `name`, `entity_id`, `si_sensor`. `Program`: `id`, `name`, `default_time`.
- `controller_specs(ctrl)` produce tutti i `ValueSpec` di un controller. `preflight*` esiste solo con
  `availability_entity`, `fill_*` solo con `fill_switches`.
- `HUB_SPECS`: `iu_si_adjust_lead_minutes`, `iu_dashboard_theme`, `iu_dashboard_mode`.
- `suspend_reason_key(ctrl)`: valore extra, mostrato da un sensore.

Default rilevanti: `system_enabled` spento; `adjust_rain`, `logging`, `notifications`, `preflight` accesi; zona
abilitata solo nel programma 1; giorni lun, mer, ven; mesi da aprile a settembre; durata 10 min (0–60);
cicli eco 2 (1–5); soak 600 s (−600…3600); test 30 s (5–300).

`ZoneUsage` tiene per zona i secondi di apertura di oggi, ieri e due giorni fa, divisi alla mezzanotte e
conservati tra i riavvii.

## Open questions / gaps

- Rimuovere zone o programmi lascia le chiavi nel file `.values`: il codice letto non le cancella.

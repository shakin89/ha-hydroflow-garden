---
type: design
name: entities
sources:
  - custom_components/hydroflow_garden/entity.py
  - custom_components/hydroflow_garden/sensor.py
  - custom_components/hydroflow_garden/button.py
  - custom_components/hydroflow_garden/binary_sensor.py
  - custom_components/hydroflow_garden/services.py
  - custom_components/hydroflow_garden/services.yaml
last_ingest: 2027-01-02
---

# Design: entities

## Purpose

Entità e azioni pubbliche. La tabella per l'utente è nel [README](../../README.md#entities).

## Constraints

- `entity_id = <piattaforma>.<chiave>`, `unique_id = chiave` (vedi [[design/data-model]]).
- I sensori di zona prendono l'object_id dai **nomi** di controller e zona (`zone_sensor_object_id`): rinominare
  l'uno o l'altra crea sensori nuovi. I suffissi sono in italiano in tutte le lingue.

## Decisions

- `ValueEntity` è una vista su `ValueStore`. Un device per controller più il device hub.
- Gli switch non di schedulazione sono in categoria *config*.
- Il pulsante di test fa `manual_run` zona per zona: sul controller non fa nulla senza sequenze attive.

## Interfaces

- Sensori per controller: `suspend_reason` (enum `none`, `rain`, `device_offline`).
- Sensori per zona: `Programmato` (secondi, con attributi Smart Irrigation), `Oggi`, `Ieri`, `2gg fa` (ore).
- Hub: `sensor.precipitazioni_oggi`, `sensor.probabilita_pioggia_oggi` (solo con entità weather, aggiornati ogni
  30 minuti), `binary_sensor.iu_sta_piovendo`, `button.iu_regenerate_dashboard`.
- Azioni: `hydroflow_garden.regenerate_dashboard`; `hydroflow_garden.get_iu_config` (`yaml`, `in_sync`);
  `hydroflow_garden.rain_skip` (`force`; richiede engine acceso; restituisce `skipped`, `forecast`).

## Open questions / gaps

- La docstring di `CC/select.py` cita un "dashboard status tab" che tra i `ValueSpec` non c'è.

---
type: design
name: engine
sources:
  - custom_components/hydroflow_garden/engine.py
  - custom_components/hydroflow_garden/planning.py
  - custom_components/hydroflow_garden/runtime.py
  - custom_components/hydroflow_garden/const.py
  - docs/CONTEXT.md
last_ingest: 2027-01-02
---

# Design: engine

## Purpose

Le azioni attorno a ogni irrigazione: riempimento cisterna, preflight, durate Smart Irrigation, reset dei
bucket, skip pioggia, log e notifiche.

## Constraints

- `Engine` esiste solo con engine acceso. La chiusura a tempo del riempimento (`_watch_fill`) sta nel runtime e
  vale anche a engine spento.
- Il dispositivo delle valvole può essere offline mentre IU conta comunque il tempo.

## Decisions

- **Timer ancorati a IU**: partenza = il più vicino `sequence_status[].start` delle sequenze `P<N> ...`; il timer
  scatta a `partenza − anticipo`. Ripianificati a ogni cambio del controller, al cambio degli anticipi e ogni
  15 minuti. Ogni occorrenza scatta una volta sola. Anticipo ≤ 0 disattiva l'azione.
- **Riempimento**: salta se il primo switch non è `off`, se il dispositivo è offline (con notifica) o se la
  durata è 0. La durata parte dall'ultimo cambio dello switch, quindi sopravvive al reload (testato) e al riavvio (da verificare).
- **Cosa può essere un fill switch**: non per forza la pompa o l'elettrovalvola di riempimento. Vale anche il
  trasformatore 24 VAC che alimenta un'elettrovalvola comandata da galleggiante: alimentato, la cisterna può
  riempirsi. È una scelta voluta, non un residuo di migrazione.
- **Preflight**, tre difese (1 e 2 solo con lo switch `preflight` acceso, 3 sempre):
  1. a `partenza − timeout` aspetta il dispositivo per `max(timeout − 1, 1)` minuti, poi sospende IU per la
     durata prevista più `PREFLIGHT_SUSPEND_MARGIN` (600 s), motivo `device_offline`;
  2. a `irrigation_unlimited_start` con dispositivo offline annulla l'irrigazione, anche manuale;
  3. il bucket si azzera solo con dispositivo online alla fine.
- **Smart Irrigation**: prima del programma chiama `update_weather` e `calculate`, divide i secondi del sensore
  per i cicli eco e li mette in `rt.si_override`. In più, al minuto 10 di ogni ora chiama `calculate` se nessun
  controller sta irrigando.
- **Reset bucket**: `set_bucket` solo per zone con pianificato > 0 ed erogato ≥ 90% (`SI_RESET_RATIO`).
  Un'irrigazione annullata non azzera.
- **Pioggia**: all'ora di controllo, se probabilità **e** mm raggiungono le soglie, sospende i controller attivi
  per le ore configurate. Con `adjust_rain`, un'irrigazione schedulata che parte mentre piove è annullata; le
  manuali no.
- **Motivo di sospensione**: torna `none` quando IU toglie la sospensione.
- Notifiche di guasto e di skip ignorano lo switch `notifications`. L'avviso "piove ora" lo rispetta.

## Interfaces

- Eventi IU ascoltati: `irrigation_unlimited_start`, `_finish`, `_cancel`, `_valve_on`, `_valve_off`.
- Servizi chiamati: `homeassistant.turn_on`, `irrigation_unlimited.suspend` / `cancel`,
  `smart_irrigation.update_weather` / `calculate` / `set_bucket`, `weather.get_forecasts`.
- Funzioni pure: `suspend_seconds`, `si_zones_of_program`, `parse_seconds`, `si_adjust_seconds`,
  `zones_to_reset`.

## Open questions / gaps

- `rain_skip` con `force: true` non fa nulla se la previsione non è disponibile o nessun controller è attivo. Il
  README dice che sospende comunque.
- `si_adjust_seconds` restituisce 0 se il sensore SI è assente o non numerico, e quello 0 va a IU come durata.
  Effetto su IU da verificare.
- `si_override` sta solo in memoria e non viene svuotato dopo l'irrigazione: il valore resta fino al calcolo
  successivo o a un reload.
- `suspend_seconds` somma il soak una volta per ciclo, cioè uno più degli intervalli tra i cicli. La stima è
  per eccesso con soak positivo.

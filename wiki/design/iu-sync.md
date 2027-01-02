---
type: design
name: iu-sync
sources:
  - custom_components/hydroflow_garden/iu_config.py
  - custom_components/hydroflow_garden/runtime.py
  - docs/CONTEXT.md
  - tests/test_iu_config_parity.py
last_ingest: 2027-01-02
---

# Design: iu-sync

## Purpose

Far eseguire a IU la configurazione scelta nella UI senza scrivere file.

## Constraints

- L'utente incolla una volta la struttura YAML nel file incluso da `irrigation_unlimited:`.
- IU dimentica `load_schedule` a riavvio e reload.
- Vedi [[research/irrigation-unlimited]].

## Decisions

- **Struttura statica** (`build_structure`): ogni programma ha `min(7, 2^zone − 1)` sequenze (slot: 1, 3, poi 7 da tre zone in su), ciascuna
  con tutte le zone, durata segnaposto `00:01:00` e una schedulazione disabilitata.
- **Una sequenza per insieme di zone**: per ogni giorno si calcola l'insieme di zone che irrigano; i giorni con
  lo stesso insieme vanno nella stessa sequenza. Così un giorno non compare in due sequenze che partirebbero
  in parallelo.
- **Slot fissi**: il programma N usa `sequence_id` da `(N-1)*passo+1`, con passo = `max(zone, slot)`. `schedule_id` = `hf_<ctrl>_s<slot>`.
- **Digest**: `structure_digest` (16 cifre esadecimali di SHA-256) sta sotto `user:` e IU lo espone come
  attributo `user_hydroflow_structure`. Se differisce, il controller non riceve chiamate e compaiono repair issue
  `iu_config_outdated` e notifica persistente. Cambiano il digest nomi, entità, durata massima, zone, programmi,
  `repeat` e `delay` (eco), non orari, giorni, mesi o durate.
- **Eco**: la durata impostata è il totale, divisa tra i cicli; `delay` è il soak in secondi.
- **Invio differenziale**: `_pushed` ricorda le chiamate fatte per controller; si azzera a reload di IU, comparsa
  o scomparsa del controller, cambio di digest.
- Ogni slot viene abilitato, riattivato e ripulito dagli adjustment, perché IU ripristina lo stato precedente.

## Interfaces

`sync_calls(get, ctrl, overrides)` restituisce `{chiave: (servizio, dati)}`:

| Chiave | Azione IU |
|---|---|
| `("controller",)` | `enable` / `disable` |
| `("zone_adjustments",)` | `adjust_time` con `reset` |
| `("sequence", slot)` | `enable` |
| `("sequence_resume", slot)` | `suspend` con `reset` |
| `("sequence_adjust", slot)` | `adjust_time` con `reset` |
| `("schedule", slot)` | `load_schedule` |
| `("zones_on", slot)`, `("zones_off", slot)` | `enable` / `disable` delle zone di sequenza |
| `("duration", slot, zona)` | `adjust_time` con `actual` |

`overrides` è `{(programma, zona): secondi per ciclo}` di Smart Irrigation.
`build_config` / `build_controller` descrivono la configurazione effettiva; `dump` produce lo YAML con `HEADER`.
I test di parità controllano che struttura più chiamate equivalga alla configurazione effettiva.

Gli insiemi di zone di una settimana non possono superare gli slot, quindi nessun giorno viene scartato
(`test_no_weekday_is_dropped`).

## Storia: giorni non irrigati (corretto il 2027-01-02, non ancora rilasciato)

Fino alla 0.4.3 c'era uno slot per zona. Con 2–6 zone gli insiemi in più venivano scartati con un solo warning
nel log: 2 zone, zona 1 lun e ven, zona 2 mer e ven, e il venerdì non irrigava. La correzione cambia il digest
dei controller con 2–6 zone: va reincollato il file e ricaricato IU, altrimenti non partono agli orari previsti.
Con 1 zona o con 7 e più il digest è identico a prima (confrontato per 1–12 zone).

`test_parity_random` si discosta apposta dal generatore di riferimento, per `sequence_id` e sequenze extra,
quando le zone sono meno di 7.

## Open questions / gaps

- Correzione non ancora provata su un IU reale.

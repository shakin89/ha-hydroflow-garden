---
type: research
name: irrigation-unlimited
sources:
  - docs/CONTEXT.md
  - custom_components/hydroflow_garden/iu_config.py
  - custom_components/hydroflow_garden/engine.py
  - custom_components/hydroflow_garden/runtime.py
last_ingest: 2027-01-02
---

# Research: comportamenti di Irrigation Unlimited

Fatti su cui il codice si basa. Salvo l'osservazione datata qui sotto, non hanno una data di misura: sono
**da verificare** a ogni nuova versione di IU. `docs/CONTEXT.md` dice che le chiamate di sync sono state controllate su un IU reale,
senza data né versione.

| Fatto | Conseguenza nel codice |
|---|---|
| Le entità `c<N>_m`, `c<N>_z<M>`, `c<N>_s<M>` sono numerate per **posizione** nello YAML | ordine fisso dei controller; mai derivare `_s<M>` dallo slot ([[design/data-model]]) |
| `load_schedule` si perde a riavvio e reload | reinvio completo ([[design/iu-sync]]) |
| `load_schedule` prende la prima corrispondenza | `schedule_id` univoco tra i controller |
| Enabled, suspended e adjustment di una sequenza vengono ripristinati dall'ultimo stato | ogni invio completo li azzera |
| Un adjustment di zona è ignorato in una sequenza che ne ha uno proprio | le durate stanno sulle zone di sequenza |
| Due sequenze con stesso giorno e ora partono in parallelo | un giorno in una sola sequenza |
| `delay` è in secondi; negativo sovrappone i cicli | `eco_soak` in secondi |
| Le chiavi `user:` diventano attributi `user_<chiave>` | digest della struttura |
| `start` e `finish` portano `data.zones`; `data.zone` c'è solo su `valve_on` / `valve_off` | `_no_zone` distingue i messaggi di controller |
| `data.schedule.index` è presente nelle irrigazioni schedulate | la pioggia non annulla le manuali |
| Con dispositivo offline IU conta comunque e riporta erogato = pianificato | preflight e controllo online prima del reset ([[design/engine]]) |
| `manual_run` sul controller non fa nulla senza sequenze attive | test zona per zona |

## Osservato

- 2026-11-18, IU reale (0.4.0-beta.7): sequenze rimaste disabilitate perché IU ne ripristina lo stato
  dall'ultima entità; il primo programma non entrava nella timeline. Da qui l'`enable` di ogni slot a ogni invio
  completo.

## Richieste upstream

IU non permette di cambiare `repeat` e `delay` a runtime, per questo l'eco richiede di reincollare il file. Issue upstream #166 e
#171, aperte al 2027-01-02.

## Open questions / gaps

- Versione di IU verificata: non registrata.
- Nessuna prova misurata su hardware è registrata.

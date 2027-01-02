---
type: design
name: architecture
sources:
  - custom_components/hydroflow_garden/__init__.py
  - custom_components/hydroflow_garden/runtime.py
  - custom_components/hydroflow_garden/manifest.json
last_ingest: 2027-01-02
---

# Design: architecture

## Purpose

Lo strato tra Smart Irrigation (quanta acqua) e Irrigation Unlimited, IU (quando si aprono le valvole).
Sostituisce uno script Python che generava pacchetti YAML.

## Constraints

- Una sola config entry (`single_config_entry`), un subentry per controller.
- `iot_class: calculated`: nessun polling di dispositivi.
- Nessun `requirements`. IU, Smart Irrigation, weather, lovelace e frontend sono solo `after_dependencies`.
- L'integrazione non scrive mai il file di IU (vedi [[design/iu-sync]]).
- Home Assistant minimo `2025.9.0` (`hacs.json`).

## Decisions

- **Engine spento di default** (`engine_enabled: false`): nessuna sincronizzazione delle schedulazioni verso IU
  e nessuna automazione di `Engine`. Restano attivi entità, dashboard, controllo del file IU, chiusura a tempo
  del riempimento (`_watch_fill`, che chiama `turn_off`), lettura delle previsioni ogni 30 minuti, `ZoneUsage`,
  osservazione dei controller IU e pulsante di test (`manual_run`). Permette di installare accanto ai pacchetti
  YAML da sostituire.
- **Moduli puri** senza import di Home Assistant: `model.py`, `iu_config.py`, `planning.py`, `palettes.py`.

## Interfaces

| Modulo (`CC/`) | Ruolo |
|---|---|
| `__init__.py` | setup, azioni, schema dell'import YAML, unload |
| `runtime.py` | `IrrigationRuntime` (stato condiviso, sync IU, riempimento, previsioni), `ZoneUsage` |
| `engine.py` | `Engine`: timer ed eventi, solo con engine acceso |
| `planning.py` | decisioni pure dell'engine |
| `iu_config.py` | configurazione IU: struttura statica e chiamate |
| `model.py` | `Controller`, `Zone`, `Program`, `ValueSpec`, chiavi |
| `values.py` | `ValueStore` |
| `entity.py` e piattaforme | `binary_sensor`, `button`, `number`, `select`, `sensor`, `switch`, `time` |
| `config_flow.py` | opzioni globali e controller |
| `dashboard.py`, `palettes.py`, `dashboard_templates/` | dashboard |
| `i18n.py`, `texts/`, `translations/` | lingue |
| `notify.py`, `logfile.py`, `diagnostics.py` | notifiche, log, diagnostica |

**Setup** (`async_setup_entry`): rimozione del vecchio button `iu_write_config`, caricamento di `ValueStore`,
testi nella lingua di HA, `IrrigationRuntime`, piattaforme, `rt.async_start()`, `Engine` se acceso, dashboard.
Ogni modifica della entry la ricarica; anche un cambio della lingua di HA.

**Flusso di un valore**: entità o card → `ValueStore.set` → listener → (se `ValueSpec.schedule` ed engine acceso)
debounce di `IU_SYNC_DEBOUNCE` = 5 s → `async_sync_iu` → azioni di IU.

**File persistenti** (storage di HA, prefisso `hydroflow_garden.<entry_id>`): `.values`, `.usage`, `.dashboard`.

## Open questions / gaps

- `docs/CONTEXT.md` ("The engine switch") dice che a engine spento non si scrive nulla a IU e non girano timer
  o gestori; il README dice che nulla viene inviato a IU. Il codice fa le eccezioni elencate sopra.

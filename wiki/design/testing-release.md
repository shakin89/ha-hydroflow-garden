---
type: design
name: testing-release
sources:
  - tests
  - requirements_test.txt
  - pyproject.toml
  - .github/workflows/validate.yml
  - custom_components/hydroflow_garden/manifest.json
  - hacs.json
last_ingest: 2027-01-02
---

# Design: testing-release

## Purpose

Come si verifica e si pubblica l'integrazione.

## Constraints

- La CI usa Python 3.14.
- `habluetooth` è fissato alla versione installata dalla release di HA usata dai test: si aggiornano insieme.

## Decisions

- HACS considera corrente l'ultima release **stabile**: una pre-release non basta per far valutare una
  correzione.
- `tests/reference/ref_generator.py` è la copia letterale del vecchio generatore. **Non si modifica**: fissa il
  comportamento di `iu_config`.

## Interfaces

```
pip install -r requirements_test.txt
pytest -q
```

In locale, senza venv nel repo:

```
uv run --no-project --python 3.14 --with-requirements requirements_test.txt python -m pytest -q -p no:cacheprovider
```

Con Python 3.13 si installa un HA più vecchio (2026.2.x) e tre test di `tests/test_init.py` falliscono senza
colpa del codice (osservato 2026-11-17).

CI (`validate.yml`): hassfest, validazione HACS, pytest. Gira a push, pull request, ogni lunedì alle 04:00 UTC
e a mano.

| File | Copre |
|---|---|
| `test_init.py` | setup, entità, sync IU, eventi, dashboard |
| `test_engine_branches.py` | rami dell'engine |
| `test_iu_config_parity.py` | parità con il generatore, struttura più chiamate |
| `test_config_flow.py` | flussi di configurazione e import |
| `test_setup_edges.py` | azioni, `ValueStore`, casi limite della dashboard |
| `test_runtime_usage.py` | helper del runtime, `ZoneUsage` |
| `test_small_modules.py` | log, notifiche, planning, button, number |
| `test_translations.py` | file generati e lingue |
| `test_dashboard_escape.py` | escape HTML nei template |
| `test_diagnostics.py` | oscuramento |

La versione è in `CC/manifest.json` (`0.4.3` al commit `d660ef9`). La release stabile `v0.4.3` è del
2026-12-31. Il repo è nella lista predefinita di HACS ([[plan/hacs-inclusion]]).

## Regole di collaborazione

- Prima di aprire una PR: mostrare titolo, testo, messaggio di commit e diff, e aspettare l'approvazione. Prima cercare issue e PR upstream aperte, per argomento.

## Open questions / gaps

- La storia ha `chore: 0.5.0` seguito da `chore: 0.4.3`, senza spiegazione nei messaggi.
- Nel clone locale manca il tag `v0.4.3`, che su GitHub c'è.
- Il README indica ancora l'installazione come repository personalizzato.

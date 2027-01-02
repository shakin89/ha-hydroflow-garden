---
type: design
name: dashboard
sources:
  - custom_components/hydroflow_garden/dashboard.py
  - custom_components/hydroflow_garden/palettes.py
  - custom_components/hydroflow_garden/dashboard_templates
  - docs/CONTEXT.md
last_ingest: 2027-01-02
---

# Design: dashboard

## Purpose

Generare una dashboard storage pronta all'uso, riscritta quando cambia la configurazione.

## Constraints

- Richiede `button-card`. La card del grafico è facoltativa.
- La collezione delle dashboard di Lovelace è privata.
- `button-card` interpreta come HTML ciò che torna un template JS: i nomi dell'utente vanno sempre sottoposti a
  escape (`tests/test_dashboard_escape.py`).

## Decisions

- Registrazione propria: `LovelaceStorage` più pannello. Non compare in Impostazioni → Dashboard.
- Si scrive solo la dashboard con id `hydroflow_garden_<url>`. Se l'URL è di un'altra: repair issue
  `dashboard_url_taken`, e errore se richiesta da pulsante o azione.
- Salvataggio solo se il digest cambia, salvo rigenerazione forzata. Le modifiche a mano durano fino alla
  rigenerazione successiva.
- Card del grafico per preferenza: `apexcharts-card`, tvcsantos/echarts-card, maciejparol/ha-echarts-card.
  Risorse illeggibili → apexcharts. Nessuna → niente grafico.
- Temi `system`, `salvia`, `laguna`, `terracotta`; modi `auto`, `light`, `dark`. I colori passano come variabili
  CSS `--hf-*`. Lo sfondo delle viste è statico, quindi cambiare tema o modo rigenera.
- I template inline nelle card annidate sono valutati dalla card madre: le entità vanno nel suo
  `triggers_update`.

## Interfaces

- `render_dashboard` (pura, da eseguire in executor), `async_generate_dashboard`, `chart_card_for`.
- Quattro viste per controller: `irrigazione-<id>` (Today) e le sottoviste `-programmi`, `-zone`,
  `-impostazioni`.
- Template: `view_today`, `view_programs`, `view_zones`, `view_settings`, `button_templates`, `_macros`.

## Open questions / gaps

- I template referenziano le entità IU con id convenzionali (`binary_sensor.irrigation_unlimited_c<N>_...`),
  mentre il runtime le cerca per unique_id (`iu_entity`). Con entità IU rinominate la dashboard non le troverebbe.
  Da verificare.
- `button_templates.yaml.j2` non è descritto nel dettaglio in questa wiki.

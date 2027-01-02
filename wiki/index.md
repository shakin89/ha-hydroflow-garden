# HydroFlow Garden — wiki

Integrazione Home Assistant (`hydroflow_garden`) che pianifica
[Irrigation Unlimited](https://github.com/rgc99/irrigation_unlimited) dalla UI e vi collega
[Smart Irrigation](https://github.com/jeroenterheerdt/HAsmartirrigation). Non parla con l'hardware.

Regole: [SCHEMA](SCHEMA.md). Log: [changelog](changelog.md).

## Design

- [[design/architecture]] — moduli, setup, flusso dei dati
- [[design/data-model]] — topologia, chiavi, archivio dei valori, migrazione
- [[design/iu-sync]] — struttura YAML, digest, slot, chiamate a IU
- [[design/engine]] — timer, riempimento, preflight, Smart Irrigation, pioggia, eventi
- [[design/entities]] — entità, azioni
- [[design/config-flow]] — opzioni globali, controller, import YAML
- [[design/dashboard]] — generazione, viste, temi
- [[design/i18n]] — traduzioni
- [[design/observability]] — notifiche, log eventi, diagnostica, repair issue
- [[design/testing-release]] — test, CI, versioni

## Research

- [[research/irrigation-unlimited]] — comportamenti di IU da cui dipende il codice

## Plan / stato lavori

- [[plan/hacs-inclusion]] — inclusione nella lista HACS (chiuso)

## Documenti utente

- [README](../README.md) · [README italiano](../README.it.md)
- [Note di progetto](../docs/CONTEXT.md) · [in italiano](../docs/CONTEXT.it.md)

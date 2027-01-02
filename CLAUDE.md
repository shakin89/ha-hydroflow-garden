# Wiki

Questo repo ha una wiki in `wiki/` (pattern LLM-wiki di Karpathy). Le regole sono in `wiki/SCHEMA.md`: leggilo prima di scrivere o modificare pagine.

- **Query**: prima di rispondere a domande sul progetto, cerca in `wiki/` (parti da `wiki/index.md`). Passa ai sorgenti solo se la wiki è incompleta.
- **Ingest**: dopo modifiche a `custom_components/`, `scripts/`, `tests/` o `.github/workflows/`, aggiorna le pagine interessate, `last_ingest` e `wiki/changelog.md`.
- **Pagine nuove**: se una risposta è non banale e riutilizzabile, salvala come pagina e linkala da `wiki/index.md`.
- Ogni pagina termina con `## Open questions / gaps` (se vuota: `_none_`).
- Il repo è pubblico. Mai incollare segreti o dati di un'installazione reale (token, destinatari di notifica, host, entity id) nella wiki.

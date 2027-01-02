# Wiki Schema

Pattern: Karpathy LLM-wiki (https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

## Layers

- **Raw sources** (autorevoli; la wiki non li modifica): `custom_components/hydroflow_garden/`, `tests/`, `scripts/`,
  `.github/workflows/`, `hacs.json`, `README.md` / `README.it.md`, `docs/CONTEXT.md` / `docs/CONTEXT.it.md`.
  Fuori da questo repo: [Irrigation Unlimited](https://github.com/rgc99/irrigation_unlimited),
  [Smart Irrigation](https://github.com/jeroenterheerdt/HAsmartirrigation),
  [button-card](https://github.com/custom-cards/button-card).
- **Wiki** (sintesi mantenuta dall'LLM): questo albero `wiki/`.
- **Schema** (regole): questo file + `wiki/index.md`.

`docs/CONTEXT.md` resta la fonte delle decisioni di progetto. La wiki le riassume e rimanda a quel file.
In caso di contrasto tra documenti e codice vale il codice, e il contrasto va annotato nella pagina.

## Tree

```
wiki/
  SCHEMA.md        # questo file
  index.md         # punto di ingresso + link
  changelog.md     # log degli ingest
  design/<x>.md    # progetto del componente, decisioni, interfacce
  research/<x>.md  # rilievi su Irrigation Unlimited e hardware, limiti, prove misurate
  plan/<x>.md      # piani di implementazione per fasi, con criteri di uscita (anche lo stato di lavori aperti o chiusi)
```

## Page template (design e research)

```markdown
---
type: design        # oppure research, plan
name: <nome>
sources:
  - <percorso nel repo>
last_ingest: YYYY-MM-DD
---

# Design: <nome>

## Purpose
## Constraints
## Decisions
## Interfaces
## Open questions / gaps
```

Le pagine `research` e `plan` possono usare sezioni diverse; frontmatter e `Open questions / gaps` restano.

## Conventions

- Cross-ref: `[[design/iu-sync]]`. Link markdown relativo ok.
- Percorsi relativi alla radice del repo. `CC/` sta per `custom_components/hydroflow_garden/`.
- Date ISO `YYYY-MM-DD`. Italiano o inglese, come la sorgente.
- Il repo è pubblico. Mai incollare token, password, destinatari di notifica, nomi host, indirizzi o entity id
  presi da un'installazione reale. Gli esempi usano nomi inventati.
- Distingui sempre **misurato** (con data) da **stimato** da **da verificare**.
- Ogni pagina (tranne SCHEMA, index, changelog) finisce con `## Open questions / gaps` (se vuota: `_none_`).

## Operations

### Ingest
Dopo modifiche a `custom_components/`, `scripts/`, `tests/` o alla CI: aggiorna le pagine interessate e
`last_ingest`, poi aggiungi una riga in `changelog.md`: `YYYY-MM-DD <sha|wip> — pagine — nota`.

### Query
Cerca prima in `wiki/` (parti da `index.md`), poi nei sorgenti.

### Lint
Percorsi, simboli e link citati esistono ancora; ogni pagina ha `Open questions / gaps`; nessuna pagina orfana.

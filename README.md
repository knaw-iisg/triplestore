# triplestore

A [QLever](https://github.com/ad-freiburg/qlever) SPARQL store loading the
output of all eight IISG ETL pipelines, each into its own named graph, to
verify (and let you query) how they interlink:

| Graph | From |
|---|---|
| `https://iisg.amsterdam/graph/biblio` | [biblio-etl](https://github.com/knaw-iisg/biblio-etl) |
| `https://iisg.amsterdam/graph/findingaid` | [archive-etl](https://github.com/knaw-iisg/archive-etl) |
| `https://iisg.amsterdam/graph/iiif` | [iisg-iiif](https://github.com/knaw-iisg/iisg-iiif) |
| `https://iisg.amsterdam/graph/authority` | [authorities-etl](https://github.com/knaw-iisg/authorities-etl) |
| `https://iisg.amsterdam/graph/dataverse` | [dataverse-etl](https://github.com/knaw-iisg/dataverse-etl) |
| `https://iisg.amsterdam/graph/orcid` | [orcid-etl](https://github.com/knaw-iisg/orcid-etl) |
| `https://iisg.amsterdam/graph/events` | [events-etl](https://github.com/knaw-iisg/events-etl) |
| `https://iisg.amsterdam/graph/identity` | [identity-etl](https://github.com/knaw-iisg/identity-etl) |

**Why named graphs, not one merged graph:** keeps provenance (which pipeline
asserted what) while still letting any query union across them with
`GRAPH ?g { ... }` or by naming specific graphs. See `queries/` for examples,
including the actual interlink verification queries run during development.

## Public instance

This store is also deployed publicly: **https://sparql.zijdeman.nl** (raw
SPARQL endpoint), browsable via
[iisg-kb-viewer](https://github.com/knaw-iisg/iisg-kb-viewer) at
**https://kb.zijdeman.nl**, or via QLever's own query UI at
**https://kg.zijdeman.nl**. Full deployment walkthrough and all config
(Caddy, systemd, firewall) are in [`deploy/`](deploy/) -- reproducible from
a fresh VPS by following [`deploy/README.md`](deploy/README.md) top to
bottom.

## Setup

This repo holds only the **settings** (`Qleverfile`) and **tracked queries**
(`queries/`) -- not the ~3GB of source data or the built index, both
gitignored. `sources/` needs to be populated with hardlinks (same filesystem,
so this costs no extra disk) to each pipeline repo's own `derived/` output
before indexing:

```bash
mkdir -p sources
ln ../biblio-etl/derived/biblio.nt sources/biblio.nt
ln ../archive-etl/derived/findingaid.nt sources/findingaid.nt
ln ../iisg-iiif/data/iiif.nt sources/iiif.nt
ln ../authorities-etl/derived/authorities.nt sources/authorities.nt
```

`dataverse-etl`, `events-etl`, `orcid-etl` and `identity-etl` are the
exceptions -- each only writes Turtle itself (no N-Triples option of its
own), and `orcid-etl`/`identity-etl`'s curation data is also
personally-identifying (real colleagues' employment/works/funding data;
the identifier crosswalk's `identities.yaml`) and deliberately never lives
inside either repo at all. Rather than hardlinking raw Turtle, run all four
through [iisg-kg-etl](https://github.com/knaw-iisg/iisg-kg-etl)'s
`run_pipelines.py`, which converts each to N-Triples right after (via that
pipeline's own venv's already-installed `rdflib`) so every file in
`sources/` ends up in the same format:

```bash
python3 ../iisg-kg-etl/run_pipelines.py --pipelines-root .. --output-dir sources \
  --only dataverse,events,orcid,identity
```

Then, with Docker and the `qlever` CLI (`pip install -r requirements.txt`):

```bash
qlever index   # ~1 minute for the full ~24.5M-triple corpus
qlever start   # serves on http://localhost:7878 (see [server] PORT in Qleverfile)
qlever stop
```

## Querying

```bash
curl http://localhost:7878 --data-urlencode "query=$(cat queries/graph_counts.rq)" -H "Accept: text/csv"
```

Or `qlever ui` for an interactive, autocompleting query editor at
http://localhost:7876/default -- its config (`Qleverfile-ui.yml`, tracked
in git like `Qleverfile`) points `baseUrl` at `http://localhost:7878`
deliberately: that value is read by the UI's own browser-side JavaScript,
not resolved inside a container, so it needs to be reachable from whatever
machine's browser is looking at the page -- `localhost` is the portable
choice for "the same machine that's running the containers", which is the
only setup this repo assumes. (An earlier version of this file had the
*indexing* machine's own hostname baked in instead, which happened to
still resolve for its author via their own `/etc/hosts` but breaks for
anyone else -- verified by loading the page in a real browser and running
a query end-to-end before fixing it.)

## Tweaking settings

Everything's in `Qleverfile` -- port, memory limits, cache size, which files
load into which graph. Re-run `qlever index` after changing `[index]`
settings, or just `qlever stop && qlever start` for `[server]` settings.

## Archives come from archive-etl only

Archival collections used to be loaded twice: archive-marc-etl's flat MARC
record into `graph/archive` and archive-etl's EAD hierarchy into
`graph/findingaid`, both on the same `collection:<id>` IRI. archive-etl
now carries every collection-level fact archive-marc-etl added (see its
README), so archive-marc-etl was retired and `graph/archive` no longer exists.
That also removes the duplicate languages (lexvo ISO 639-3 *and* LoC
ISO 639-2), access texts and dataset memberships the shared IRI collected.
The `archive` numbers and `collection_interlink_check.rq` below are kept
as history of the two-pipeline setup; that query no longer exists.

## Interlink verification results (2026-09-28 full harvest, post-fix)

Graph sizes: biblio 18,353,945 · findingaid 4,483,744 · authority 2,506,569 ·
dataverse 306,293 · archive 146,603 (25.8M unique triples total).

- **588,435** distinct `person:`/`organization:`/`place:`/`topic:`/`period:`/
  `form:`/`title:`/`event:` IRIs have data in *both* the `authority` graph
  and at least one of biblio/archive/findingaid's graphs -- confirming
  authorities-etl actually populates the names/`sameAs` that the other three
  pipelines mint but leave bare (`queries/interlink_check.rq`).
- **5,536** `collection:<id>` IRIs have data in *both* archive-marc-etl's graph
  and archive-etl's graph (`queries/collection_interlink_check.rq`) --
  archive-marc-etl's flat MARC record and archive-etl's full EAD component
  hierarchy for the same archive, deliberately sharing one IRI. Spot-checked
  on `collection:ARCH00018` (30 triples from archive-marc-etl, 46 from
  archive-etl, same subject).

## A real bug this setup caught

Loading the *actual full-harvest output* (not just small fixture samples)
surfaced a bug neither biblio-etl's nor archive-marc-etl's own test suites
caught: `GRAPH ?g { ?s a ?type }` on the archive graph returned only one
result (`dataset:archive a sdo:Dataset`) -- every archive record was
missing its own `rdf:type` entirely (and the collection-interlink count
above was 0, not 5,536, until this was fixed -- that query specifically
needs both graphs' `rdf:type`, so it's a clean before/after signal). Root
cause and fix: see biblio-etl/archive-marc-etl commit history (`text_content()`
in `context.py`) -- MARC's `<leader>` element has no XML attributes, so it
collapses to a plain string via `xmltodict` rather than `{"$text": ...}`,
and both repos' *own test fixtures* (inherited pre-converted, not produced
by their own `harvest.py`) happened to always use the dict shape, masking
it. Lesson: fixture-only testing can't catch a fixture that doesn't match
what the real pipeline actually produces -- querying the real, merged,
full-scale output is what caught it. Both repos were re-harvested in full
after the fix; the numbers above are post-fix.

A second one, caught while building [iisg-kb-viewer](https://github.com/knaw-iisg/iisg-kb-viewer):
biblio-etl, archive-marc-etl, archive-etl and authorities-etl all minted
`sdo:` as `http://schema.org/`; dataverse-etl (and now orcid-etl) use
`https://schema.org/`. [SCHEMA-AP-NDE requires the latter](https://docs.nde.nl/schema-profile/)
("publishers MUST use the `https://schema.org/` namespace for newly
published datasets"), so the four were the non-compliant ones, not the
outliers. Fixed in all four (biblio-etl#9, archive-marc-etl#8,
archive-etl#6, authorities-etl#3) and in `queries/*.rq` here; the
existing `derived/*.nt` for all four were fixed in place (a plain
`<http://schema.org/` -> `<https://schema.org/` rewrite, not a re-harvest
-- the namespace string was the only thing that changed) rather than
re-run from scratch. The interlink numbers above are unchanged by this,
confirming the rewrite was a pure relabeling with no semantic effect --
but the fix does mean a merged query no longer needs to treat both
schemes as equivalent to find everything.

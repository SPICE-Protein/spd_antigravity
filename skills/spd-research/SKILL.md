---
name: spd-research
description: >-
  Conduct biological and protein evidence research in the SPICE Protein Database
  (SPD): locate sequences, trace mutation lineages, inspect predicted folds and
  biophysical assessments, audit wet-lab validations and provenance, traverse
  multi-hop biological knowledge graphs, and resolve upstream catalogs. Use when
  investigating proteins, genes, enzymes, pathways, structures, or experimental
  evidence in SPD.
---

# SPD Research Workflow

SPICE Protein Database (SPD) is a universal biological catalog and evidence
ledger. An SPD investigation is an evidence-first research loop: locate the
relevant biological entities, trace sequence/mutation/structure context,
separate computational predictions from wet-lab validations, and fill local gaps
via federated upstream resolution.

Read `references/graph_query.md` before writing a multi-hop `spd_query` call so
you use valid edge names, `select` projections, `limit` placement, and tier
budgets (`anonymous` depth 2 / budget 20, `standard` depth 3 / budget 40,
`unlimited` depth 10 / budget 2000).

## 1. Choose the Right Entry Point

Match the starting tool to the clue you have:

- **Name, EC number, pathway, or biological concept**: Start with `spd_search`
  (or `spd_list` when browsing a single catalog type).
- **Amino-acid or FASTA sequence (including unannotated variants)**: Start with
  `spd_sequence_search` for minimizer-based similarity matching.
- **Known `spd:…` public ID or 4-character PDB ID**: Call `spd_entity` (or
  `spd_get_pdb_entry` for `pdb-entry`), or jump directly into `spd_query` if
  you need children in the same round trip.

## 2. Drill Down Into Sequence, Mutation & Structure Context

Once you have a target `protein`, `sequence`, or `fold`, inspect its analytical
tabs with `spd_entity_part` rather than stopping at the summary record:

- **Sequence & evolutionary context (`sequence`)**: Pull `annotations`,
  `lineage`, `tree`, `mutationMap`, `mutationEffects`, `stabilityDomain`,
  `structures`, and `structureCandidates` to compare wild-type vs. variants.
- **Computational structure & biophysics (`fold`)**: Pull `assessment`,
  `mdVerifications`, `pocketAnalyses`, `stabilityScans`, `comparisons`,
  `interactions`, `observedStructures`, and `history`. If inspecting artifacts,
  check `artifactsMissing` for unresolved IDs.

## 3. Audit Evidence Grades & Provenance

Never treat an *in silico* prediction as experimentally confirmed:

- **Separate prediction from validation**: Predicted `fold` records always
  carry `verificationLevel: "unverified"` as computational submissions; their
  `validationStatus` is derived live from linked `validation` records.
- **Verify experimental support**: Inspect linked `validations` and pull
  `reviews`, `measurements`, `screeningEvents`, `revisions`, and `decisions`
  via `spd_entity_part`.
- **Check provenance & literature**: Use `spd_provenance` and `spd_literature`
  (or `relations` edges) to verify record snapshots, source attribution, and
  cross-catalog identity crosswalks.

## 4. Traverse the Knowledge Graph

- **Structured multi-hop fan-out (`spd_query`)**: Expand known hierarchies in
  one call (for example, `gene -> proteins -> sequences -> folds -> validations`
  or `pathway <-> reactions`). Always use `select` to trim payloads and `limit`
  on the parent node owning a list edge. Remember `relations`, `assessment`,
  `reviews`, and `screeningEvents` are value edges—read their IDs and start a
  follow-up `roots` query if you need the far-side nodes.
- **Exploratory graph discovery (`spd_relations_*`)**:
  - `spd_relations`: Inspect 1-hop typed edges (`catalyzes`, `variant_of`,
    `ligand_of`, `participates_in`, `encoded_by`, etc.).
  - `spd_relations_subgraph` (depth 1–3): Map the local neighborhood around a
    protein, enzyme, pathway, or reagent.
  - `spd_relations_path` (up to 4 hops): Discover mechanistic or catalog
    connections between two entities.

## 5. Federated Resolution on Local Miss

When SPD does not yet hold a record:

1. Check `spd_external_sources` and query upstream via `spd_external_resolve`
   or `spd_external_search` (UniProt, PDB, NCBI, Cellosaurus, PubChem, Rhea,
   Reactome, Plant Reactome, BRENDA, iGEM).
2. Import into SPD via `spd_external_import` (or pass an external `root` with
   `source` in `spd_query` within tier import caps: 2 anonymous / 5 standard / 25
   unlimited) and continue analysis from the canonical `spd:…` record.

## 6. Synthesize Findings by Evidence Tier

Structure your final research answer into four clear layers, citing `spd:…`
IDs or external accessions on every claim:

1. **Wet-lab & curated evidence**: Validations, measurements, experimental
   structures, and curated catalog links.
2. **Computational predictions & biophysical metrics**: Fold models,
   environments, `assessment` / MD / pocket scores, explicitly flagged as
   `unverified` when no wet-lab validation is linked.
3. **Upstream federated context**: External records resolved during the query.
4. **Evidence gaps**: Missing validations, unresolved artifacts, or unlinked
   assays that remain open.

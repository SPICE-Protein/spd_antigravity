# SPICE Protein Database (SPD)

A universal synthetic biology database and evidence ledger for Antigravity,
connecting directly to the public SPD MCP server (`https://d-mcp.spicebio.top/mcp`).

## What SPD Holds

SPD natively stores and versions biological records, computation metadata, and
experimental evidence:

- **Proteins & Sequences**: Curated and community proteins, immutable sequences,
  mutation lineages/trees, annotations, and minimizer-based sequence similarity
  search.
- **Structures & Predicted Folds**: Experimental PDB entries alongside
  predicted folds linked to their computation environment, model identity,
  artifacts, MD verifications, and live wet-lab validation status.
- **Synthetic Biology & Catalogs**: Genes, gene regions, enzymes, restriction
  enzymes, BioBricks, vectors, reagents, strains, cell lines, reactions, and
  pathways.
- **Evidence & Provenance**: Wet-lab validations, measurements, peer reviews,
  literature references, provenance snapshots, and cross-catalog identity
  crosswalks.
- **Federated Upstream Resolution**: When a record is not yet in SPD, walk the
  upstream ladder across UniProt, PDB, NCBI, Cellosaurus, PubChem, Rhea,
  Reactome, Plant Reactome, BRENDA, and iGEM.

## Included Components

- **MCP Server (`spd`)**: 19 orthogonal tools covering catalog search, sequence
  similarity search, entity/sub-resource reads, Graph DSL (`spd_query`),
  relation subgraphs/shortest paths, provenance, and external federation.
- **Skill (`/spd-research`)**: Guides agents through local-first lookup,
  multi-hop evidence traversal, and federated fallback.

## Authentication & Tiers

- **Zero-config public reads**: Works immediately after installation without
  any API key (`anonymous` tier: `spd_query` depth `2`, budget `20`, up to `2`
  upstream imports per query).
- **Optional API Token (`standard` / `unlimited`)**: To unlock deeper graph
  traversals and higher import quotas, sign in at
  [https://d.spicebio.top/me](https://d.spicebio.top/me) and mint a Universal
  API Token (`spd_...`):
  - **`standard` (self-issued at `/me`)**: `spd_query` depth `3`, budget `40`,
    up to `5` upstream imports per query.
  - **`unlimited` (granted)**: `spd_query` depth `10`, budget `2000`, up to
    `25` upstream imports per query.

To use your token with SPD MCP, pass `Authorization: Bearer spd_…` in your
local MCP client header configuration (for example, in `mcp_config.json`):

```json
{
  "mcpServers": {
    "spd": {
      "url": "[https://d-mcp.spicebio.top/mcp](https://d-mcp.spicebio.top/mcp)",
      "headers": {
        "Authorization": "Bearer spd_your_token_here"
      }
    }
  }
}
```

## Example Prompts

- *"Search SPD for GFP sequences, predicted folds, and wet-lab validation evidence."*
- *"Find proteins in SPD matching this amino-acid sequence and trace their mutation lineage."*
- *"Explore the relation subgraph around `spd:protein:…` and check its literature references."*

# April 2026

## Thursday 2nd

### Interactive governance graph (PV)

First landing of the Cardano governance knowledge graph: PR #1, type filters with focus-mode
re-layout (#2), README with sourcing disclaimer (#3), the LLM prompt used to generate the
graph (#4), and treasury-budgeting + per-parameter threshold exceptions (#5).

## Friday 3rd

### Data-driven architecture + tutorials (PV)

Full-text search across nodes and edges, individual CIP nodes with inline tutorial links,
hovered-node detail panel during tutorials, and the move to a fully data-driven app via
`config.json`. Started the data-only refactor: this repo now consumes the graph-browser
bundle as a Nix flake input rather than re-implementing the viewer (#10).

## Sunday 5th

### Multi-view knowledge maps (PV)

Restructured from a single governance graph into a **multi-view knowledge maps** app —
multiple curated views over a shared dataset, picked from the UI. CI replaced inline
validation/build with the graph-browser actions, so the build is identical to upstream.
Smart-contract nodes got enriched with external links and tour depths got bumped.

## Wednesday 8th

### TTL-only + SPARQL catalog (PV)

Migrated to **turtle-only** with a SPARQL query catalog (#18) — JSON view files retired,
TTL is the source of truth. Bumped graph-browser to pick up the prompt builder, panel tabs
and layout improvements (#19).

## Thursday 9th

### Cardano domain ontology + new CIPs (PV)

Three landings: Cardano domain ontology built on W3C vocabularies (#22), six new CIPs
(CIP-30/69/85/88/119/381) (#20), then alignment of those CIPs with the domain ontology
plus matching SPARQL queries and tours (#27). Deprecated JSON forms removed — RDF is the
sole source (#28). Ontology namespaces published, served as ontology-aware RDF (#30).

## Friday 10th

### Predicate hygiene + external links (PV)

Loader switched to `graphSources` for all RDF, the Cardano-ontology namespace got
published via `vocab-publish-action`, vocabulary files dropped from `graphSources` (they
go through ontology import now). Edge predicates migrated to standard predicates
(`foaf:page`, `dcterms:description`); duplicate edge predicates and `gbedge:` leftovers
removed; `owl:equivalentProperty` mappings dropped. Every node enriched with external
resource links.

## Wednesday 22nd

### Hydra ecosystem + Budget 2026 first cut (PV)

Expanded the Hydra section with 15 nodes and 24 edges, added lifecycle sequencing and
Aiken edges, and shipped two guided Hydra tours. Bumped graph-browser to the
`graphSources` (singular) variant. First Cardano Budget 2026 work: the proposals as
composed graphs, a Budget-2026 SPARQL view, and a `star` shape for proposal-kind nodes.

## Thursday 23rd

### Budget 2026 ontology pass (PV)

Split `graph.ttl` by topic and promoted a shared instance layer. Added the Budget Proposal
ontology (classes + properties), canonical Budget-2026 anchors, full ontology coverage on
each existing proposal, three new SPARQL views for the Budget ontology, four guided tours
for the cycle, and extensive external links. CI and the flake input pinned to
graph-browser v1.0.0.

## Wednesday 29th

### Sources sidebar + IO Consensus / Leios (PV)

Bumped graph-browser to the Composed-graphs UI build. Labelled every `graphSource` for the
sidebar. Added a SKOS taxonomy for Budget Proposal classification, tagged the three
existing proposals with workstream + status, and scaffolded the IO 9-proposal slate plus a
Critical Integrations Budget. Foundational ecosystem orgs moved to `cardano.ttl`.
`io-consensus-leios` got full ontology coverage and a deep-dive tour, plus four
prerequisite milestones for Leios mainnet activation. CI temporarily inline-builds
graph-browser at PR #86 to surface the Solo-mode preview, with a follow-up bump to the
locked-row UI.

## Thursday 30th

### IO Consensus / Leios + graph-browser v1.1.0 (PV)

- Merged [Pilot: enrich io-consensus-leios with full ontology + deep-dive tour #50][50]
- Pinned to graph-browser v1.1.0 — Solo mode + background sources land in the consumer.

[18]: https://github.com/lambdasistemi/cardano-knowledge-maps/pull/18
[19]: https://github.com/lambdasistemi/cardano-knowledge-maps/pull/19
[20]: https://github.com/lambdasistemi/cardano-knowledge-maps/pull/20
[22]: https://github.com/lambdasistemi/cardano-knowledge-maps/pull/22
[27]: https://github.com/lambdasistemi/cardano-knowledge-maps/pull/27
[28]: https://github.com/lambdasistemi/cardano-knowledge-maps/pull/28
[30]: https://github.com/lambdasistemi/cardano-knowledge-maps/pull/30
[50]: https://github.com/lambdasistemi/cardano-knowledge-maps/pull/50

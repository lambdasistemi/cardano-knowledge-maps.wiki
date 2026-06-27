# Logbook — May 2026

> **Week of May 4** — A maintenance week focused on CI: knowledge-maps was migrated to
> the shared static preview action, aligning it with the wider monorepo pipeline standard.
> No vocabulary work this week — the pipeline is clean and ready for the next feature sprint.

## Tuesday 5th

### CI (PV)

- Merged [Use shared static preview action #52][52]

> **Week of May 18** — The `transactions.ttl` vocabulary was bootstrapped from scratch
> over three days: four Phase A slices (core class/property declarations, Conway body
> coverage, witness-set semantics, and `cardano:decodeError`) all landed by Thursday,
> along with the EYE OWL 2 RL reasoner for smoke validation. This is the semantic
> foundation the graph browser's transaction queries will sit on.

## Monday 19th

### transactions.ttl vocabulary — Phase A bootstrap (PV)

- Merged [vocab(053): publish transactions.ttl extending cardano: namespace #54][54]

Built out the `transactions.ttl` Phase A vocabulary: class/property declarations, a
`cardano:LeafType` ConceptScheme with SKOS role-class concepts, OWL 2 RL reasoning axioms
(`hasKey`, `inverseOf`), and a gate that validates every `graphSources` entry via
`rdflib`. Added an EYE reasoner via Nix for OWL 2 RL smoke harness.

## Wednesday 20th

### transactions.ttl Phase A.1 (PV)

- Opened [feat(vocab): Phase A.1 — load-bearing tx-semantic predicates #55][55]

## Thursday 21st

### transactions.ttl Phase A.1–A.4 (PV)

- Merged [feat(vocab): Phase A.1 — load-bearing tx-semantic predicates #55][55]
- Merged [feat(vocab): Phase A.2 — Conway body coverage + drift cleanup #56][56]
- Merged [feat(vocab): Phase A.3 — witness-set seaboard #57][57]
- Merged [feat(vocab): Phase A.4 — cardano:decodeError predicate #59][59]

> **Week of May 25** — A deliberate pivot: the `transactions.ttl` vocabulary built last
> week is being extracted into `cardano-ledger-rdf`, the dedicated vocabulary repo.
> Knowledge-maps will consume it as a dependency rather than owning it, keeping semantic
> authorship and graph browsing concerns cleanly separated.

## Wednesday 27th

### Remove transactions.ttl (PV)

- Opened [Remove transactions.ttl — moved to cardano-ledger-rdf #61][61]

[52]: https://github.com/lambdasistemi/cardano-knowledge-maps/pull/52
[54]: https://github.com/lambdasistemi/cardano-knowledge-maps/pull/54
[55]: https://github.com/lambdasistemi/cardano-knowledge-maps/pull/55
[56]: https://github.com/lambdasistemi/cardano-knowledge-maps/pull/56
[57]: https://github.com/lambdasistemi/cardano-knowledge-maps/pull/57
[59]: https://github.com/lambdasistemi/cardano-knowledge-maps/pull/59
[61]: https://github.com/lambdasistemi/cardano-knowledge-maps/pull/61

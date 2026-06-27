# Logbook — May 2026

## Tuesday 5th

### CI (PV)

- Merged [Use shared static preview action #52][52]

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

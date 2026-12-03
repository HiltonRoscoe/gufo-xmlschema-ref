# gUFO-XSD Component Designators

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/xsdref#`. Turtle prefix `xsdref`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary. Glossary generation, content-model automata, and infoset lowering are not part of the harness. Add them here only when this specification needs them.


The tracked edition is W3C XML Schema Definition Language (XSD): Component Designators, W3C Candidate Recommendation 19 January 2010. It is not a W3C Recommendation. The pinned copy is `references/CR-xmlschema-ref-20100119.html`. The gate re-extracts each `.html`, `.htm`, `.xhtml`, `.xml`, and `.txt` file there and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`. `gufo-harness-html` is already a test dependency. A PDF edition adds `com.hiltonroscoe.gufo:gufo-harness-pdf` and is not part of that comparison.


```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. A phase passes only when all of them pass. Sibling checkouts `../gufo-markup`, `../gufo-rfc3986-uri`, `../gufo-rfc3987-iri`, and `../gufo-xpointer` supply the markup, URI, IRI, and XPointer imports.

Definitions in the Turtle are original wording. `xsdref:specQuote` is declared and unused.

Event-B reads the same Candidate Recommendation. The closure document for a term declared in the designator module is `https://hiltonroscoe.com/ns/gufo/xsdref#designators`, which imports the spine, and through it gUFO, markup, the URI ontology, the IRI ontology, and the XPointer pointer module. Structures, datatypes, the information set, UTF-8, and the LEIRI Note are not imported. Markup, RFC 3986, RFC 3987, and XPointer already have their readings on main and are not restated. Camille text under `eventb/path-interpretation/` is the source. The registry is `eventb/designator-eventb-coverage.ttl`. It imports the Event-B coverage vocabulary and does not import the designator module. One development discharges a before and an after: path interpretation ends identified or failed, and a path that references a missing component does not succeed. The source sequences, the positional count, the canonical-path construction, the identity-constraint union, and the base-type set stay recorded because the checker rejects `+` or `∪`.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.


```
references/                    pinned edition (PDF files are gitignored)
ontology/foundational.ttl      Spine. Imports gUFO, markup, the URI ontology, the IRI ontology, and the XPointer pointer module. No domain class
ontology/foundational-abox.ttl Spine examples. Empty of domain individuals
ontology/designators.ttl       Designators, paths, steps, and conformance
ontology/designators-abox.ttl  Purchase-order example
ontology/alignment.ttl         alignsWith the schema component and the simple type definition without importing those ontologies, and aligns with iri:IRI, which the spine imports
ontology/citations.ttl         Citation record. Not a reasoned module
ontology/clauses.ttl           leaf manifest
ontology/coverage.ttl          one Coverage- entry per leaf
ontology/extracted-manifest.txt  re-extraction of references/, absent until an edition is pinned
ontology/provisions.tsv        requirement rows from that extraction
cq/                            competency-question catalogs the gate executes
docs/clause-map.md             clause to phase map, written before any class
eventb/                        Camille development and the Event-B coverage registry
tests are under src/test/java
skills/ontology-inconsistency-triage/
ci/gate.ps1
```

Write the clause map before adding a class. Generation declares no domain class. Do not fill the empty spine with a `gufo:Kind` of `gufo:Object`. For each construct that also exists in another ontology, record import, subclass, alignment, citation, or a shared third ontology in the module comment before the axiom. Modules of this specification import one another. Do not add classes to another specification's namespace.

Each later phase is one module, one A-box, one catalog, and one gate test. A normative production is encoded, or recorded with a rationale that names an expressivity limit.

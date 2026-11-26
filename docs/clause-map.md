# Clause-to-phase map

W3C XML Schema Definition Language (XSD): Component Designators, W3C Candidate Recommendation 19 January 2010. Pinned copy: `references/CR-xmlschema-ref-20100119.html`. This stalled Candidate Recommendation is the tracked edition. It is not a W3C Recommendation. Extractor section ids are stolen by definition anchors (`NT-Predicate`, `key-equal-scd`, and others). Clause numbers below are the specification's own numbers. `ontology/extracted-manifest.txt` is the extractor output.

The reference rows are decided here, before any class.

## Reference decisions

| Document | Cited edition | Modeled edition | Test and row |
| --- | --- | --- | --- |
| XSD 1.1 Part 1: Structures | XML Schema Definition Language (XSD) 1.1 Part 1: Structures, World Wide Web Consortium, 20 June 2008. The dated entry is the Working Draft at `http://www.w3.org/TR/2008/WD-xmlschema11-1-20080620/`. The latest-version link does not make the strings match. The text also keeps the XML Schema 1.0 component model. | W3C XML Schema Definition Language (XSD) 1.1 Part 1: Structures, W3C Recommendation 5 April 2012, at `https://hiltonroscoe.com/ns/gufo/xsdstr#` (`gufo-xsd11-structures` `8382c64c0db3ab3e34429a59ae107d6497d73014`) | T2. Not the same edition and not the same date. The spine does not import that ontology. No schema component class is redeclared. `xsdref:DesignatedComponent` aligns with `xsdstr:SchemaComponent` and is not a subclass. This owner axiom is false of an element declaration a path designates: `xsdstr:SchemaComponent` is an abstract individual, and `xsdstr:ElementDeclaration` is a `gufo:Type`, and a type is not an individual. Section 4.5.1 lists an element declaration as a schema component a path designates. |
| XSD 1.0 Part 1: Structures | XML Schema Part 1: Structures (Second Edition), World Wide Web Consortium, 28 October 2004 | the same 5 April 2012 structures ontology | T2. A different edition. Not an import. Not a subclass. No element, attribute, type, particle, wildcard, or annotation class is declared here. |
| XSD 1.1 Part 2: Datatypes | XML Schema Definition Language (XSD) 1.1 Part 2: Datatypes, World Wide Web Consortium, 20 June 2008 | W3C XML Schema Definition Language (XSD) 1.1 Part 2: Datatypes, W3C Recommendation 5 April 2012, at `https://hiltonroscoe.com/ns/gufo/xsddt#` | T2. Not an import. Section 4.5.1 designates the simple type definition. `xsdref:DesignatedSimpleTypeDefinition` aligns with `xsddt:SimpleTypeDefinition` and is not a subclass. The cited edition is the Working Draft of 20 June 2008. The modeled edition is the Recommendation of 5 April 2012. That edition difference is an `rdfs:comment` on the alignment triple. `xsddt:SimpleTypeDefinition` is not redeclared. |
| XSD 1.0 Part 2: Datatypes | XML Schema Part 2: Datatypes Second Edition, World Wide Web Consortium, 28 October 2004 | the same 5 April 2012 datatypes ontology | T2. Not an import. Facet classes are not redeclared. The facet axis is an axis token, not a facet. |
| XPointer Framework and the xmlns() scheme | XPointer Framework, 25 March 2003, and XPointer xmlns() Scheme, 25 March 2003 | the same two Recommendations, with the element() scheme, in `https://hiltonroscoe.com/ns/gufo/xptr#` (`gufo-xpointer` `1073b8a760382ef722357b39f0cddc75e27d2780`) | T5 narrowing. No owner axiom of `xptr:Scheme`, `xptr:PointerPart`, `xptr:SchemeBasedPointer`, or `xptr:XmlnsPointerPart` is false. The spine imports `https://hiltonroscoe.com/ns/gufo/xptr#pointer`. `xsdref:XscdScheme` subclasses `xptr:Scheme`. `xsdref:RelativeSchemaComponentDesignator` subclasses `xptr:SchemeBasedPointer`. `xsdref:XscdPointerPart` subclasses `xptr:PointerPart`. `xptr:XmlnsPointerPart` is reused and not redeclared. |
| RFC 3986 | Uniform Resource Identifier (URI): Generic Syntax, Internet Society, January 2005 | RFC 3986, STD 66, January 2005, at `https://hiltonroscoe.com/ns/gufo/uri#` (`gufo-rfc3986-uri` `e6c81c5180e49a55c62c22b25b7f448e4aabeb1f`) | T5 for the canonical designator. The URI repertoire axiom is false of a non-canonical designator: a URI is limited to US-ASCII. `xsdref:SchemaDesignator` and `xsdref:AbsoluteSchemaComponentDesignator` do not subclass `uri:URI`. `xsdref:CanonicalSchemaComponentDesignator` subclasses `uri:URI` directly, because that axiom holds of the form section 3.2 maps to a URI. `xsdref:SchemaDesignatorBeyondUsAscii` and `xsdref:AbsoluteSchemaComponentDesignatorBeyondUsAscii` are disjoint with `uri:URI`. The spine still imports the URI ontology. No second URI class is declared. |
| RFC 3987 | Internationalized Resource Identifiers (IRIs), The Internet Society, January 2005 | RFC 3987, January 2005, at `https://hiltonroscoe.com/ns/gufo/iri#` (`gufo-rfc3987-iri` `c67d666232c91486a105a09925b79866298dc233`) | The bibliographic title and RFC 3987, January 2005 are the same document and the same date, the way the URI row treats its bibliographic title and RFC 3986, STD 66, January 2005. The spine imports that ontology. Production 4 is an IRI reference that admits a relative reference. `iri:IRI` matches the IRI grammar, which requires a scheme, so `xsdref:SchemaDesignator` and `xsdref:AbsoluteSchemaComponentDesignator` align with `iri:IRI` and are not subclasses of it. The false `uri:URI` repertoire axiom, that a URI is limited to US-ASCII, stays an `rdfs:comment` on those alignment triples. The imported ontology already states `uri:URI` rdfs:subClassOf `iri:IRI`. The canonical class does not restate that superclass. The character mapping is not an OWL function. No IRI class is declared here. |
| LEIRI | Legacy extended IRIs for XML resource identification, World Wide Web Consortium, 3 November 2008, a W3C Note | none | T4. No ontology. The LEIRI-to-IRI step is not an OWL function. |
| XML Information Set | section 4.3.2 names the in-scope namespaces property and gives no dated edition | XML Information Set (Second Edition), 4 February 2004 | T2. The strings do not match. Not an import. No information item is declared. Namespace bindings of a designator are `xptr:XmlnsPointerPart`. |
| XML Schema Part 0: Primer | Second Edition, 28 October 2004, non-normative | none | T4. Citation. The primer example is not a second schema language. |
| DOM Level 3 Core | 7 April 2004, non-normative | none | T4. Citation. |

The reasoned spine imports `http://purl.org/nemo/gufo#`, `https://hiltonroscoe.com/ns/gufo/markup#`, `https://hiltonroscoe.com/ns/gufo/uri#`, `https://hiltonroscoe.com/ns/gufo/iri#`, and `https://hiltonroscoe.com/ns/gufo/xptr#pointer`. It does not import `https://hiltonroscoe.com/ns/gufo/xsdstr#`, `https://hiltonroscoe.com/ns/gufo/xsddt#`, `https://hiltonroscoe.com/ns/gufo/coverage#`, or `https://hiltonroscoe.com/ns/gufo/citation#`.

## Phases

| Phase | Module | What it holds |
| --- | --- | --- |
| P1 | `ontology/foundational.ttl` | Spine. The five imports above. No domain class. |
| P2 | `ontology/designators.ttl` | The designator language: designators, paths, steps, axes, name tests, the designated component, canonical syntax, conformance, and a run. |
| P2 | `ontology/alignment.ttl` | `markup:alignsWith` from `xsdref:DesignatedComponent` to `xsdstr:SchemaComponent`, from `xsdref:DesignatedSimpleTypeDefinition` to `xsddt:SimpleTypeDefinition`, and from `xsdref:SchemaDesignator` and `xsdref:AbsoluteSchemaComponentDesignator` to `iri:IRI`. Each false owner axiom, and the datatypes edition difference, is an `rdfs:comment` on the alignment triple. None of those targets is a superclass. This module does not import the structures ontology or the datatypes ontology. The spine imports the IRI ontology. |
| — | `ontology/citations.ttl` | Citation record. Imports `https://hiltonroscoe.com/ns/gufo/citation#`. Not a reasoned module. |

## Leaves

Normative productions in 3.1 and 4.2.2 are leaves `prod-1` through `prod-50`. Each one names the class or the axis individual that encodes it. `prod-4` is `xsdref:SchemaDesignator`, aligned with `iri:IRI` because that production is an IRI reference that admits a relative reference, and `iri:IRI` matches the IRI grammar, which requires a scheme. `prod-6` uses `xptr:XmlnsPointerPart`.

| Clause | Leaf | Status | Term or rationale |
| --- | --- | --- | --- |
| status | yes | encoded | `CandidateRecommendationPublication`. A Candidate Recommendation is not a `markup:Recommendation`. |
| 1 | yes | encoded | `ComponentDesignatorLanguage`, `DesignatedComponent`. |
| 2.1 | yes | encoded | `CanonicalSchemaComponentDesignator`, `SchemaDesignator`. Only the canonical form subclasses `uri:URI`. |
| 2.2 | yes | encoded | `ComponentDesignatorLanguage`. |
| 3 | yes | encoded | `SchemaDesignator`, `AbsoluteSchemaComponentDesignator`, `RelativeSchemaComponentDesignator`. The one assembly convention the text declines to choose is not a class. A designator outside the US-ASCII repertoire is disjoint with `uri:URI`. The schema designator and the absolute designator align with `iri:IRI` and are not subclasses of it. |
| 3.1 | yes | encoded | Productions 1–7. |
| 3.2 | yes | encoded | `CanonicalSchemaComponentDesignator`, a direct subclass of `uri:URI`. The character mapping is not an OWL function. |
| 3.3 | yes | encoded | `DesignatorEquality`. A relator mediates endurants, and a designator is an abstract individual, so this equality is not a relator. |
| 4 | yes | encoded | `SchemaComponentPath`. |
| 4.1 | yes | encoded | `DefaultArc`. The walk through the component graph is not an OWL function. That graph is not imported. |
| 4.2.1 | yes | encoded | `BuiltInAxis`, `ComponentKindName`. Built-in axes are in no namespace. Kind names use `http://www.w3.org/2009/xmlschema-ref`. |
| 4.2.2 | yes | encoded | Productions 8–24. |
| 4.2.3 | yes | encoded | `poTypePath`. |
| 4.3 | yes | encoded | `Step`, `PathInterpretation`. Circularity of the component graph is not an OWL function. |
| 4.3.1 | yes | encoded | `IncompleteSchemaComponentPath`. |
| 4.3.2 | yes | encoded | `xptr:XmlnsPointerPart`. No information item is declared. |
| 4.4 | yes | encoded | `Axis`. |
| 4.4.1–4.4.26 | yes | encoded | One built-in axis individual each. |
| 4.4.27 | yes | encoded | `ImplicitAxis`. The elided-component axis has no step syntax, so it is not a `Step`. |
| 4.5 | yes | recorded | Accessor results are a total order over component properties. OWL 2 DL does not state that order. The properties belong to the cited component models, which are not imported. |
| 4.5.1 | yes | encoded | `ComponentKindName`, `DesignatedSimpleTypeDefinition`. Kind names are not schema-component classes. The simple type definition aligns with `xsddt:SimpleTypeDefinition` and is not a subclass of it. |
| 4.5.2–4.5.9 | yes | recorded | Each table is a per-kind walk of the component graph. OWL 2 DL cannot state that walk. The owner `https://hiltonroscoe.com/ns/gufo/xsdstr#` models the Recommendation of 5 April 2012, not the Working Draft of 20 June 2008 or the Second Edition of 28 October 2004. |
| 4.6 | yes | recorded | Canonical construction walks that graph and treats two particles as the same when an implementation reports them as the same. OWL 2 DL cannot state that report. The same owner and the same two cited editions apply. |
| 4.6.1 | yes | encoded | `CanonicalSchemaComponentPath`, `CanonicalStep`. Forbidding `particle` and `attributeUse` except as the last step is an order constraint OWL 2 DL does not state. |
| 4.7 | yes | encoded | `PathEquality`. Path equality is not component identity. It is an abstract individual, not a relator, because a path is not an endurant. |
| 5.1 | yes | encoded | `HostPathSpecification` and the seven obligations. |
| 5.2 | yes | encoded | `DesignatorConformance`, `XscdProcessor`. Identifying a component is the run, not the processor. |
| 5.3 | yes | encoded | `ExtensionAxis`, `ExtensionAccessor`. |
| 6.1–6.3 | yes | encoded | `poPurchaseOrderType`. |
| A | yes | recorded | The property appendix retabulates the unimported component graph. Same expressivity limit and same owner as 4.5.2. |
| B | yes | encoded | The built-in axis individuals. |
| C | yes | encoded | The classes whose terms the glossary collects. |
| D.1 | yes | recorded | Bibliographic individuals in `ontology/citations.ttl`. The structures and datatypes owners are the editions this module does not import. |
| D.2 | yes | recorded | The Primer and DOM Level 3 Core have no ontology here. |

## gUFO shapes

| Construct | Particular | Stereotype |
| --- | --- | --- |
| Language, designator, path, step, axis, name test, kind name, obligation | abstract individual | `AbstractIndividualType` |
| `CandidateRecommendationPublication` | object, via `markup:NormativePublication` | `SubKind`. Disjoint with `markup:Recommendation`. |
| `XscdProcessor` | object | `Kind` of `gufo:Object`. The comment contains "no finer gUFO class". |
| `PathInterpretation` | event | `EventType`. The gloss begins "An event in which". |
| `PathEquality`, `DesignatorEquality` | abstract individual | `AbstractIndividualType`. A relator mediates endurants, and a designator is an abstract individual, so equality is not a relator. `xsdref:equates` relates the equality to the two designators or the two paths. |
| `DesignatorConformance`, `HostPathSpecification` | abstract individual | `AbstractIndividualType`, under `markup:Constraint`. |
| `DesignatedComponent` | abstract individual | `AbstractIndividualType`. Not a `gufo:Type`. Not `xsdstr:SchemaComponent`. |
| `DesignatedSimpleTypeDefinition` | abstract individual | `AbstractIndividualType`. Aligns with `xsddt:SimpleTypeDefinition`. Not a subclass of it. |
| `SchemaDesignatorBeyondUsAscii`, `AbsoluteSchemaComponentDesignatorBeyondUsAscii` | abstract individual | `AbstractIndividualType`. Disjoint with `uri:URI`. |

No local classifies property. Axes are tokens of a step, related by `xsdref:hasAxis`, not a powertype of steps.

# XML Information Set (Second Edition), 4 February 2004

Pinned copy: `references/REC-xml-infoset-20040204.html`. No corrigendum is in force.

The information set is an abstract data set. An information item is an abstract description of part of a document. It is not the markup it describes, and it is not an XML element.

## Incorporated documents

The edition test is T2 or T4 for every row. No row is an edition match. “Latest version” is not an edition match. T3 does not apply: the recommendation follows the version of the document, and it does not say that the modeled edition’s axioms hold for every edition it allows. No wave-0 ontology is imported.

| Document | Cited edition | Modeled edition | Row |
|---|---|---|---|
| XML 1.0 | XML 1.0 (Third Edition), 4 February 2004 | XML 1.0 (Fifth Edition, 26 November 2008) | T2. Citation in `ontology/references.ttl`. `markup:alignsWith` in `ontology/alignment.ttl`. Not an import. Not a subclass. |
| Namespaces in XML | Namespaces in XML, 14 January 1999 | Namespaces in XML 1.0 (Third Edition, 8 December 2009) | T2. Same treatment. The namespace information item aligns with the prefix binding. It is not the attribute that spells the declaration, and it is not a relator. |
| XML 1.1 | XML 1.1, 4 February 2004 | none | T4. The XML 1.0 ontology is not a model of this edition. |
| Namespaces in XML 1.1 | Namespaces in XML 1.1, 4 February 2004 | none | T4. |
| ISO/IEC 10646 | 10646-1:2000 and 10646-2:2001, or a later edition | none | T4. The entry says the latest version. The character-code chart is not axiomatized. The text is not pinned here. |
| XML Base | February 2000 | none | T4. This is not a later edition of XML Base. |
| RFC 2119 | March 1997 | none | T4. |

Informative material (DOM, XPointer, the relative-namespace-URI note, and the RDF schema appendix) is not a second model.

## Modules

| Construct | Relation | Where it is written |
|---|---|---|
| gUFO | Import | The spine |
| markup | Import | The spine. `alignsWith` stays declared there, not in this ontology |
| XML element class | Declaration only | `ontology/xml-element-declaration.ttl`, imported so the disjoint axiom is OWL 2 DL. No particular, no stereotype, no subclass, and not an import of the XML ontology |
| XML 1.0, Namespaces | Queue edge | Citation and alignment only |
| Information set and the eleven item types | Domain classes | `ontology/information-items.ttl` |

Every class names the particular first: abstract individual, then `gufo:AbstractIndividualType`. None is a quality, a process, a relator, or a `gufo:Kind` of `gufo:Object`.

| Phase | Module | What is in this revision |
|---|---|---|
| P1 | `ontology/foundational.ttl` | Spine. No domain class. |
| P2 | `ontology/information-items.ttl` | The information set, the information item, and the eleven item types. Pairwise disjoint item types. An information item is disjoint from `xml1:Element`. |
| P2 | `ontology/alignment.ttl` | `markup:alignsWith` for the same idea. |
| P2 | `ontology/references.ttl` | Citation records. Not in the reasoned graph. |
| Later | property tables | Named properties of each item, including unknown, no value, and a known value. Not in this revision. |
| Later | base URI | XML Base, February 2000. Not in this revision. |
| Later | character codes | ISO/IEC 10646 chart. Not axiomatized while the citation says the latest version. |
| Later | conformance | Section 3, which constrains specifications that use the information set. |
| Later | appendices | Informative reporting and the RDF schema. Not a second model. |

## Leaves

| Number | Leaf | Addressed by |
|---|---|---|
| 1.0 | Information set | `InformationSet` |
| 2.0 | Information item | `InformationItem` |
| 2.1 | Document information item | `DocumentInformationItem` |
| 2.2 | Element information items | `ElementInformationItem` |
| 2.3 | Attribute information items | `AttributeInformationItem` |
| 2.4 | Processing instruction information items | `ProcessingInstructionInformationItem` |
| 2.5 | Unexpanded entity reference information items | `UnexpandedEntityReferenceInformationItem` |
| 2.6 | Character information items | `CharacterInformationItem` |
| 2.7 | Comment information items | `CommentInformationItem` |
| 2.8 | Document type declaration information item | `DocumentTypeDeclarationInformationItem` |
| 2.9 | Unparsed entity information items | `UnparsedEntityInformationItem` |
| 2.10 | Notation information items | `NotationInformationItem` |
| 2.11 | Namespace information items | `NamespaceInformationItem` |

The leaf is the item type. The property table inside the same section is a later phase and is not claimed by these rows.

A synthetic information set is not required to match a parsed document, so this revision states no cardinality of “exactly one document element”.

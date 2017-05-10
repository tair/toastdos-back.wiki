# Overview

Ontology keywords are used to describe aspects of genes. Keywords come from files in the industry-standard [OBO format](http://owlcollab.github.io/oboformat/doc/GO.format.obo-1_2.html). We import keywords from 3 sources:
- [Gene Ontology](http://geneontology.org/page/download-ontology) (go.obo)
- [Plant Ontology](http://www.obofoundry.org/ontology/po.html) (po.obo)
- [Evidence Code Ontology](http://www.evidenceontology.org/) (eco.obo)

OBO files are a plain-text format that start with a header, then separate elements by blank lines.

# Mapping to our system

OBO files have a lot of information in them. Most of the information isn't important in the context of our system. We have 3 concepts in our system for representing keyword information: Keyword, KeywordType, and Synonym. All keywords have a type. This type is used to explain what a keyword applies to (for example, there are different keywords for biological processes and protein interaction). Synonyms are other names for a keyword.

Elements that start with `[Term]` contain information that maps to these 3 concepts. These are the only elements from the OBO file that we care about. 

A typical term looks like this:
```
[Term]
id: PO:0000207
name: nectary epidermis
namespace: plant_anatomy
def: "A portion of shoot epidermis that is part of a nectary." [POC:Ramona_Walls]
synonym: "epidermis del nectario (Spanish)" EXACT Spanish [POC:Maria_Alejandra_Gandolfo]
synonym: "蜜腺表皮 (Japanese)" EXACT Japanese [NIG:Yukiko_Yamazaki]
is_a: PO:0006035 ! shoot system epidermis
relationship: part_of PO:0009035 ! nectary
```
These are the fields we care about:
- id - The external ID for a keyword. This never changes, and can be used to uniquely identify a keyword.
- name - The name of the keyword.
- namespace - The name of the keyword type.
- synonym - Another name for the keyword. We only care about the part in the double quotes.

Sometimes a term will not specify a value for `namespace` (like in the evidence code ontology file). When this happens, we use the `default-namespace` value from the header as the keyword type name.
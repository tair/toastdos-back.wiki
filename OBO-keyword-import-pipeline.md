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

# Update Operations
The following rules are applied on a per-OBO-term basis. Note that when updating, Initial import / standard update always happen before the deleted keyword check.  
- **Initial Import** - There is no keyword in our system with an `external_id` matching the one in the OBO term, so we simply add the new keyword. A new keyword type is also added, if necessary (this will almost never happen after initial import).
- **Standard Update** - A keyword matching the OBO term's `external_id` already exists in our system.
  - Update name
  - Add new synonyms
  - Delete old synonyms not in new term's synonym list
  - Set keyword `is_obsolete` flag to true if `is_obsolete` appears in the OBO term.
- **Deleted Keyword** - When a term is removed entirely from a new OBO file (not just obsoleted), this means the term has been merged into another term. The deleted term's `external_id` will never be used again in the OBO file, and it's name is added as a synonym of the term it was merged into.
  1. Get deleted keyword from our system using `external_id`.
  1. Get keyword that has a synonym matching deleted keyword name.
  1. Batch update all annotations pointing at the old keyword to point at the new keyword
  1. Delete the old keyword

# Import Pipeline
![OBO Import Pipeline Architecture Diagram](https://raw.githubusercontent.com/wiki/tair/toastdos-back/images/obo_import_architecture.png)

### CLI tool
[See OBO CLI page](https://github.com/tair/toastdos-back/wiki/OBO-Import-CLI). This tool allows us to manually run the OBO import process on some OBO file. If the specified operation downloads a file, then the full update routine is run. If we ask to import a specific file, then just the import is run (see blue arrow above).

### Daemon
This is a cron task implemented in native JavaScript (because [you *can* just use JavaScript for everything](https://raw.githubusercontent.com/wiki/tair/toastdos-back/images/js_in_2017.jpg)) that periodically downloads OBO files and runs the update process on them. A single instance of this should be running at all times in production to ensure keywords are up to date.

### Downloader
The downloader handles downloading and caching obo files. Users should not have to call this directly.

### Parser
The OBO parser (located in `app/lib/` instead of `app/services/obo_importer/`) is a Transform stream that transforms an OBO term into JSON. The standard filestream sometimes splits chunks in the middle of a line. The OBO parser doesn't account for this, so when we pipe input into the OBO parser, we make sure chunks are always split on lines. We accomplish this using the `LineStream` from the `byline` module.

### Importer
The importer contains the logic for adding / updating keywords, keyword types, and synonyms in the database using the JSON form of an OBO term. There is a second function for checking for deleted terms between OBO files, but this function obviously needs two OBO files to compare.

### Updater
The updater encapsulates the entire update process into a single function. Given a URL, this module downloads the specified OBO file, checks for differences between the downloaded file and the cached file, then runs the import / update / deleted terms check if the new file is different.


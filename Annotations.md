# What is an annotation?
In the context of our system, you can think of an annotation as a small note about a locus. That note is also linked to the publication where that information appears.

# Annotation formats

### A note on terminology
In our system, **annotation type** and **annotation format** are two distinct concepts. Annotation type refers to the type of information the annotation contains. Annotation format refers to how that information is arranged. There can be multiple annotation types that have the same format. For example, "Temporal Expression" and "Biological Processes" are both different annotation types, but both relate a gene to a keyword.

Toward the beginning of the project, we were using "annotation type" to refer to what is really annotation format. That *should* have been fixed everywhere, but we may have missed a few instances.

We also use "Gene" and "Locus" interchangeably. This is probably not biologically accurate, but it gets the concept across within the context of our system.

### Formats
- **Gene to Term** - Relates a locus to a keyword
  ```
  locusname - Name of subject locus.
  keyword - Keyword describing something about the subject locus. Constrained by annotation type.
  method - Keyword describing the method of this relationship. Restricted to "evidence code"(eco) keywords.
  evidence - (Optional) second locus name that serves as evidence for this relationship.
  ```
- **Gene to Gene** - Relates a locus to another locus
  ```
  locusname - Name of subject locus.
  locusname2 - Name of related locus.
  method - Keyword describing the method of this relationship. Restricted to "evidence code"(eco) keywords.
  ```
- **Comment** - A text description about a locus
  ```
  locusname - Name of subject locus.
  comment - Free form text describing some feature of the subject locus.
  ```
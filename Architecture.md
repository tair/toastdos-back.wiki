Our system follows the very common client-server architecture. The architecture of our own system is simple, but things get a bit more complicated when we account for the third-party systems we integrate with. We refer to these third-party systems as "external systems".

![System Architecture](https://raw.githubusercontent.com/wiki/tair/toastdos-back/images/system_architecture.png)

- **[Client](https://github.com/tair/toastdos-front)**
- **Server** - You are here
- **Ontology Resources** - We download OBO files from these sources, then import them into our own database. [More information](https://github.com/tair/toastdos-back/wiki/OBO-keyword-import-pipeline).
- **Gene Locus Resources** - These databases have millions of records and are constantly updated. We call out to their APIs to reference/verify locus information as needed, rather than duplicate the information in our system.
  - RNA Central - Contains information on RNA sequence loci.
  - UniProt - Contains information on protein sequence loci.
  - TAIR - Contains locus information for the Arabidopsis Thaliana (This is managed by Phoenix Bioinformatics).
- **Publication Resources** - We use these to verify that a given publication ID actually references an existing publication.
- **Taxonomy Database** - We use this database to match genus and species information (returned from our locus sources) to a single taxonomic ID. This allows us to more easily group annotations by taxonomy.
- **ORCID** - The system we defer authentication to. Users log into / authenticate with our system using an ORCID account.
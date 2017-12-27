The current implementation of the Genome Context Viewer server relies on a PostgreSQL server loaded with the Chado schema. Here we will describe what extensions are necessary to Chado to accommodate the Genome Context Viewer and how to load data into the database once it has been configured. We assume you have already setup and otherwise loaded your own database, as outlined on the [Chado website](http://gmod.org/wiki/Chado_-_Getting_Started).

## Configuring Chado

GCV relies on some helper tables that are typically populated from standard Chado tables, and there are
a few application-specific controlled vocabulary terms that are used.

### Custom Tables
* gene_order (created as needed by scripts/perl/gmod_gene_ordering.pl; this table simple stores ordinal positions of genes on reference sequences)
* gene_family_assignment (created as needed by scripts/perl/gmod_gene_families.pl; this table stores the assignments of genes to gene families or whatever classification scheme may be desired as the basis of genomic comparison)

### Custom CV
* GCV_properties (added by scripts/perl/gmod_gene_families.pl; used for example as a featureprop.type_id to tag gene features with their family assignment, and thence to get them into gene_family_assignment)


## Loading Data

We typically use the perl scripts from [GMOD](https://github.com/GMOD/Chado/tree/master/chado/bin) to load gff-based representations of chromosomes/scaffolds and gene annotations into chado, though any strategy that populates the standard chado tables for annotation (feature, featureloc) would likely work comparably, provided that the appropriate SequenceOntology terms are used (we really only care about "gene"s, "chromosome"s and "supercontig"s (aka scaffolds) for GCV and ignore pretty much anything else at this time).

After getting the basic annotation in place (or when new annotation is added), scripts/perl/gmod_gene_ordering.pl should
be run to convert the physical coordinates of genes into per-sequence ordinal information.
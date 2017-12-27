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

We typically use the perl scripts from [GMOD](https://github.com/GMOD/Chado/tree/master/chado/bin) (specifically gmod_fasta2gff3.pl and gmod_bulk_load_gff3.pl) to load gff-based representations of chromosomes/scaffolds and gene annotations into chado; but any strategy that populates the standard chado tables for annotation (feature, featureloc) would likely work comparably, provided that the appropriate SequenceOntology terms are used (we really only care about "gene"s, "chromosome"s and "supercontig"s (aka scaffolds) for GCV and ignore pretty much anything else at this time, though note that if you are using the phylotree-based approach to storing gene families, our script does depend on the way that the GMOD script represents the central dogma of gene -> mRNA -> polypeptide in order to effect linkages).

After getting the basic annotation in place (or when new annotation is added), scripts/perl/gmod_gene_ordering.pl should
be run to convert the physical coordinates of genes into per-sequence ordinal information.

For populating the gene_family_assignment table, two strategies are used (they are not mutually exclusive). In our [LIS](https://legumeinfo.org) project, we are using chado's phylogeny module to store trees representing the phylogenetic relationships among proteins that have been aligned to HMMs representing gene family definitions. When we have produced a new build of our trees, we use scripts/perl/gmod_gene_families.pl to produce featureprop rows that represent gene family memberships derived from the representation in the trees (in fact, the leaves of our phylotrees reference polypeptides derived from the genes, and the script converts these into family assignment for the gene features themselves). This is sufficient (though not necessary) to have a functional GCV. The other approach (which can be combined with the phylotree approach as desired) is to simply populate featureprop rows directly based on matching protein sequences representing the genes against the HMMs defining the families, but not explicitly rebuilding trees from this lightweight family assignment protocol. We have some scripts for extracting the relevant info from a run of hmmsearch and adding them to chado; these are a little ad hoc, but if you want to use GCV and don't want to go through the motions of building trees, just let us know that you're interested and we'll put a bit more effort into making them usable for others and then add them to the repository. 

Let us know if this documentation isn't sufficient to get you up and running with GCV...
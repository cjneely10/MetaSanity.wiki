**PhyloSanity** uses `CheckM`, `GTDB-Tk`, and `FastANI` to evaluate genome/MAG statistics. This will generate a final queryable database project containing the results. An additional tab-delimited output file is generated.

Most information is found in the [`PhyloSanity.md`](https://github.com/cjneely10/MetaSanity/blob/master/PhyloSanity.md) page or on the [`3-Usage`](https://github.com/cjneely10/MetaSanity/wiki/3-Usage) wiki page. The current version of programs used in the Docker installation is provided below.

### Computational complexity

To help assist users, a simplified glance at the computational complexity of any algorithm can be calculated by adding the number of **pipe tasks** to complete.

## Rationale

### CheckM v1.0.13 - 1 pipe task

The `lineage_wf` workflow in CheckM describes the estimated completion and contamination for each genome. Biological domain is also predicted.

### [FastANI](https://github.com/ParBLiSS/FastANI) - 1 pipe task

Genomes are compared against each other for average nucleotide identity (ANI).

### GTDBtk v.0.2.2 - 1 pipe task

The `classify_wf` of GTDBtk determines phylogeny up to the species level.

### Output - 1 pipe task (optional, but runs by default)

Using user-provided cutoff values in the pipeline run's config file, genomes are marked for completion, contamination, and redundancy. This metadata is stored in a **BioMetaDB** project, which is queryable for high-quality, non-redundant genomes.

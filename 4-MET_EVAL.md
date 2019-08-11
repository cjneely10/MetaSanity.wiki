**MET_EVAL** uses `CheckM`, `GTDBtk`, and `FastANI` to evaluate prokaryotic meta/genome completion, contamination,phylogeny, and redundancy. This will generate a final `BioMetaDB` project containing the results of this pipeline. An additional `.tsv` output file is generated.

Most information is found in the [`MET_EVAL.md`](https://github.com/cjneely10/BioMetaPipeline/blob/master/MET_EVAL.md) page or on the [`3-Usage`](https://github.com/cjneely10/BioMetaPipeline/wiki/3-Usage) wiki page. Versioning used in the docker installation is provided here.

### Computational complexity

A simplified glance at the computational complexity of any algorithm can be calculated by adding the number of **pipe tasks** to complete.

## Rationale

### CheckM v1.0.13 - 1 pipe task

The `lineage_wf` workflow in CheckM describes the estimated completion and contamination for each genome. Biological domain is also predicted.

### FastANI - 1 pipe task

Genomes are compared against each other for average nucleotide identity (ANI).

### GTDBtk v.0.2.2 - 1 pipe task

The `classify_wf` of GTDBtk determines phylogeny up to the species level.

### Output - 1 pipe task (optional, but runs by default)

Using user-provided cutoff values in the pipeline run's config file, genomes are marked for completion, contamination, and redundancy. This metadata is stored in a **BioMetaDB** project, which is queryable for high-quality, non-redundant genomes.

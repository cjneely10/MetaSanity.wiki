**FuncSanity** by default uses `prodigal`, `kofamscan`, `interproscan`, `PROKKA`, `VirSorter`, `psortb`, and `KEGGDecoder`
to structurally and functionally annotate contig data. This will generate a final queryable database project containing integrated 
results of this pipeline. An additional tab-delimited file is generated summarizing each genome output in the workflow.

Most information is found in the [`FuncSanity.md`](https://github.com/cjneely10/MetaSanity/blob/master/FuncSanity.md) page or on the [`3-Usage`](https://github.com/cjneely10/MetaSanity/wiki/3-Usage) wiki page. Versioning used in the docker installation is provided here.


### Computational complexity

A complete annotation pipeline will take approx. 1 hour per genome to complete, with the longest annotations occurring with use of `interproscan`. There will also likely be a number of procedural tasks to complete per genome run, such as storing output to a **BioMetaDB** project.


## Rationale

A general note on annotations: some proteins may generate multiple annotations, particularly within interproscan and prokka. All overlapping regions which are identified with the same annotation are reduced to a single non-overlapping span and are stored in the annotation database.

### Prodigal v2.6.3

Prodigal is used (by default in anonymous mode) to search for ORFs within the user-provided contigs. Predicted proteins are used in the downstream annotation analysis. Diamond v0.9.23.124 is used to identify coordinates on the original contigs that belong to these potential proteins for matches with an evalue &le; 1e-10 and a pident &ge; 98.5%.

### PROKKA v1.13.3

PROKKA provides whole genome annotation of the microbial genomes. Users may incorporate PROKKA annotations into their `prodigal` gene calls, or may choose to use PROKKA gene calls in all downstream analyses. RNAMMER 1.2 can be optionally integrated to detect rRNA sequecnes. Please see our note about RNAmmer and installation of this program. SignalP4.1 may also be installed as part of the PROKKA annotation pipeline.
`diamond` is used to identify coordinates on the original contigs that belong to these PROKKA proteins for matches with an evalue &le; 1e-10 and a pident &ge; 98.5%.
Prodigal protein matches to PROKKA matches that overlap the original contig ranges are given a PROKKA annotation. Each annotation is stored according to its index in the protein sequence.

### KEGG Pathway annotation

KofamScan assigns KO numbers to predicted coding sequences. This information is fed into KEGG-Decoder v.1.0.1 to determine completeness of certain predetermined metabolic pathways.

### InterProScan 5.32

InterProScan allows for customizable protein domain identification.

### VirSorter v1.0.5

VirSorter predicts viral signatures. Contigs with a predicted viral signature are stored. VirSorter provides phage and prophage predictions with varying confidence levels.

### Extracellular peptidase and carbohydrate-active enzyme annotations

The extracellular peptidase annotation pipeline determine putative peptidases with an HMMER (v3.1b2) search against the MEROPS database. Putative peptidases are screened for predicted extracellular localization using PSORTb v.3.0. Optionally, SignalP v4.1 can be integrated to identify proteins lacking PSORTb localization. Please see our note about SignalP and installation of this program. Predicted proteins will be assigned CAZy identifiers based on an HMMER search of the dbCAN database.

### Output

The raw output from these pipelines is voluminous! However, [these blog posts](https://cjneely10.github.io/year-archive/) provide detailed instructions on using **BioMetaDB** to query the results, and also provides an explanation of the raw outputs of this program.

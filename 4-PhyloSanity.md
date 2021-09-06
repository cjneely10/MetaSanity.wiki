**PhyloSanity** uses `CheckM`, `GTDB-Tk`, and `FastANI` to evaluate genome/MAG statistics.

## Rationale
**PhyloSanity** uses a [config file](#phylo-config) to run its analysis. Its pipeline is generated from the following programs:

### CheckM v1.0.18(Docker)/v1.1.3(Conda)

The `lineage_wf` workflow in CheckM describes the estimated completion and contamination for each genome. Biological domain is also predicted.

### [FastANI](https://github.com/ParBLiSS/FastANI)

Genomes are compared against each other for average nucleotide identity (ANI).

### GTDBtk v.0.3.2(Docker)/v1.6.0(Conda)

The `classify_wf` of GTDBtk determines phylogeny up to the species level. **PhyloSanity** can optionally omit GTDB-Tk. 
Comment out the entire `[GTDBTK]` section to remove this step from your analysis (see more below).

### Output

Genomes are marked for completion, contamination, and redundancy. This metadata is stored in a **BioMetaDB** project, which is queryable for high-quality, non-redundant genomes.

## PhyloSanity
Running **PhyloSanity** requires a configuration file and a directory of genomes.

- Required arguments
    - --directory (-d): directory of fasta files
    - --config_file (-c): config.ini file matching template in Examples/Config
- Optional flags
    - --biometadb_project (-b): Name to assign to **BioMetaDB** project, or name of existing project to use
    - --cancel_autocommit (-a): Cancel creation/update of **BioMetaDB** project
- Optional arguments
    - --output_directory (-o): Output prefix
    
**PhyloSanity** detects existing data and can re-run steps to repeat specific portions of the pipeline. For example, deleting the `checkm_results` folder, the `fastani_results` folder, or the `gtdbtk_results` folder will cause its portion
of the pipeline to be rerun. By default, **PhyloSanity** parses results contained in these folders to determine completion 
and contamination, redundancy, and, optionally, phylogeny, respectively.

## FASTA File Format

Each file within the folder passed to `--directory` should contain a single genome/MAG/SAG in simple FASTA format:

```
>MAG_contig_1
ATCGAAA
>MAG_contig_2
TTTAGCAA
```
    
## <a name="phylo-config"></a> PhyloSanity config file

The **PhyloSanity** default config file allows program-level flags to be passed. Note that individual flags (e.g. those that are passed without arguments) are set using `FLAGS`.
 
### Configuring a pipeline

**PhyloSanity** can optionally omit GTDB-Tk. Comment out the entire `[GTDBTK]` section to remove this step from your analysis.

`CUTOFFS` defines the inclusive ANI value used to determine redundancy between two genomes, based on FastANI. 
`IS_COMPLETE` defines the inclusive minimum value to determine if a genome is complete, based on CheckM.
`IS_CONTAMINATED` defines the inclusive maximum value to determine if a genome is contaminated, based on CheckM. 


- Location (Conda): `MetaSanity/build/Config/Conda/PhyloSanity.ini`
- Location (Docker): `Config/Docker(or SourceCode)/PhyloSanity.ini`
<pre><code># Default config file for running the FuncSanity pipeline
# DO NOT edit any PATH, DATA, or DATA_DICT variables
# Users are recommended to edit copies of this file only

# - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# The following **MUST** be set

[CHECKM]
PATH = checkm
--aai_strain = 0.95
-t = 1
--pplacer_threads = 1
FLAGS = --reduced_tree

[FASTANI]
PATH = fastANI
--fragLen = 1500

[BIOMETADB]
--db_name = MSResults
--table_name = evaluation
--alias = eval
FLAGS = -s

[CUTOFFS]
ANI = 98.5
IS_COMPLETE = 50
IS_CONTAMINATED = 5


# - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# The following sections may optionally be set
# Ensure that the entire section is valid,
# or deleted/commented out, prior to running pipeline


# - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# Phylogeny prediction

[GTDBTK]
PATH = gtdbtk
--cpus = 1</code></pre>
    
## Simple Usage

- Example
    - `MetaSanity PhyloSanity -d fasta_folder/ -c metagenome_evaluation.ini -o eval 2>eval.err`
    - This command will use the fasta files in `fasta_folder/` in the evaluation pipeline. It will output to the folder
    `eval` and will use the config file entitled `metagenome_annotation.ini` to name the output database and table, and 
    to determine individual program arguments. Debugging and error messages will be saved to `eval.err`.
    - View a summary of the results of this pipeline using `dbdm SUMMARIZE -c MSResults/ -t evaluation`
<pre><code>SUMMARIZE:	View summary of all tables in database
 Project root directory:	Metagenomes
 Name of database:		Metagenomes.db

*********************************************************************************************
	       Table Name:	evaluation  
	Number of Records:	10/10
	          Database	Average             	Std Dev     
	     contamination	3.365               	2.574       
	        completion	92.882              	4.817       
---------------------------------------------------------------------------------------------

	          Database	Most Frequent       	Number    	Total Count 
	            domain	Bacteria            	10        	10          
	            phylum	Planctomycetota     	10        	10          
	            _class	Phycisphaerae       	4         	10          
	            _order	Phycisphaerales     	4         	10          
	            family	SM1A02              	4         	10          
	             genus	Gimesia             	2         	10          
	           species	maris               	1         	10          
	  redundant_copies	[]                  	10        	10          
	       is_complete	True                	10        	10          
	  is_non_redundant	True                	10        	10          
	   is_contaminated	False               	7         	10          
---------------------------------------------------------------------------------------------</code></pre>

- General Notes
    - CheckM and GTDBtk are both high memory-usage programs, often exceeding 100 GB. Use caution when multithreading. CheckM is required to run this pipeline.
    
### A note on flags

In general, program flags/arguments that filter or reduce output are supported, and thus can be provided in the user-passed
config file. **However, flags that change the output of individual programs (e.g. reordering, changing delimiter, etc.) may cause unsuspected issues, and thus are not
recommended.**

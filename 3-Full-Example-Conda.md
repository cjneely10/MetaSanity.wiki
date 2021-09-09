This wiki page will provide an example use of **MetaSanity** to annotate a set of metagenome assembled genomes (MAGs). A more detailed description of how the genomes are processed can be found [here](https://cjneely10.github.io/posts/2019/10/MetaSanity-Demo-1-Running-PhyloSanity/), [here](https://cjneely10.github.io/posts/2019/10/MetaSanity-Demo-2-Running-FuncSanity/), and [here](https://cjneely10.github.io/posts/2019/10/MetaSanity-Demo-3-BioMetaDB/)

This test dataset is packaged in the `Example-Genomes-Set` directory within the **MetaSanity** installation directory

Prior to running this example, ensure that your version of **MetaSanity** was installed successfully.

### In this example, users will:

1. Run the **PhyloSanity** pipeline to evaluate the MAGs in the example set.
2. Run the **FuncSanity** pipeline to annotate the MAGs in the example set.
3. Generate tab-delimited summary output for the high quality, non-redundant genomes.

## PhyloSanity

Activate your MetaSanity `conda` environment:

```shell
conda activate MetaSanity
```

Create a project directory to house the results from your **MetaSanity** run. In this case, we will name it `ExampleRun`.
Move into this directory and create a folder named `genomes`.

`mkdir ExampleRun && cd ExampleRun && mkdir genomes`

Now, copy the files from the `Example-Genomes-Set` directory within your **MetaSanity** installation into the `genomes` directory.
Note that, while the results on this wiki page summarize the results of all 10 MAGs, you may wish to analyze a smaller number
if you choose - simply copy a smaller subset of the files into your `genomes` directory.

`cp /path/to/MetaSanity/Example-Genomes-Set/* genomes/`

**Note**: each file within the folder passed to `--directory` consists of a single MAG in FASTA format:

```
>MAG_contig_1
ATCGAAA
>MAG_contig_2
TTTAGCAA
```

MetaSanity also requires that a config file be created. Copy the default configuration file from your program package into your project directory.

`cp /path/to/MetaSanity/build/Config/Conda/PhyloSanity.ini ./`

The config file `PhyloSanity.ini` can be used as-is; however, users may add additional flags or edit existing flags as needed. You can edit the config file using any text editor (nano, vim, etc). The file `Complete-PhyloSanity.ini` in the project package contains the currently supported flags that are available to each program in the **PhyloSanity** pipeline.

```ini
# Conda/PhyloSanity.ini
# Default config file for running the PhyloSanity pipeline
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
--threads = 1

[BIOMETADB]
PATH = dbdm
--db_name = MSResults
--table_name = evaluation
--alias = eval
FLAGS = -s

[CUTOFFS]
ANI = 98.5
IS_COMPLETE = 50
IS_CONTAMINATED = 5


# - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# The following pipe sections may optionally be set
# Ensure that the entire pipe section is valid,
# or deleted/commented out, prior to running pipeline


# - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# Phylogeny prediction

[GTDBTK]
PATH = gtdbtk
--cpus = 1
--pplacer_cpus = 1
```

Flags can be modified, added, and deleted at any level based on the available flags in `Complete-PhyloSanity.ini`. Sections in the optional portion of the config file may be entirely omitted, if desired, by removing them or commenting them out.

### Evaluate genome set with **PhyloSanity**

Run **PhyloSanity** using the command:

`MetaSanity -c PhyloSanity.ini -d genomes/ PhyloSanity -o out`

## FuncSanity

### Annotate the genome set with **FuncSanity**

PhyloSanity must be completed before completing FuncSanity.

As with **PhyloSanity**, **FuncSanity** requires a folder of genomes/MAGs and a config file. Its analysis assumes that all
FASTA files represent gram negative bacteria. **PhyloSanity** can determine if archaea are present, but membrane types must
be provided by the user in the form of a type file.

This type file can be automatically generated using the `generate-typefile.py` script in the `MetaSanity/Accessories/` folder 
of the **MetaSanity** installation. Assuming that the directory contents are on your path (per the installation instructions), 
generate the type-file `typefile.list` by using: `generate-typefile.py MSResults`. For this analysis, no archaea or gram positive
 organisms are included, so we can omit this step.

Copy the template `FuncSanity.ini` file from the **MetaSanity** installation location into the project directory.

`cp /path/to/MetaSanity/build/Config/Conda/FuncSanity.ini ./`

The config file `FuncSanity.ini` can be used as-is; however, users may add additional flags or edit existing flags as needed. 
Again, we'll edit the config file using `nano FuncSanity.ini`. For reference, the file `Complete-FuncSanity.ini` in the project package 
contains the currently supported flags that are available to each program in the **FuncSanity** pipeline.

Note that your config file will have `PATH`/`DATA`/`DATA_DICT` variables automatically filled to match your system.

If you wish to use one of the third-party software suites (such as PSortB, SignalP, etc.), uncomment its section.
If you are not using RNAmmer, remove its flag from the `PROKKA` `FLAGS` section.

```ini
# Conda/FuncSanity.ini
# Default config file for running the FuncSanity pipeline
# Users are recommended to edit copies of this file only

# - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# The following **MUST** be set

[PRODIGAL]
PATH = prodigal
-p = meta
FLAGS = -m

[HMMSEARCH]
PATH = hmmsearch
-T = 75

[HMMCONVERT]
PATH = hmmconvert

[HMMPRESS]
PATH = hmmpress

[BIOMETADB]
PATH = dbdm
--db_name = MSResults
FLAGS = -s

[DIAMOND]
PATH = diamond
--threads = 1


# - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# The following pipe sections may optionally be set
# Ensure that the entire pipe section is valid,
# or deleted/commented out, prior to running pipeline


# - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# Peptidase annotation

[CAZY]
DATA = /path/to/peptidase/dbCAN-fam-HMMs.txt

[MEROPS]
DATA = /path/to/peptidase/MEROPS.pfam.hmm
DATA_DICT = /path/to/peptidase/merops-as-pfams.txt

#[SIGNALP]
#PATH = /path/To/signalp

#[PSORTB]
#PATH = /path/To/psortb

# - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# KEGG pathway annotation

[KOFAMSCAN]
PATH = exec_annotation
FLAGS = -p,/path/to/kofamscan/profiles,-k,/path/to/kofamscan/ko_list
--cpu = 1

[BIODATA]
PATH = KEGG-decoder
--vizoption = interactive

# - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# PROKKA

[PROKKA]
PATH = prokka
FLAGS = --addgenes,--addmrna,--usegenus,--metagenome,--rnammer
--evalue = 1e-10
--cpus = 1

# - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# InterproScan

#[INTERPROSCAN]
#PATH = /path/To/interproscan.sh
#--applications = TIGRFAM,SFLD,SMART,SUPERFAMILY,Pfam,ProDom,Hamap,CDD,PANTHER
#FLAGS = --goterms,--iprlookup,--pathways

# - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# VirSorter

[VIRSORTER]
PATH = /path/to/virsorter
--user = UID-of-user-from-etc/passwd-file
```


### Evaluate genome set with **FuncSanity**

Run **FuncSanity** using the command:

`MetaSanity -c FuncSanity.ini -d genomes/ FuncSanity -o out` 

**Note that the `FuncSanity`output directory should be the same as the `PhyloSanity` output directory!**

## BioMetaDB quick demo
The raw output from these pipelines is voluminous! However, [this blog post](https://cjneely10.github.io/posts/2019/10/MetaSanity-Output/) 
provides an explanation of all outputs.

**BioMetaDB** provides a useful way of parsing your **MetaSanity** results. **BioMetaDB** is an SQL-command line interface that generates SQLite3 database tables. 

**PhyloSanity** outputs a table named `evaluation` that summarizes the MAG statistics and provides putative phylogeny. 

**FuncSanity** outputs a table named `functions` with raw counts and metabolic pathway completion estimates. Additionally, every MAG that was analyzed will have its own table. 

Here, we will use **BioMetaDB** to generate tab-delimited summary files of the results of our example set. If you are not
currently in the `ExampleRun` directory, `cd` to this location.

For any MAG that passed the quality filter that we set in **PhyloSanity**, we wish to output these annotations as FASTA records, 
and to output a summary file to upload into Excel.

We can complete this simply by using:

`dbdm SUMMARIZE -q "hqnr ~> annotated" -w annotated.hqnr -x hqnr.tsv -r`

A folder named `annotated.hqnr` contains the FASTA records for all annotated gene calls from each MAG that is high quality 
and non-redundant (hqnr), and all files ending in `hqnr.tsv` contain annotation information. The `-r` flag truncates the results
to database IDs (e.g. KO, PFam, etc.). Contig coordinates are provided where applicable.

For easy viewing, we have included the script `table` to view these files neatly on the terminal. We have also provided the
script `tsv-join` to combine the individual `.tsv` files for ease-of-use.

`tsv-join -o annotations.tsv *.hqnr.tsv`

The final results are in the file `annotations.tsv`.

We can display summary output to the terminal in a similar fashion:

`dbdm SUMMARIZE -t evaluation`

`dbdm SUMMARIZE -t functions`

`dbdm SUMMARIZE -t [mag-name]`

## Using your own genomes

[This blog post](https://cjneely10.github.io/posts/2019/10/MetaSanity-Demo-3-BioMetaDB/)
provides a more complete explanation of the features and functionality that **BioMetaDB** offers.

For further examples of using **MetaSanity**, see [this series of blog posts](https://cjneely10.github.io/year-archive/)!

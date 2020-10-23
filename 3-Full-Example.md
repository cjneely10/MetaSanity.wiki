This wiki page will provide an example use of **MetaSanity** to annotate a set of metagenome assembled genomes (MAGs). A more detailed description of how the genomes are processed can be found [here](https://cjneely10.github.io/posts/2019/10/MetaSanity-Demo-1-Running-PhyloSanity/), [here](https://cjneely10.github.io/posts/2019/10/MetaSanity-Demo-2-Running-FuncSanity/), and [here](https://cjneely10.github.io/posts/2019/10/MetaSanity-Demo-3-BioMetaDB/)

This test dataset is packaged in the `ExampleSet` directory within the **MetaSanity** installation directory

Prior to running this example, ensure that your version of **MetaSanity** was installed successfully.

### In this example, users will:

1. Run the **PhyloSanity** pipeline to evaluate the MAGs in the example set.
2. Run the **FuncSanity** pipeline to annotate the MAGs in the example set.
3. Generate tab-delimited summary output for the high quality, non-redundant genomes.

## PhyloSanity

Ensure your MetaSanity Python environment is activated, if applicable.

Create a project directory to house the results from your **MetaSanity** run. In this case, we will name it `ExampleRun`.
Move into this directory and create a folder named `genomes`.

`mkdir ExampleRun && cd ExampleRun && mkdir genomes`

Now, copy the files from the `ExampleSet` directory within your **MetaSanity** installation into the `genomes` directory.
Note that, while the results on this wiki page summarize the results of all 10 MAGs, you may wish to analyze a smaller number
if you choose - simply copy a smaller subset of the files into your `genomes` directory.

`cp /path/to/MetaSanity/ExampleSet/* genomes/`

**Note**: each file within the folder passed to `--directory` consists of a single MAG in FASTA format:

```
>MAG_contig_1
ATCGAAA
>MAG_contig_2
TTTAGCAA
```

MetaSanity also requires that a config file be created. Copy the default configuration file from your program package into your project directory.

`cp /path/to/MetaSanity/Config/Docker/PhyloSanity.ini ./`

The config file `PhyloSanity.ini` can be used as-is; however, users may add additional flags or edit existing flags as needed. You can edit the config file using any text editor (nano, vim, etc). The file `Complete-PhyloSanity.ini` in the project package contains the currently supported flags that are available to each program in the **PhyloSanity** pipeline.

If you are using the SourceCode installation, then each `PATH` and `DATA` value must be a valid path on your system. These values are preset in the Docker installation and do not need to be changed.

<pre><code>
# Default config file for running the FuncSanity pipeline
# DO NOT edit any PATH, DATA, or DATA_DICT variables
# Users are recommended to edit copies of this file only

# - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# The following sections **MUST** be set

[CHECKM]
PATH = /usr/local/bin/checkm
# Do not remove this next flag
--tmpdir = /home/appuser/tmp_dir
--aai_strain = 0.95
-t = 1
--pplacer_threads = 1
FLAGS = --reduced_tree

[FASTANI]
PATH = /usr/bin/fastANI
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
PATH = /usr/local/bin/gtdbtk
--cpus = 1</code></pre>

Flags can be modified, added, and deleted at any level based on the available flags in `Complete-PhyloSanity.ini`. Sections in the optional portion of the config file may be entirely omitted, if desired, by removing them or commenting them out.

### Evaluate genome set with **PhyloSanity**

Run **PhyloSanity** using the command:

`MetaSanity -c PhyloSanity.ini -d genomes/ PhyloSanity`

## FuncSanity

### Annotate the genome set with **FuncSanity**
As with **PhyloSanity**, **FuncSanity** requires a folder of genomes/MAGs and a config file. Its analysis assumes that all
FASTA files represent gram negative bacteria. **PhyloSanity** can determine if archaea are present, but membrane types must
be provided by the user in the form of a type file.

This type file can be automatically generated using the `generate-typefile.py` script in the `MetaSanity/Accessories/` folder 
of the **MetaSanity** installation. Assuming that the directory contents are on your path (per the installation instructions), 
generate the type-file `typefile.list` by using: `generate-typefile.py MSResults`. For this analysis, no archaea or gram positive
 organisms are included, so we can omit this step.

Copy the template `FuncSanity.ini` file from the **MetaSanity** installation location into the project directory.

`cp /path/to/MetaSanity/Config/Docker/FuncSanity.ini ./`

The config file `FuncSanity.ini` can be used as-is; however, users may add additional flags or edit existing flags as needed. 
Again, we'll edit the config file using `nano FuncSanity.ini`. For reference, the file `Complete-FuncSanity.ini` in the project package 
contains the currently supported flags that are available to each program in the **FuncSanity** pipeline.

<pre><code># Default config file for running the FuncSanity pipeline
# DO NOT edit any PATH, DATA, or DATA_DICT variables
# Users are recommended to edit copies of this file only

# - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# The following **MUST** be set

[PRODIGAL]
PATH = /usr/bin/prodigal
-p = meta
FLAGS = -m

[HMMSEARCH]
PATH = /usr/bin/hmmsearch
-T = 75

[HMMCONVERT]
PATH = /usr/bin/hmmconvert

[HMMPRESS]
PATH = /usr/bin/hmmpress

[BIOMETADB]
--db_name = MSResults
FLAGS = -s

[DIAMOND]
PATH = /usr/bin/diamond


# - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# The following sections may optionally be set
# Ensure that the entire section is valid,
# or deleted/commented out, prior to running pipeline


# - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# Peptidase annotation

[CAZY]
DATA = /home/appuser/Peptidase/dbCAN-fam-HMMs.txt

[MEROPS]
DATA = /home/appuser/Peptidase/MEROPS.pfam.hmm
DATA_DICT = /home/appuser/Peptidase/merops-as-pfams.txt

#[SIGNALP]
#PATH = /home/appuser/signalp/signalp

#[PSORTB]
#PATH = /usr/bin/psortb

# - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# KEGG pathway annotation

[KOFAMSCAN]
PATH = /usr/bin/kofamscan
--cpu = 1

[BIODATA]
PATH = /home/appuser/BioData/KEGGDecoder

# - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# PROKKA

[PROKKA]
PATH = /usr/bin/prokka
FLAGS = --addgenes,--addmrna,--usegenus,--metagenome,--force
--evalue = 1e-10
--cpus = 1

# # - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# # InterproScan

#[INTERPROSCAN]
#PATH = /usr/bin/interproscan
## Do not remove this next flag
#--tempdir = /home/appuser/interpro_tmp
#--applications = TIGRFAM,SFLD,SMART,SUPERFAMILY,Pfam,ProDom,Hamap,CDD,PANTHER
#--cpu = 1
#FLAGS = --goterms,--iprlookup,--pathways

# - - - - - - - - - - - - - - - - - - - - - - - - - - - -
# VirSorter

[VIRSORTER]
PATH = /home/appuser/virsorter-data
--db = 2
--ncpu = 1</code></pre>


### Evaluate genome set with **FuncSanity**

Run **FuncSanity** using the command:

`MetaSanity -c FuncSanity.ini -d genomes/ FuncSanity` 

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

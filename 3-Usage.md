This wiki page will provide an example use of **MetaSanity** to annotate a set of metagenome assembled genomes (MAGs). A more detailed description of how the genomes are processed can be found [here](https://cjneely10.github.io/posts/2019/10/MetaSanity-Demo-Running-PhyloSanity/), [here](https://cjneely10.github.io/posts/2019/10/MetaSanity-Demo-Running-FuncSanity/), and [here](https://cjneely10.github.io/posts/2019/10/MetaSanity-Demo-BioMetaDB/)

The parameter set-up is identical for the Docker and source code installations. This wiki is apropos for either version.

This test dataset is packaged within the **MetaSanity** installation directory.

You may also use the example files that are available in the [BioMetaDB](https://github.com/cjneely10/BioMetaDB) repository.

Prior to running this example, ensure that your version of **MetaSanity** was installed successfully.

### In this example, users will:

1. Run the **PhyloSanity** pipeline to evaluate the genomes in the `Example/genomes` directory.
2. Query the database for high-quality, non-redundant (HQNR) genomes.
2. Run the **FuncSanity** pipeline to annotate the HQNR genomes.
3. Generate tab-delimited summary output for the HQNR genomes.

### Prior to running

MetaSanity requires a directory of FASTA files on which to run.

<pre><code>MAG-directory/
|-- MAG1.fna
|-- MAG2.fna</code></pre>

Each file should correspond to a single MAG/SAG/genome in FASTA format. All extensions are allowed. Ensure that the directory does not contain any files aside from the genomes you wish to analyze.

MetaSanity also requires that a config file be created. A default file is available for each workflow packaged with **MetaSanity**. For example, the config file for **PhyloSanity** can be prepared as follows:

Copy the default configuration file from your program package into your project directory.

`cd $HOME/test-run && cp /path/to/MetaSanity/Config/Docker/PhyloSanity.ini ./`

The config file `PhyloSanity.ini` can be used as-is; however, users may add additional flags or edit existing flags as needed. You can edit the config file in a terminal using `nano PhyloSanity.ini`. The file `Complete-PhyloSanity.ini` in the project package contains the currently supported flags that are available to each program in the **PhyloSanity** pipeline.

If you are using the SourceCode installation, then each `PATH` and `DATA` value must be a valid path on your system. These values are preset in the Docker installation and do not need to be changed.

<pre><code># Docker/PhyloSanity.ini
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

Flags can be modified, added, and deleted at any level based on the available flags in `Complete-PhyloSanity.ini` and `Complete-FuncSanity.ini`. Sections in the optional portion of the config file may be entirely omitted, if desired, by removing them or commenting them out.

## Evaluate genome set with **PhyloSanity**

1. Optional - create a screen to run the pipeline using `screen -S PhyloSanity`.
2. Create a directory that will store all output of the pipeline, for example `mkdir Project_Sanity && cd Project_Sanity`. **MetaSanity** uses a configuration (config) file to set the parameters used by each program in the workflow. This provides an easy way to document and track parameters used. Use descriptive names for easy recovery of the workflow.
3. Copy the default config file from `Config/` for your installation to the project directory and rename using `cp /path/to/Config/PhyloSanity.ini /path/to/project_dir/Example_eval.ini`
4. Create a directory in your project folder to containing the genomes you wish to analyze, for example `mkdir genomes && cp /path/to/MetaSanity/Example-Genomes-Set/* genomes/`. Ensure that the `genomes` directory consists only of FASTA files.
4. Edit the config file to add or remove parameters for each step. The default values correspond to values used in testing.
    1. If you do not wish to run a particular optional section of the pipeline, comment out its corresponding region in the config file. Much more information is available in `PhyloSanity.md`.
    2. **Docker installation** - do not edit any of the PATH, DATA, or DATA\_DICT locations that are listed in the config file. Only change flags and filters as needed.
    3. **Source code installation** - ensure that all PATH, DATA, and DATA\_DICT variables are valid, and adjust flags and filters as needed.
5. Run **PhyloSanity** using the command:
	1. `MetaSanity -c Example_eval.ini -d genomes/ -o Example -b ExampleSet PhyloSanity 2>eval.log`
	2. This will run the `PhyloSanity` pipeline on the genome set and generate an output directory named `Example`. The **BioMetaDB** project will be named `ExampleSet`, overriding any name that is present in the config file. Omit this argument if desired. Log statements will be saved to `eval.log`.
	3. See `PhyloSanity.md` for more specific info regarding output and runtime.

## Annotate the genome set with **FuncSanity**

1. Copy the default **FuncSanity** config file from `Config/` for your installation to the project directory and rename using `cp /path/to/Config/FuncSanity.ini /path/to/project_dir/Example_annot.ini`
2. If your dataset contains genomes for archaea or gram positive bacteria, generate a `type_file` that includes these genomes. See `FuncSanity.md` for more information.
	1. Fortunately, this file can be automatically generated using the `generate-typefile.py` script in the `MetaSanity/Accessories/` folder of the **MetaSanity** installation. Assuming that the directory contents are on your path, generate the type-file `typefile.list` by using: `generate-typefile.py MSResults`
3. Edit the config file to add or remove parameters for each step. The default values correspond to values used in testing.
	1. If you do not wish to run a particular optional section of the pipeline, comment out its corresponding region in the config file.
	2. If you are using the `--prokka` flag, indicating to use PROKKA gene calls in downstream analyses, ensure that the PROKKA config section is valid.
    3. **Docker installation** - do not edit any of the PATH, DATA, or DATA\_DICT locations that are listed in the config file. Only change flags and filters as needed.
    4. **Source code installation** - ensure that all PATH, DATA, and DATA\_DICT variables are valid, and adjust flags and filters as needed.
3. Run the annotation suite using the command - include `-t type_file.list` if needed:
	1. `MetaSanity -c Example_annot.ini -d genomes/ -o Example -b ExampleSet FuncSanity 2>annot.log`
	2. This will run the `FuncSanity` pipeline on the HQNR genome set and update the output directory `Example`. It will also update the **BioMetaDB** project `ExampleSet`. Log statements will be saved to `annot.log`.
	3. See `FuncSanity.md` for more specific info regarding output and runtime.

## Output

The raw output from these pipelines is voluminous! However, [these blog posts](https://cjneely10.github.io/year-archive/) provide detailed instructions on using **BioMetaDB** to query the results, and also provides an explanation of the raw outputs of this program.

## Incorporate additional analyses

**BioMetaDB** provides an easy-to-use scripting API for incorporating **MetaSanity** results into your own code. The **MetaSanity** installation directory contains a folder of associated scripts, including the analysis described in [Bowers et al. 2017](https://www.nature.com/articles/nbt.3893).

This analysis is `bowers_et_al_2017.py`, which we will use to add high/medium/low/incomplete quality scores to genomes that have completed **PhyloSanity** and **FuncSanity** workflows. Run the script using the command:

`python3 /path/to/MetaSanity/Accessories/bowers_et_al_2017.py ExampleSet`

This wiki page will provide an example use of **MetaSanity** to annotate a set of metagenome assembled genomes (MAGs). A more detailed description of how the genomes are processed can be found in this blog post: UNDER CONSTRUCTION.

The parameter set-up is identical for the Docker and source code installations. This wiki is apropos for either version.

The following genome files are available for this example:

(Example files)

You may also use the example files that are available as part of the **dbdm** project.

**Note**: All fasta files are gzipped - please run `gunzip -d FILENAME` on files prior to first use.

Prior to running this example, ensure that your version of **MetaSanity** was installed successfully.

### In this example, users will:

1. Run the **PhyloSanity** pipeline to evaluate the genomes in the `Example/genomes` directory.
2. Query the database for high-quality, non-redundant (HQNR) genomes.
2. Run the **FuncSanity** pipeline to annotate the HQNR genomes.
3. Generate tab-delimited summary output for the HQNR genomes.

### First time user

- Docker installation
    - Users must provide paths to where database files are stored on their systems in the `MetaSanity.py` script. If the `download-data.py` script was used, set the `DOWNLOAD_DIRECTORY` variable to be the location of the download. Otherwise, edit each path variable individually. If a particular program will not be used, provide any valid path on the host system.
    - Provide locations of binaries for any optional programs, such as RNAmmer, Interproscan, etc. Follow provided instructions on configuring binaries.
- Ensure that all dependencies for your version are installed.

## Evaluate genome set with **PhyloSanity**

2. Create a directory that will store all output of the pipeline, for example `mkdir Project_Sanity && cd Project_Sanity`. **MetaSanity** uses a configuration (config) file to set the parameters used by each program in the workflow. This provides an easy way to document and track parameters used. Use descriptive names for easy recovery of the workflow.
3. Copy the default config file from `Sample/Config` for your installation to the project directory and rename using `cp /path/to/Sample/Config/PhyloSanity.ini /path/to/project_dir/Example_eval.ini`
4. Editing the config file can be used to add or remove parameters for each step. The default values correspond to values used in testing.
    1. If you do not wish to run a particular optional section of the pipeline, comment out its corresponding region in the config file. Much more information is available in `PhyloSanity.md`.
    2. **Docker installation** - do not edit any of the PATH, DATA, or DATA\_DICT locations that are listed in the config file. Only change flags and filters as needed.
    3. **Source code installation** - ensure that all PATH, DATA, and DATA\_DICT variables are valid, and adjust flags and filters as needed.
5. Run **PhyloSanity** using the command:
	1. `MetaSanity -c Example_eval.ini -d /path/to/Example/genomes/ -o Example -b ExampleSet PhyloSanity 2>eval.log`
	2. This will run the `PhyloSanity` pipeline on the genome set and generate an output directory named `Example`. The **BioMetaDB** project will be named `ExampleSet`, overriding any name that is present in the config file. Omit this argument if desired. Log statements will be saved to `eval.log`.
	3. See `PhyloSanity.md` for more specific info regarding output and runtime.

## Query the dataset for high quality, non-redundant genomes
**PhyloSanity** will create outputs for all submitted genomes, or will update values for submitted genomes if being re-run. Any subset can be selected for processing with **FuncSanity**.

1. From the command line, generate a simple summary of the evaluation pipeline:
	1. `dbdm -c ExampleSet SUMMARIZE`
	2. This will display a summary of the database to the screen.
2. Run the following query to display only high-quality genomes. Use the `-w` flag to output the matching high quality genomes:
	1. `dbdm -c ExampleSet -t evaluation -q hqnr -w HQNR SUMMARIZE`
        1. `hqnr` is a **stored query** that expands to `"is_non_redundant == True AND is_complete == TRUE
AND is_contaminated == FALSE"`
	2. Any genomes that are non-redundant and of sufficient user-set quality will be stored in `HQNR/`.

## Annotate the HQNR genomes with **FuncSanity**

1. Copy the default **FuncSanity** config file from `Sample/Config` for your installation to the project directory and rename using `cp /path/to/Sample/Config/FuncSanity.ini /path/to/project_dir/Example_annot.ini`
2. If your dataset contains genomes for archaea or gram positive bacteria, generate a `type_file` that includes these genomes. See `FuncSanity.md` for more information. **PhyloSanity** can be used to split HQNR genomes into multiple subsets of genomes for different config workflows.
3. Editing the config file can be used to add or remove parameters for each step. The default values correspond to values used in testing.
	1. If you do not wish to run a particular optional section of the pipeline, comment out its corresponding region in the config file.
    2. **Docker installation** - do not edit any of the PATH, DATA, or DATA\_DICT locations that are listed in the config file. Only change flags and filters as needed.
    3. **Source code installation** - ensure that all PATH, DATA, and DATA\_DICT variables are valid, and adjust flags and filters as needed.
3. Run the annotation suite using the command - include `-t type_file.list` if needed:
	1. `MetaSanity -c Example_annot.ini -d /path/to/HQNR/ -o Example -b ExampleSet FuncSanity 2>annot.log`
	2. This will run the `FuncSanity` pipeline on the HQNR genome set and update the output directory `Example`. It will also update the **BioMetaDB** project `ExampleSet`. Log statements will be saved to `annot.log`.
	3. See `FuncSanity.md` for more specific info regarding output and runtime.

## Generate a summary tab-delimited file of all annotations for proteins and/or print specified set of proteins to  FASTA file

1. Two different summaries exist for the **FuncSanity** pipeline.
2. The `functions` table contains summary results of the **FuncSanity** annotation pipeline (see `FuncSanity.md` for more info).
3. A database table exists for each genome.
4. To summarize each genome, we can use a bash command:
	1. `for f in ExampleSet/classes/*; do dbdm -q annotated -c ExampleSet -f ${basename "$f" .json} -x ${basename "$f" .json}.tsv SUMMARIZE`
5. A similar command can be used to output all proteins with annotations. Note that the table `functions` will output contigs instead of proteins, and that `virsorter` data will also be output by contig.
	1. `for f in ExampleSet/classes/*; do dbdm -q annotated -c ExampleSet -f ${basename "$f" .json} -w ${basename "$f" .json} SUMMARIZE`

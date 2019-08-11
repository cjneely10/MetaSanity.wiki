This wiki page will provide an example use of **BioMetaPipeline** to annotate a set of metagenomically assembled genomes (MAGs).

The calling parameters for the docker and the source code installations of **BioMetaPipeline** are identical, so this usage wiki is apropos for either version (assuming that it is properly installed).

The following DNA files are available for this example:

(Example files)

You may also use the example files that are available as part of the **dbdm** project.

**Note**: All fasta files are gzipped - please use `gunzip` on files prior to first use.

Prior to running this example, ensure that your version of **BioMetaPipeline** was installed successfully.

### In this example, users will:

1. Run the **MET_EVAL** pipeline to evaluate the genomes in the `Example/genomes` directory.
2. Query the database for high-quality, non-redundant (HQNR) genomes.
2. Run the **MET_ANNOT** pipeline to annotate the HQNR genomes.
3. Generate `.tsv` summary output for the HQNR genomes.

### First time user

- Docker installation
    - In the calling script `run_pipedm.py`, edit the 7-9 path variables at the top of the script. If a particular program will not be used, provide any valid path on the host system.

## Evaluate genome set

1. Ensure that all dependencies for your version are installed.
2. Navigate to a directory where you would like to initialize this project.
3. Copy the default config file from `Sample/Config` for your installation to the project directory and rename using `cp /path/to/Sample/Config/MET_EVAL.ini /path/to/project_dir/Example_eval.ini`
4. Make edits as needed - add flags, etc. The default values correspond to values used in testing.
    1. If you do not wish to run a particular optional section of the pipeline, comment out its corresponding region in the config file. See `MET_EVAL.md` for more specific info regarding creating a working pipeline.
    2. **Docker installation** - do not edit any of the PATH, DATA, or DATA\_DICT locations that are listed in the config file. Only change flags and filters as needed.
    3. **Source code installation** - ensure that all PATH, DATA, and DATA\_DICT variables are valid, and adjust flags and filters as needed.
5. Run the evaluation suite using the command:
	1. `pipedm -c Example_eval.ini -d /path/to/Example/genomes/ -o Example -b ExampleSet MET_EVAL 2>eval.log`
	2. This will run the `MET_EVAL` pipeline on the genome set and generate an output directory named `Example`. The **BioMetaDB** project will be named `ExampleSet`, overriding any name that is present in the config file. Omit this argument if desired. Log statements will be saved to `eval.log`.
	3. See `MET_EVAL.md` for more specific info regarding output and runtime.

## Query the dataset for high quality, non-redundant genomes

1. From the command line, generate a simple summary of the evaluation pipeline:
	1. `dbdm -c ExampleSet SUMMARIZE`
	2. This will display a summary of the database to the screen.
2. Run the following query to display only high-quality genomes. Use the `-w` flag to output the matching high quality genomes:
	1. `dbdm -c ExampleSet -t evaluation -q "is_non_redundant == True AND is_complete == TRUE AND is_contaminated == FALSE" -w HQNR SUMMARIZE`
	2. Any genomes that are non-redundant and of sufficient user-set quality will be stored in `HQNR/`.

## Annotate the HQNR genomes

1. Copy the default config file from `Sample/Config` for your installation to the project directory and rename using `cp /path/to/Sample/Config/MET_ANNOT.ini /path/to/project_dir/Example_annot.ini`
2. If your dataset contains genomes for archaea or gram+ bacteria, generate a `type_file` that includes these genomes. See `MET_ANNOT.md` for more information.
3. Make edits as needed - add flags, etc. The default values correspond to values used in testing.
	1. If you do not wish to run a particular optional section of the pipeline, comment out its corresponding region in the config file.
    2. **Docker installation** - do not edit any of the PATH, DATA, or DATA\_DICT locations that are listed in the config file. Only change flags and filters as needed.
    3. **Source code installation** - ensure that all PATH, DATA, and DATA\_DICT variables are valid, and adjust flags and filters as needed.
3. Run the annotation suite using the command - include `-t type_file.list` if needed:
	1. `pipedm -c Example_annot.ini -d /path/to/HQNR/ -o Example -b ExampleSet MET_ANNOT 2>annot.log`
	2. This will run the `MET_ANNOT` pipeline on the HQNR genome set and update the output directory `Example`. It will also update the **BioMetaDB** project `ExampleSet`. Log statements will be saved to `annot.log`.
	3. See `MET_ANNOT.md` for more specific info regarding output and runtime.

## Generate a summary `.tsv` file of all annotations for proteins and print annotated set to file

1. Two different summaries exist for the `MET_ANNOT` pipeline.
2. The `functions` table contains summary results of the Peptidase and BioData annotation suites (see `MET_ANNOT.md` for more info).
3. A database table exists with raw annotations for each genome.
4. Since a database table exists per genome, this summary is best done using a bash command
	1. `for f in ExampleSet/classes/*; do dbdm -c ExampleSet -f ${basename "$f" .json} -x ${basename "$f" .json}.tsv SUMMARIZE`
5. A similar command can be used to output all proteins with annotations. Note that the table `functions` will output contigs instead of proteins, and that `virsorter` data will also be output by contig.
	1. `for f in ExampleSet/classes/*; do dbdm -c ExampleSet -f ${basename "$f" .json} -w ${basename "$f" .json} SUMMARIZE`

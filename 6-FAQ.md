Run into some trouble? This wiki page describes some common issues that may occur when using **MetaSanity**.

### Q: How do I update **MetaSanity**?
Download the updated `install.py` script:

`wget https://raw.githubusercontent.com/cjneely10/MetaSanity/master/install.py -O install.py`

Move this script to the directory containing your MetaSanity installation.

<pre><code>installation_location/
    MetaSanity/
    install.py</code></pre>

MetaSanity v1.1.1 update and onward will retain data directories that were provided in the prior installation. Check your new `MetaSanity.py` script to ensure that the locations match the former script, which has been renamed to `MetaSanity.py.prior`.

Run the install script from the python environment in which you first installed **MetaSanity** by using `python3 install.py` for the Docker installation, or `python3 install.py -s sourcecode_installation` for the source code installation.

### Q: Why does the program seem to stall during the initial sequence reformatting?

A: Parsing fasta files becomes incredibly slow when the individual fasta records are very long (>15 MBp). Consider splitting very long records into smaller sequences - for example, by breaking scaffolds. This slowdown will be addressed in the next update.

### Q: Why do the names of my fasta sequences get changed?

A: Certain annotation software suites require fasta ids that are &le; 20 characters long. If this is an issue, users are advised to adjust fasta record ids prior to running **MetaSanity**. Note that descriptions are also omitted by default. The next update will allow for ids of any length and will integrate initial descriptions into output fasta records.

### Q: I created a config file and tried to run `FuncSanity`, but not all of the pipe sections in my config file ran properly. What happened?

A: Two different kinds of errors may occur from the config file:

1. An error message regarding a PATH variable prints to the screen. This issue only occurs on the source code installation (or if PATH variables were modified in the Docker installation), and is due to a program not existing for the specified variable. Use the bash command `which [program_name]` to identify the proper location of the PROGRAM that failed and try again.
2. A pipe does not run. If a required section is missing from a particular pipe section of the config file, then the pipe will not run. The remaining valid pipe sections will be used to create the annotation pipeline. Ensure that all portions of the pipe sections are present and try again (see the sample config files that are packaged with this installation).

### Q: CheckM failed when I ran `PhyloSanity`, but its database location is correctly set in my installation. It seems to stop midway through - why?

A: CheckM allows for multithreading, and users must take care to set the number of threads they will launch to be less than or equal to the number of genomes they plan to analyze. Users should also be wary when using `pplacer_threads`, as these increase the overall memory footprint tremendously.

### Q: I completed the `FuncSanity` pipeline and attempted to generate summaries of my results, but I only got output to the screen. What happened?

A: Most likely you did not provide a table name when you requested the summary. The `SUMMARIZE` commands print database table metadata to screen by default. Ensure that you pass `-t <table-name>` in your `SUMMARIZE` command to save tsv and fasta files.

### Q: I ran `FuncSanity` with the `--prokka` flag, but I got a bunch of errors and the pipeline crashed. What could be the issue?

A: Check that the `PROKKA` section of your pipeline's config file is not missing or commented out. If using PROKKA gene calls in the remaining downstream analysis, then users must ensure that the corresponding section is valid in the config file.

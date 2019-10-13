**MetaSanity** is available as a docker image and as source code. The docker image requires that several necessary database files are downloaded on the user's system and that the files are accessible by the user.
A script is available to automate this database download process.

## Installation
Download the install script from this repository.

`wget https://raw.githubusercontent.com/cjneely10/MetaSanity/master/install.py`

### Python virtual environment
This script requires `python3` with the `argparse` and `wheel` packages installed. `wget`, `git`, `sed`, and `pip3` are also required. Users are recommended to install **MetaSanity** within a separate python virtual environment, as packages within this software may conflict with existing package installations.

Create the environment and give it an appropriate name. For example, to create an environment named "metasanity", run `python3 venv metasanity`. Conda environments may be used in a similar manner.

Once created, initiate the python virtual environment using `source /path/to/metasanity/bin/activate`.

### Install script

Run the install script to download **MetaSanity**. For example, `python3 install.py`.
Users are strongly advised to use the docker version of this software. However, source code users may install MetaSanity using `python3 install.py -s sourcecode_installation`

<pre><code>usage: install.py [-h] [-s SECTIONS] [-t DOWNLOAD_TYPE] [-v VERSION]

Download MetaSanity package

optional arguments:
  -h, --help            show this help message and exit
  -s SECTIONS, --sections SECTIONS
                        Comma-separated list to download.
                        Select from: docker_installation,sourcecode_installation,docker_image,sourcecode,biometadb,scripts
                        (def docker_installation)
  -t DOWNLOAD_TYPE, --download_type DOWNLOAD_TYPE
                        Download type for scripts. Select from: Docker,SourceCode (def Docker)
  -v VERSION, --version VERSION
                        Version to download. (def v1.1)</code></pre>

The `install.py` script may now be deleted.
Change directory into the MetaSanity download location. For example, `cd MetaSanity`.

### Download script

**MetaSanity** relies on a series of databases to compute its evaluation and annotation pipelines.

The script `download-data.py` in the program package is available to easily download all needed database files into the **MetaSanity** installation.
Run the script to download all required databases. For example, `python3 download-data.py`. This will download and extract ~46GB of database files into the **MetaSanity** directory.

<pre><code>usage: download-data.py [-h] [-d DATA] [-o OUTDIR]

Download required MetaSanity data
Select from: gtdbtk,checkm,kofamscan,peptidase,virsorter

optional arguments:
  -h, --help            show this help message and exit
  -d DATA, --data DATA  Comma-separated list (no spaces) of databases to download, default all
  -o OUTDIR, --outdir OUTDIR
                        Directory for storing database files, default databases</code></pre>

Users may elect only to download a subset of these databases. For example, `./download-data.py -d kofamscan,peptidase,virsorter` will only download databases that are used in the `FuncSanity` pipeline. Similarly, `./download-data.py -d gtdbtk,checkm` will only download databases that are used in the `PhyloSanity` pipeline. Database availability is subject to the discretion of each program's hosting institution.

### Linking install to downloads

The `install.py` script determines the installation directory and sets its value in `MetaSanity.py`.
Condirm that the variable `DOWNLOAD_DIRECTORY` is the location of the program installation. For example, `DOWNLOAD_DIRECTORY = "/path/to/MetaSanity"`. This portion of your script should resemble the following screenshot.

![](https://github.com/cjneely10/MetaSanity/raw/master/images/metasanity-1.png)

Users that elect to use the SourceCode should also provide a valid location of their [built](https://github.com/cjneely10/MetaSanity/wiki/7-SourceCode-Installation) installation by changing the value of the variable `PIPEDM_PATH` to be the installation location, e.g. `PIPEDM_PATH = "/path/to/MetaSanity/pipedm.py"`.

Finally, users who have database files stored in separate directories should update these values as needed in the `MetaSanity.py` script.

### Recommended programs
**MetaSanity** can integrate additional software into its pipeline. However, users will need to adjust certain variables in these programs' installations. As such, we recommend that users download clean versions of these softwares and store them in their **MetaSanity** program installation directory.

In the `MetaSanity.py` script, provide locations of binaries for any optional programs, such as RNAmmer, Interproscan, etc. Follow the instructions below to configure these programs' binaries. Note that these programs may require users to accept additional licenses.
If a particular program will not be used, leave the default value, or provide any valid path on the host system.

- [SignalP4.1](http://www.cbs.dtu.dk/cgi-bin/sw_request?signalp+4.1) may optionally be installed.
    - Accept the user-agreement and download, following the website's installation instructions.
    - Open the script using `nano /path/to/signalp-4.1/signalp`.
    - Replace the line that starts with `$ENV{SIGNALP}` with `$ENV{SIGNALP} = '/home/appuser/signalp';`.
    - Your script should resemble the following screenshot

    ![](https://github.com/cjneely10/MetaSanity/raw/master/images/signalp-installation-docker.png)
- [RNAmmer1.2](http://www.cbs.dtu.dk/cgi-bin/nph-sw_request?rnammer) may optionally be installed
    - Accept the user-agreement and download, following the website's installation instructions.
    - Open the script using `nano /path/to/rnammer-1.2.src/rnammer`.
    - Replace the line that start with `my $INSTALL_PATH` with `my $INSTALL_PATH = "/home/appuser/rnammer";`.
    - Replace the lines that starts with `$HMMSEARCH_BINARY` with `$HMMSEARCH_BINARY = "/usr/bin/hmmsearch";`.
    - This section of your script should resemble the following screenshot

    ![](https://github.com/cjneely10/MetaSanity/raw/master/images/rnammer-1.png)
    - Replace lines 94 and 95 (assigning `$TEMP_WORKING_DIR`) with the single line `$TEMP_WORKING_DIR = "/home/appuser/rnammer_tmp/";`.
    - This section of your script should resemble the following screenshot

    ![](https://github.com/cjneely10/MetaSanity/raw/master/images/rnammer-2.png)
- InterProScan-5.36-75.0 may optionally be installed.
    - `wget ftp://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5.36-75.0/interproscan-5.36-75.0-64-bit.tar.gz`
    - Optional Panther database download instructions are available [here](https://github.com/ebi-pf-team/interproscan/wiki/HowToDownload).
    - The precalculated match lookup is not supported. Change the line 239 in `interproscan.properties` to be `precalculated.match.lookup.service.url=`, or include the flag `--disable-precalc` when incorporating InterProScan in the **FuncSanity** workflow.

### Linking install to downloads

In the `MetaSanity.py` script, change the values of the variables `INTERPROSCAN_FOLDER`, `SIGNALP_FOLDER`, and `RNAMMER_FOLDER` to be the location of each of the above programs. 

For example, navigate to the directory containing the `signalp-4.1` installation and run `pwd`. Copy this path and replace the SIGNALP_FOLDER location with this value. This portion of your script should resemble the following screenshot.

![](https://github.com/cjneely10/MetaSanity/raw/master/images/metasanity-2.png)

### Optional installation
Add an alias to the user's `.bashrc` file to easily call the program. Also, add an alias for accessing **BioMetaDB**, the SQL interface behind **MetaSanity**.

`alias MetaSanity="python3 /path/to/MetaSanity/MetaSanity.py"`

`alias dbdm="python3 /path/to/MetaSanity/BioMetaDB/dbdm.py"`

Restart the bash session to initialize this change.

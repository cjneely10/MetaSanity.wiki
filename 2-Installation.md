**MetaSanity** is available as a docker image and as source code. The docker image requires that several necessary database files are downloaded on the user's system and that the files are accessible by the user.
A script is available to automate this database download process.

The source code works with existing installations of the program dependencies, and thus is most useful for users working on systems on which most or all are already installed.

This wiki will address the installation of the Docker version of **MetaSanity**.

## Docker Installation
Download the install script from this repository.

`wget https://raw.githubusercontent.com/cjneely10/MetaSanity/master/install.py && chmod +x install.py`

Create a conda or python virtual environment, if desired.
This script requires `python3` and the `argparse` package. `wget`, `git`, `docker`, and `pip` are also required.
Run the install script to download **MetaSanity**. For example, `./install.py`.

<pre><code>usage: install.py [-h] [-o OUTDIR] [-v VERSION]

Download MetaSanity package

optional arguments:
  -h, --help            show this help message and exit
  -o OUTDIR, --outdir OUTDIR
                        Location to which to download MetaSanity package, default MetaSanity
  -v VERSION, --version VERSION
                        Default: docker</code></pre>

The `install.py` script may now be deleted.
Change directory into the MetaSanity download location. For example, `cd MetaSanity`.

The script `download-data.py` in the program package is available to easily download all needed database files.
For example, `./download-data.py`. This will download and extract ~46GB of database files.

<pre><code>usage: download-data.py [-h] [-d DATA] [-o OUTDIR]

Download required MetaSanity data
Select from: gtdbtk,checkm,kofamscan,peptidase,virsorter

optional arguments:
  -h, --help            show this help message and exit
  -d DATA, --data DATA  Comma-separated list (no spaces) of databases to download, default all
  -o OUTDIR, --outdir OUTDIR
                        Directory for storing database files, default 'databases'</code></pre>

In the `MetaSanity.py` script, change the value of the variable `DOWNLOAD_DIRECTORY` to be the location of the database download. For example, `DOWNLOAD_DIRECTORY = "/path/to/MetaSanity/databases"`.

### Recommended programs
Provide locations of binaries for any optional programs, such as RNAmmer, Interproscan, etc. Follow the instructions below to configure these programs' binaries. Note that these programs may require users to accept additional licenses.
If a particular program will not be used, leave the default value, or provide any valid path on the host system.

- [signalp](http://www.cbs.dtu.dk/cgi-bin/nph-sw_request?signalp) may optionally be installed.
    - Install if using Peptidase determining step of the pipeline. Accept the user-agreement and download, following the website's installation instructions.
    - In the `signalp` script in the signalp-4.1 folder, edit the full path to the signalp-4.1 directory to be `/home/appuser/signalp`.
- [RNAmmer](http://www.cbs.dtu.dk/cgi-bin/nph-sw_request?rnammer) may optionally be installed
    - In the `rnammer` script in the rnammer-1.2.src folder, edit the `$INSTALL_PATH` variable to equal `/home/appuser/rnammer`.
    - Change the `$HMMSEARH_BINARY` variable to equal `/usr/bin/hmmsearch`.
    - Change the `$PERL` variable to equal `/usr/bin/hmmsearch`.
    - Replace lines 94 and 95 (assigning `$TEMP_WORKING_DIR`) with `$TEMP_WORKING_DIR = "/home/appuser/rnammer_tmp/";`
- [InterProScan](https://github.com/ebi-pf-team/interproscan/wiki/HowToDownload) may optionally be installed.
    - Ensure that the java path variable in `interproscan.sh` reads as `/usr/bin/java`.

### Optional installation
Add an alias to the user's `.bashrc` file to easily call the program. Also, add an alias for accessing **BioMetaDB**, the SQL interface behind **MetaSanity**.

`alias MetaSanity="python3 /path/to/MetaSanity/MetaSanity.py"`

`alias dbdm="python3 /path/to/MetaSanity/BioMetaDB/dbdm.py"`

Restart the bash session to initialize this change.

### Data dependencies
Below are simplified instructions for downloading, extracting, and preparing all required databases for users who do not wish to use the download script. See each program's main website for additional instructions. When configuring `MetaSanity.py`, edit each path variable individually with the location of each database on the file system.

- [GTDBtk](https://github.com/Ecogenomics/GTDBTk)
    - Download and extract the `.tar.gz`.
    - `wget https://data.ace.uq.edu.au/public/gtdb/data/releases/release89/89.0/gtdbtk_r89_data.tar.gz`
    - `tar -xzf gtdbtk_r89_data.tar.gz`
- [CheckM](https://data.ace.uq.edu.au/public/CheckM_databases/)
    - Download and extract the `.tar.gz` file.
    - `wget https://data.ace.uq.edu.au/public/CheckM_databases/checkm_data_2015_01_16.tar.gz`
    - `tar -xzf checkm_data_2015_01_16.tar.gz`
- [kofamscan](ftp://ftp.genome.jp/pub/db/kofam/)
    - Download `ko_list.gz` and `profiles.tar.gz` and extract to its own directory.
    - `wget ftp://ftp.genome.jp/pub/db/kofam/profiles.tar.gz`
    - `tar -xzf profiles.tar.gz`
    - `wget ftp://ftp.genome.jp/pub/db/kofam/ko_list.gz`
    - `gunzip ko_list.gz`
- Peptidase
    - A single directory must contain the following database files:
        - dbCAN hmm profiles, available [here](http://csbl.bmb.uga.edu/dbCAN/download.php)
        - MEROPS hmm profiles, available [here](https://www.dropbox.com/s/8pskp3hlkdnt6zm/MEROPS.pfam.hmm?dl=0)
        - [`merops-as-pfams.txt`](https://github.com/cjneely10/MetaSanity/blob/master/Sample/Data/merops-as-pfams.txt)
- [VirSorter](https://github.com/simroux/VirSorter)
    - `cd [virsorter-folder]`
    - `wget https://zenodo.org/record/1168727/files/virsorter-data-v2.tar.gz`
    - `tar -xzf virsorter-data-v2.tar.gz`

## Source Code Installation

The dependency list for this installation is somewhat lengthy. Below are simplified instructions for downloading and installing each dependency. See each program's main website for additional instructions.

### Dependencies

- Python &ge; 3.5
    - `sudo apt-get -y install python3.5 && sudo apt-get -y install python3-venv python3-pip && pip3 install --upgrade pip`
- Python 2
    - `sudo apt-get -y install python2.7 && sudo apt-get -y install python-pip && pip install --upgrade pip`
- Python packages
    - Cython
    - argparse
    - configparser
    - luigi
    - pandas
    - `sudo pip3 install Cython argparse configparser luigi pandas`
- External programs and their dependencies
    - [BioMetaDB](https://github.com/cjneely10/BioMetaDB)
        - Clone the program from Github and follow the directions on the README page to install **BioMetaDB**.
    - [**PhyloSanity**](https://github.com/cjneely10/MetaSanity/wiki/Usage)
        - [CheckM](https://github.com/Ecogenomics/CheckM)
            - `HMMER`, `prodigal`, and `pplacer` are required to be on the user's system path. Uses Python2.7 to run.
            - Use `checkm data setRoot` on precalulated data files, available through the `CheckM` website.
            - `pip2.7 install numpy scipy checkm-genome`
            - Given the python requirement, this program is best contained within a separate python environment.
        - [GTDBtk](https://github.com/Ecogenomics/GTDBTk)
            - `Prodigal`, `HMMER`, `pplacer`, `FastANI`, `FastTree` are required to be on the system path. Uses Python2.7 to run.
            - From website - "GTDB-Tk requires an environmental variable named GTDBTK_DATA_PATH to be set to the directory containing the data downloaded from https://data.ace.uq.edu.au/public/gtdbtk/."
            - `pip2.7 install dendropy future matplotlib numpy scipy gtdbtk`
            - Given the python requirement, this program is best contained within a separate python environment.
        - [FastANI](https://github.com/ParBLiSS/FastANI)
            - Clone the program from Github and follow the directions within its `INSTALL.txt` file to compile.
    - [**FuncSanity**](https://github.com/cjneely10/MetaSanity/wiki/Usage)
        - [diamond](https://github.com/bbuchfink/diamond)
            - Download and extract the binary from the Github page
        - Prodigal
            - `sudo apt-get install prodigal`
        - [kofamscan](https://www.genome.jp/tools/kofamkoala/)
            - This program requires database files and program binaries to be configured. [This github](https://taylorreiter.github.io/2019-05-11-kofamscan/), along with the program's README files, explains how to configure `kofamscan`.
        - [BioData/KEGGDecoder](https://github.com/bjtully/BioData)
            - `python3 -m pip install KEGGDecoder`
            - Also, clone or download the `BioData` repository.
        - [InterProscan](https://github.com/ebi-pf-team/interproscan/wiki/HowToDownload)
            - Download and extract the InterProScan program and PANTHER models, following the directory scheme that is provided on the `interproscan` program website.
        - [PROKKA](https://github.com/tseemann/prokka)
            - `sudo apt-get install libdatetime-perl libxml-simple-perl libdigest-md5-perl git default-jre bioperl`
            - `sudo cpan Bio::Perl`
            - `git clone https://github.com/tseemann/prokka.git $HOME/prokka`
                - Can install in a different place than `$HOME` if desired.
            - `$HOME/prokka/bin/prokka --setupdb`
            - [RNAmmer](http://www.cbs.dtu.dk/cgi-bin/nph-sw_request?rnammer) may optionally be installed
        - [VirSorter](https://github.com/simroux/VirSorter)
            - **MetaSanity** uses the Docker v1.0.5 version of `virsorter`.
            - Download and extract the required databases that are listed on the program's website.
            - Run `docker pull simroux:virsorter:v1.0.5`.
        - [psortb](https://hub.docker.com/r/brinkmanlab/psortb_commandline)
            - The commandline version of `psortb` is used in **MetaSanity**.
            - `sudo docker pull brinkmanlab/psortb_commandline:1.0.2`
            - Download the run script and change its file permissions
            - `wget https://raw.githubusercontent.com/brinkmanlab/psortb_commandline_docker/master/psortb && chmod +x psortb`
        - [signalp](http://www.cbs.dtu.dk/cgi-bin/nph-sw_request?signalp)
            - Install if using Peptidase pipeline. Accept the user-agreement and download, following the website's installation instructions
        - hmmer
            - `sudo apt-get install hmmer`
        - Required Data:
            - dbCAN hmm profiles, available [here](http://csbl.bmb.uga.edu/dbCAN/download.php)
            - MEROPS hmm profiles, available [here](https://www.dropbox.com/s/8pskp3hlkdnt6zm/MEROPS.pfam.hmm?dl=0)
            - [`merops-as-pfams.txt`](https://github.com/cjneely10/MetaSanity/blob/master/Sample/Data/merops-as-pfams.txt)

### Program installation

Install **MetaSanity** by cloning and building the project repository

- Clone or download this repository
- `cd /path/to/MetaSanity`
- `python3 setup.py build_ext --inplace`
- `export PYTHONPATH=/path/to/MetaSanity:$PYTHONPATH`
- `alias MetaSanity="/path/to/MetaSanity/pipedm.py"`

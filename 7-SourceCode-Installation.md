**MetaSanity** is available for download as a source code version. The source code works with existing installations of the program dependencies, and thus is most useful for users working on systems on which most or all are already installed.

This wiki will address most of the steps for installing the source code version of MetaSanity. These steps must be completed in addition to the steps provided in the [installation wiki](https://github.com/cjneely10/MetaSanity/wiki/2-Installation).

### Data dependencies
Below are simplified instructions for downloading, extracting, and preparing all required databases. See each program's main website for additional instructions. When configuring `MetaSanity.py`, edit each path variable individually with the location of each database on the file system.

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
        - dbCAN hmm profiles, available [here](http://csbl.bmb.uga.edu/dbCAN2/download.php)
        - MEROPS hmm profiles, available [here](https://www.dropbox.com/s/8pskp3hlkdnt6zm/MEROPS.pfam.hmm?dl=0)
        - [`merops-as-pfams.txt`](https://github.com/cjneely10/MetaSanity/blob/master/Sample/Data/merops-as-pfams.txt)
- [VirSorter](https://github.com/simroux/VirSorter)
    - `cd [virsorter-folder]`
    - `wget https://zenodo.org/record/1168727/files/virsorter-data-v2.tar.gz`
    - `tar -xzf virsorter-data-v2.tar.gz`

## Source Code Installation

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

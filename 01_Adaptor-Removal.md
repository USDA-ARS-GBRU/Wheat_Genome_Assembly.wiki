Some contaminant sequences from adapters used in library preparation may remain after generation of HiFi circular consensus sequences (CCS). Removal of these contaminant sequences should be done prior to contig assembly. This was done using HiFiAdapterFilt: [https://github.com/sheinasim/HiFiAdapterFilt](https://github.com/sheinasim/HiFiAdapterFilt)

CERES file path: */project/gbru_wheat/RawData-AGS2000/run-remove-adapters.sh*

Script:

`#!/bin/sh`

`#SBATCH --job-name="HiFiAdaptFilt_v1"`

`#SBATCH -p mem`

`#SBATCH --mem=0`

`#SBATCH -n 8`

`#SBATCH --mail-user=dmmille7@ncsu.edu`

`#SBATCH --mail-type=END`

`#SBATCH --mail-type=FAIL`

`#SBATCH --output="%x_%j.o" # job standard output file (%j replaced by job id)`

`#SBATCH --error="%x_%j.e" # job standard error file (%j replaced by job id)`



`module load bamtools blast+`

`# Set paths to the software executable and then to the DB where you put the software`

`export PATH=$PATH:/home/daniela.miller/HiFiAdapterFilt`

`export PATH=$PATH:/home/daniela.miller/HiFiAdapterFilt/DB`

`sh hifiadapterfilt.sh -p m*43 -t 8`
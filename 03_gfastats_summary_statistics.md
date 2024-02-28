Asssembly summary statistics were computed using gfastats: [https://github.com/vgl-hub/gfastats/tree/main/instructions](https://github.com/vgl-hub/gfastats/tree/main/instructions)



CERES file path:
*/project/gbru_wheat/Assemblies-AGS2000/run-gfastats-final-assembly.sh*


Script:

`#!/bin/bash`


`#SBATCH --time=02:00:00   # walltime limit (HH:MM:SS)`

`#SBATCH --nodes=1   # number of nodes`

`#SBATCH --ntasks-per-node=40   # 8 processor core(s) per node X 2 threads per core`

`#SBATCH --mem=0`

`#SBATCH --partition=mem-low`

`#SBATCH --job-name="gfastats"`

`#SBATCH --mail-user=dmmille7@ncsu.edu`

`#SBATCH --mail-type=END`

`#SBATCH --mail-type=FAIL`

`#SBATCH --output="gfatstats_final_AGS2000_NCBI_%j.out"`

`#SBATCH --error="gfatstats_final_AGS2000_NCBI_%j.err" `

`# LOAD MODULES, INSERT CODE, AND RUN YOUR PROGRAMS HERE`

`#run gfastats`

`#/home/daniela.miller/gfastats/build/bin/gfastats /project/gbru_wheat/Assemblies-Hilliard/*.fasta --seq-report `

`echo run gfastats`

`date`

`/home/daniela.miller/gfastats/build/bin/gfastats ./NCBI_fasta_AGS2000/Triticum_aestivum_AGS2000.fasta --stats`

`echo complete`

`date`

`echo using gfastats version`

`/home/daniela.miller/gfastats/build/bin/gfastats --version`

`echo run samtools faidx`

`date`

`module load samtools`

`samtools faidx ./NCBI_fasta_AGS2000/Triticum_aestivum_AGS2000.fasta`

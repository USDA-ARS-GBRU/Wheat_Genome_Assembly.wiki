A reference-guided scaffolding approach was used to generate a pseudomolecule-scale assembly using RagTag: [https://github.com/malonge/RagTag](https://github.com/malonge/RagTag)

CERES file path: 

AGS2000: 

Hilliard: */90daydata/gbru_wheat/ragtag/run-qryHilliarda3-refAttraktion.sh*

Script:

#!/bin/bash

#SBATCH --job-name="ragtagHA" 
#SBATCH -N 1
#SBATCH -n 16
#SBATCH --mem=200G
#SBATCH -p short
#SBATCH --time=2-00:00:00
#SBATCH --mail-user=dmmille7@ncsu.edu   # email address
#SBATCH --mail-type=END
#SBATCH --mail-type=FAIL
#SBATCH --output="qryHilliarda3-refAttraktion-%j.out"
#SBATCH --error="qryHilliarda3-refAttraktion-%j.err"

module load ragtag/2.1.0


# transfer input files
echo copy files
date

#cp reference fasta
#cp /project/gbru_wheat/comparison-assemblies/Attraktion/Attraktion_chr_reordered.fasta .

#cp query fasta
#cp /90daydata/gbru_wheat/hifiasm14/Hilliard-assemblies/trim10default/Hifiasm18_Hilliarda3_trim10default.asm.bp.p_ctg.fasta ./Hilliarda3.hifiasm.contig.fasta
# also save a copy of new contig assembly to project directory !
#cp /90daydata/gbru_wheat/hifiasm14/Hilliard-assemblies/trim10default/Hifiasm18_Hilliarda3_trim10default.asm.bp.p_ctg.fasta /project/gbru_wheat/Assemblies-Hilliard/Hilliarda3.hifiasm.contig.fasta



# run RagTag scaffolding 
echo begin running RagTag ~
date

ragtag.py scaffold --mm2-params '-I 200g -x asm5' -t ${SLURM_NTASKS} -u -o ./qryHilliarda3-refAttraktion-redo-output Attraktion_chr_reordered.fasta Hilliarda3.hifiasm.contig.fasta

echo RagTag complete!
date



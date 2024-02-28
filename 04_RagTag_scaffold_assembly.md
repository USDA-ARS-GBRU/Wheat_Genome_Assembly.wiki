A reference-guided scaffolding approach was used to generate a pseudomolecule-scale assembly using RagTag: [https://github.com/malonge/RagTag](https://github.com/malonge/RagTag)

CERES file path: 

AGS2000: */90daydata/gbru_wheat/ragtag/run-qryAGS2000a4-refAttraktion-1B1R-swap.sh*

Hilliard: */90daydata/gbru_wheat/ragtag/run-qryHilliarda3-refAttraktion.sh*

Script:

`#!/bin/bash`

`#SBATCH --job-name="ragtagAA" `

`#SBATCH -N 1`

`#SBATCH -n 16`

`#SBATCH --mem=200G`

`#SBATCH -p short`

`#SBATCH --time=2-00:00:00`

`#SBATCH --mail-user=dmmille7@ncsu.edu   # email address`

`#SBATCH --mail-type=END`

`#SBATCH --mail-type=FAIL`

`#SBATCH --output="qryAGS2000a4-ref1B1RswapAttraktion-%j.out"`

`#SBATCH --error="qryAGS2000a4-ref1B1RswapAttraktion-%j.err"`

`module load ragtag/2.1.0`


`# transfer input fastas to TMPDIR`
`#echo copy files`

`#date`

`#cp reference fasta`

`cp /project/gbru_wheat/comparison-assemblies/Attraktion_1B1R_swap_1B.fa .`

`#cp AGS2000a1 query fasta`

`cp /90daydata/gbru_wheat/hifiasm14/AGS2000-assemblies/trim18default/Hifiasm18_AGS2000a4_trim18default.asm.bp.p_ctg.fasta .`


`# run RagTag scaffolding`

`echo begin running RagTag ~`

`date`


`#cd $TMPDIR`

`ragtag.py scaffold --mm2-params '-I 200g -x asm5' -t ${SLURM_NTASKS} -u -o ./qryAGS2000a4-refAttraktion-1B1R-swap-output 
Attraktion_1B1R_swap_1B.fa Hifiasm18_AGS2000a4_trim18default.asm.bp.p_ctg.fasta`
															    
`#rsync -av qryAGS2000a4-refAttraktion-1B1R-swap-output /90daydata/gbru_wheat/ragtag/`


`echo RagTag complete!`

`date`

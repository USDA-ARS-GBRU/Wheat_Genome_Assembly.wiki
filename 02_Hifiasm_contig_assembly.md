Contigs were assembled for each assembly using haplotype-aware assembler Hifiasm (v0.18): [https://github.com/chhylp123/hifiasm](https://github.com/chhylp123/hifiasm)

CERES file path: 

AGS2000: */90daydata/gbru_wheat/hifiasm14/AGS2000-assemblies/trim18default/run-hifiasm-AGS2000-trim.sh*

Hilliard: */90daydata/gbru_wheat/hifiasm14/Hilliard-assemblies/trim10default/run-hifiasm-Hilliard-trim.sh*

Script:

`#!/bin/bash`

`#SBATCH --job-name="hifiAGS2000"     #name of the job submitted`

`#SBATCH -p mem`

`#SBATCH -A gbru_wheat`

`#SBATCH -N 1                  #number of nodes in this job`

`#SBATCH -n 40                 #number of cores/tasks in this job, you get all 20 cores with 2 threads per`

`#SBATCH -t 7-00:00:00         #time allocated for this job hours:mins:seconds`

`#SBATCH --mem=1530000M        #request all memory on node`

`#SBATCH --mail-user=dmmille7@ncsu.edu #email address`

`#SBATCH --mail-type=BEGIN`

`#SBATCH --mail-type=END`

`#SBATCH --mail-type=FAIL`

`#SBATCH -o "stdout_hifi_AGS2000_18cells.%j.%N"`

`#SBATCH -e "stderr_hifi_AGS2000_18cells.%j.%N"`

`module load bbtools`

`#module load hifiasm/0.14`

`module load hifiasm/0.18.9`

`date`

`sample=AGS2000a4`

`run=trim18default`


`echo Running $sample HiFiASM assembly`

`#need to list all 18 fastq.gz files at the end of this line`

`hifiasm -o Hifiasm18_"$sample"_"$run".asm -t 38 /project/gbru_wheat/RawData-AGS2000/m54334Ue_211218_161122.hifi_reads.filt.fastq.gz /project/gbru_wheat/RawData-AGS2000/m54334Ue_211220_030745.hifi_reads.filt.fastq.gz /project/gbru_wheat/RawData-AGS2000/m54334Ue_211223_192221.hifi_reads.filt.fastq.gz /project/gbru_wheat/RawData-AGS2000/m54334Ue_211225_061619.hifi_reads.filt.fastq.gz /project/gbru_wheat/RawData-AGS2000/m54334Ue_211226_153416.hifi_reads.filt.fastq.gz /project/gbru_wheat/RawData-AGS2000/m54334Ue_211228_010109.hifi_reads.filt.fastq.gz /project/gbru_wheat/RawData-AGS2000/m54334Ue_211229_202923.hifi_reads.filt.fastq.gz /project/gbru_wheat/RawData-AGS2000/m54334Ue_211231_055510.hifi_reads.filt.fastq.gz /project/gbru_wheat/RawData-AGS2000/m54334Ue_220101_151528.hifi_reads.filt.fastq.gz /project/gbru_wheat/RawData-AGS2000/m54334Ue_220103_003114.hifi_reads.filt.fastq.gz /project/gbru_wheat/RawData-AGS2000/m54334Ue_220107_181254.hifi_reads.filt.fastq.gz /project/gbru_wheat/RawData-AGS2000/m54334Ue_220109_050637.hifi_reads.filt.fastq.gz /project/gbru_wheat/RawData-AGS2000/m54334Ue_220110_160455.hifi_reads.filt.fastq.gz /project/gbru_wheat/RawData-AGS2000/m64310e_211210_053314.hifi_reads.filt.fastq.gz /project/gbru_wheat/RawData-AGS2000/m64310e_220103_200622.hifi_reads.filt.fastq.gz /project/gbru_wheat/RawData-AGS2000/m64310e_220105_052934.hifi_reads.filt.fastq.gz /project/gbru_wheat/RawData-AGS2000/m64310e_220106_144628.hifi_reads.filt.fastq.gz /project/gbru_wheat/RawData-AGS2000/m64310e_220108_000406.hifi_reads.filt.fastq.gz`

`echo Assembly complete!`

`date`

`echo Using hifiasm version:`

`hifiasm --version`

`####Convert gfa to fasta`

`echo Convert gfa to fasta`

`awk '/^S/{print ">";print }' Hifiasm18_"$sample"_"$run".asm.bp.p_ctg.gfa > Hifiasm18_"$sample"_"$run".asm.bp.p_ctg.fasta`

`awk '/^S/{print ">";print }' Hifiasm18_"$sample"_"$run".asm.bp.a_ctg.gfa > Hifiasm18_"$sample"_"$run".asm.bp.a_ctg.fasta`

`date`


Quality control using coverage analysis was done using raw input sequence data for a given sample mapped against the completed scaffold assembly as a reference. The read mapping was done using minimap2: 

CERES file path:

AGS2000: */90daydata/gbru_wheat/minimap2/AGS2000a5-PBreads/run_minimap2_all.sh*

Hilliard: */90daydata/gbru_wheat/minimap2/Hilliarda4-PBreads/run_minimap2_all.sh*

Script:

`#!/bin/bash`

`#SBATCH -N 1`

`#SBATCH -n 32`

`#SBATCH --mem=0`

`#SBATCH -p priority --qos=gbru`

`#SBATCH --job-name="minimap2"`

`#SBATCH --output="std_minimap2_AGS2000a5-%j.out" # job standard output file (%j replaced by job id)`

`#SBATCH --error="std_minimap2_AGS2000a5-%j.err" # job standard error file (%j replaced by job id)`


`module load samtools `

`module load minimap2`



`sample=aln1`

`inputreads=m54334Ue_211218_161122.hifi_reads.filt.fastq.gz`

`echo run minimap alignment $sample`

`date`

`minimap2 -ax map-hifi -I 16G -t ${SLURM_NTASKS} /90daydata/gbru_wheat/mummer/QC-mummer-AGS2000a5/AGS2000a5.fasta /project/gbru_wheat/RawData-AGS2000/$inputreads | samtools sort -@32 -o $sample.AGS2000a5.sort.bam`

`echo complete!`

`date`



`#echo run minimap alignment aln2 `

`#date`

`#minimap2 -ax map-hifi -I 16G -t ${SLURM_NTASKS} /90daydata/gbru_wheat/mummer/QC-mummer-AGS2000a5/AGS2000a5.fasta /project/gbru_wheat/RawData-AGS2000/m54334Ue_211220_030745.hifi_reads.filt.fastq.gz | samtools sort -@32 -o aln2.AGS2000a5.sort.bam`

`#echo complete!`

`#date`


`sample=aln3`

`inputreads=m54334Ue_211223_192221.hifi_reads.filt.fastq.gz`

`echo run minimap alignment $sample`

`date`

`minimap2 -ax map-hifi -I 16G -t ${SLURM_NTASKS} /90daydata/gbru_wheat/mummer/QC-mummer-AGS2000a5/AGS2000a5.fasta /project/gbru_wheat/RawData-AGS2000/$inputreads | samtools sort -@32 -o $sample.AGS2000a5.sort.bam`

`echo complete!`

`date`




`sample=aln4`

`inputreads=m54334Ue_211225_061619.hifi_reads.filt.fastq.gz`

`echo run minimap alignment $sample`

`date`

`minimap2 -ax map-hifi -I 16G -t ${SLURM_NTASKS} /90daydata/gbru_wheat/mummer/QC-mummer-AGS2000a5/AGS2000a5.fasta /project/gbru_wheat/RawData-AGS2000/$inputreads | samtools sort -@32 -o $sample.AGS2000a5.sort.bam`

`echo complete!`

`date`




`sample=aln5`

`inputreads=m54334Ue_211226_153416.hifi_reads.filt.fastq.gz`

`echo run minimap alignment $sample`

`date`

`minimap2 -ax map-hifi -I 16G -t ${SLURM_NTASKS} /90daydata/gbru_wheat/mummer/QC-mummer-AGS2000a5/AGS2000a5.fasta /project/gbru_wheat/RawData-AGS2000/$inputreads | samtools sort -@32 -o $sample.AGS2000a5.sort.bam`

`echo complete!`

`date`




`sample=aln6`

`inputreads=m54334Ue_211228_010109.hifi_reads.filt.fastq.gz`

`echo run minimap alignment $sample`

`date`

`minimap2 -ax map-hifi -I 16G -t ${SLURM_NTASKS} /90daydata/gbru_wheat/mummer/QC-mummer-AGS2000a5/AGS2000a5.fasta /project/gbru_wheat/RawData-AGS2000/$inputreads | samtools sort -@32 -o $sample.AGS2000a5.sort.bam`

`echo complete!`

`date`




`sample=aln7`

`inputreads=m54334Ue_211229_202923.hifi_reads.filt.fastq.gz`

`echo run minimap alignment $sample`

`date`

`minimap2 -ax map-hifi -I 16G -t ${SLURM_NTASKS} /90daydata/gbru_wheat/mummer/QC-mummer-AGS2000a5/AGS2000a5.fasta /project/gbru_wheat/RawData-AGS2000/$inputreads | samtools sort -@32 -o $sample.AGS2000a5.sort.bam`

`echo complete!`

`date`




`sample=aln8`

`inputreads=m54334Ue_211231_055510.hifi_reads.filt.fastq.gz`

`echo run minimap alignment $sample`

`date`

`minimap2 -ax map-hifi -I 16G -t ${SLURM_NTASKS} /90daydata/gbru_wheat/mummer/QC-mummer-AGS2000a5/AGS2000a5.fasta /project/gbru_wheat/RawData-AGS2000/$inputreads | samtools sort -@32 -o $sample.AGS2000a5.sort.bam`

`echo complete!`

`date`




`sample=aln9`

`inputreads=m54334Ue_220101_151528.hifi_reads.filt.fastq.gz`


`echo run minimap alignment $sample`

`date`

`minimap2 -ax map-hifi -I 16G -t ${SLURM_NTASKS} /90daydata/gbru_wheat/mummer/QC-mummer-AGS2000a5/AGS2000a5.fasta /project/gbru_wheat/RawData-AGS2000/$inputreads | samtools sort -@32 -o $sample.AGS2000a5.sort.bam`

`echo complete!`
`date`




`sample=aln10`

`inputreads=m54334Ue_220103_003114.hifi_reads.filt.fastq.gz`

`echo run minimap alignment $sample`

`date`

`minimap2 -ax map-hifi -I 16G -t ${SLURM_NTASKS} /90daydata/gbru_wheat/mummer/QC-mummer-AGS2000a5/AGS2000a5.fasta /project/gbru_wheat/RawData-AGS2000/$inputreads | samtools sort -@32 -o $sample.AGS2000a5.sort.bam`

`echo complete!`

`date`




`sample=aln11`

`inputreads=m54334Ue_220107_181254.hifi_reads.filt.fastq.gz`

`echo run minimap alignment $sample`

`date`

`minimap2 -ax map-hifi -I 16G -t ${SLURM_NTASKS} /90daydata/gbru_wheat/mummer/QC-mummer-AGS2000a5/AGS2000a5.fasta /project/gbru_wheat/RawData-AGS2000/$inputreads | samtools sort -@32 -o $sample.AGS2000a5.sort.bam`

`echo complete!`

`date`




`sample=aln12`

`inputreads=m54334Ue_220109_050637.hifi_reads.filt.fastq.gz`

`echo run minimap alignment $sample`

`date`

`minimap2 -ax map-hifi -I 16G -t ${SLURM_NTASKS} /90daydata/gbru_wheat/mummer/QC-mummer-AGS2000a5/AGS2000a5.fasta /project/gbru_wheat/RawData-AGS2000/$inputreads | samtools sort -@32 -o $sample.AGS2000a5.sort.bam`

`echo complete!`

`date`




`sample=aln13`

`inputreads=m54334Ue_220110_160455.hifi_reads.filt.fastq.gz`

`echo run minimap alignment $sample`

`date`

`minimap2 -ax map-hifi -I 16G -t ${SLURM_NTASKS} /90daydata/gbru_wheat/mummer/QC-mummer-AGS2000a5/AGS2000a5.fasta /project/gbru_wheat/RawData-AGS2000/$inputreads | samtools sort -@32 -o $sample.AGS2000a5.sort.bam`

`echo complete!`

`date`




`sample=aln14`

`inputreads=m64310e_211210_053314.hifi_reads.filt.fastq.gz`

`echo run minimap alignment $sample`

`date`

`minimap2 -ax map-hifi -I 16G -t ${SLURM_NTASKS} /90daydata/gbru_wheat/mummer/QC-mummer-AGS2000a5/AGS2000a5.fasta /project/gbru_wheat/RawData-AGS2000/$inputreads | samtools sort -@32 -o $sample.AGS2000a5.sort.bam`

`echo complete!`

`date`




`sample=aln15`

`inputreads=m64310e_220103_200622.hifi_reads.filt.fastq.gz`

`echo run minimap alignment $sample`

`date`

`minimap2 -ax map-hifi -I 16G -t ${SLURM_NTASKS} /90daydata/gbru_wheat/mummer/QC-mummer-AGS2000a5/AGS2000a5.fasta /project/gbru_wheat/RawData-AGS2000/$inputreads | samtools sort -@32 -o $sample.AGS2000a5.sort.bam`

`echo complete!`

`date`




`sample=aln16`

`inputreads=m64310e_220105_052934.hifi_reads.filt.fastq.gz`

`echo run minimap alignment $sample`

`date`

`minimap2 -ax map-hifi -I 16G -t ${SLURM_NTASKS} /90daydata/gbru_wheat/mummer/QC-mummer-AGS2000a5/AGS2000a5.fasta /project/gbru_wheat/RawData-AGS2000/$inputreads | samtools sort -@32 -o $sample.AGS2000a5.sort.bam`

`echo complete!`

`date`




`sample=aln17`

`inputreads=m64310e_220106_144628.hifi_reads.filt.fastq.gz`

`echo run minimap alignment $sample`

`date`

`minimap2 -ax map-hifi -I 16G -t ${SLURM_NTASKS} /90daydata/gbru_wheat/mummer/QC-mummer-AGS2000a5/AGS2000a5.fasta /project/gbru_wheat/RawData-AGS2000/$inputreads | samtools sort -@32 -o $sample.AGS2000a5.sort.bam`

`echo complete!`

`date`




`sample=aln18`

`inputreads=m64310e_220108_000406.hifi_reads.filt.fastq.gz`

`echo run minimap alignment $sample`

`date`

`minimap2 -ax map-hifi -I 16G -t ${SLURM_NTASKS} /90daydata/gbru_wheat/mummer/QC-mummer-AGS2000a5/AGS2000a5.fasta /project/gbru_wheat/RawData-AGS2000/$inputreads | samtools sort -@32 -o $sample.AGS2000a5.sort.bam`

`echo complete!`

`date`


`echo using minimap2 version:`

`minimap2 --version`

`echo using samtools version:`

`samtools --version`

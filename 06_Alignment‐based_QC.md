Alignment-based QC was done using MUMMER: [https://mummer4.github.io/](https://mummer4.github.io/). Whole genome alignment between two wheat genomes was computationally intractable. A workaround was conceived to provide whole-genome alignment of the query draft assembly by creating a separate alignment for each chromosome in the reference assembly. This requires 21 total alignments, one for each of the wheat chromosomes. Dot plots are generated and visualized to detect the presence of alignments to regions in other chromosomes. Such regions were flagged for further inspection using input read mappings.

CERES file path: 

AGS2000: */90daydata/gbru_wheat/mummer/QC-mummer-AGS2000a5/run-mummer-allchr-rAttraktion-qAGS2000a5.sh*

Hilliard: */90daydata/gbru_wheat/mummer/QC-mummer-Hilliarda4/run-mummer-allchr-rAttraktion-qHilliarda4.sh*

Script:

`#!/bin/bash`

`#SBATCH --job-name="A5mummer"  `

`#SBATCH --partition=long   # standard node(s)  `

`#SBATCH --time=21-00:00:00   # walltime limit (HH:MM:SS)`

`#SBATCH --nodes=1   # number of nodes`

`#SBATCH --ntasks-per-node=40   # 20 processor core(s) per node X 2 threads per core`

`#SBATCH #--mem=0   # maximum memory per node`

`#SBATCH --mail-user=dmmille7@ncsu.edu  #email address`

`#SBATCH --mail-type=BEGIN`

`#SBATCH --mail-type=END`

`#SBATCH --mail-type=FAIL`

`#SBATCH --output="stdout-rAttraktion-qAGS2000a5-%j.out"`

`#SBATCH --error="stderr-rAttraktion-qAGS2000a5-%j.err"`


`module load mummer`

`sample=AGS2000a5`


`#Run nucmer: all-vs-all comparison of nucleotide sequences`

`date`

`echo using nucmer version`

`nucmer -V`


`##### chr 1A #####`

`reference=Attraktion_chr1A`

`echo running nucmer $reference to $sample `

`nucmer --prefix="$reference"_to_"$sample" --maxgap=500 --mincluster=100 --threads=40 /project/gbru_wheat/comparison-assemblies/Attraktion/$reference.fasta $sample.fasta`


`echo start filtering delta files`

`date`

`#filter file`

`delta-filter -l 5000 -i 99 -u 99 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i99u99.delta`

`delta-filter -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i98u98.delta`

`delta-filter -g -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i98u98.delta`

`delta-filter -g -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i97u97.delta`

`delta-filter -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i97u97.delta`

`delta-filter -l 5000 -i 95 -u 95 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i95u95.delta`

`#make plots`

`echo create mummer plots`

`date`

`mummerplot -p "$reference"_to_"$sample"_l5000i99u99 --png -large "$reference"_to_"$sample"_l5000i99u99.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i98u98 --png -large "$reference"_to_"$sample"_l5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i98u98 --png -large "$reference"_to_"$sample"_gl5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i97u97 --png -large "$reference"_to_"$sample"_gl5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i97u97 --png -large "$reference"_to_"$sample"_l5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i95u95 --png -large "$reference"_to_"$sample"_l5000i95u95.delta`

`date `


`##### chr 1B #####`

`reference=Attraktion_chr1B`

`echo running nucmer $reference to $sample `

`nucmer --prefix="$reference"_to_"$sample" --maxgap=500 --mincluster=100 --threads=40 /project/gbru_wheat/comparison-assemblies/Attraktion/$reference.fasta $sample.fasta`

`#filter file`

`echo start filtering delta files`

`date`

`delta-filter -l 5000 -i 99 -u 99 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i99u99.delta`

`delta-filter -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i98u98.delta`

`delta-filter -g -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i98u98.delta`

`delta-filter -g -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i97u97.delta`

`delta-filter -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i97u97.delta`

`delta-filter -l 5000 -i 95 -u 95 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i95u95.delta`

`#make plots`

`echo create mummer plots`

`date`

`mummerplot -p "$reference"_to_"$sample"_l5000i99u99 --png -large "$reference"_to_"$sample"_l5000i99u99.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i98u98 --png -large "$reference"_to_"$sample"_l5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i98u98 --png -large "$reference"_to_"$sample"_gl5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i97u97 --png -large "$reference"_to_"$sample"_gl5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i97u97 --png -large "$reference"_to_"$sample"_l5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i95u95 --png -large "$reference"_to_"$sample"_l5000i95u95.delta`

`date `


`##### chr 1D #####`

`reference=Attraktion_chr1D`

`echo running nucmer $reference to $sample `

`nucmer --prefix="$reference"_to_"$sample" --maxgap=500 --mincluster=100 --threads=40 /project/gbru_wheat/comparison-assemblies/Attraktion/$reference.fasta $sample.fasta`

`#filter file`

`echo start filtering delta files`

`date`
`delta-filter -l 5000 -i 99 -u 99 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i99u99.delta`

`delta-filter -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i98u98.delta`

`delta-filter -g -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i98u98.delta`

`delta-filter -g -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i97u97.delta`

`delta-filter -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i97u97.delta`

`delta-filter -l 5000 -i 95 -u 95 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i95u95.delta`

`#make plots`

`echo create mummer plots`

`date`
`mummerplot -p "$reference"_to_"$sample"_l5000i99u99 --png -large "$reference"_to_"$sample"_l5000i99u99.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i98u98 --png -large "$reference"_to_"$sample"_l5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i98u98 --png -large "$reference"_to_"$sample"_gl5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i97u97 --png -large "$reference"_to_"$sample"_gl5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i97u97 --png -large "$reference"_to_"$sample"_l5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i95u95 --png -large "$reference"_to_"$sample"_l5000i95u95.delta`

`date `


`##### chr 2A #####`

`reference=Attraktion_chr2A`

`echo running nucmer $reference to $sample `

`nucmer --prefix="$reference"_to_"$sample" --maxgap=500 --mincluster=100 --threads=40 /project/gbru_wheat/comparison-assemblies/Attraktion/$reference.fasta $sample.fasta`

`#filter file`

`echo start filtering delta files`

`date`

`delta-filter -l 5000 -i 99 -u 99 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i99u99.delta`

`delta-filter -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i98u98.delta`

`delta-filter -g -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i98u98.delta`

`delta-filter -g -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i97u97.delta`

`delta-filter -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i97u97.delta`

`delta-filter -l 5000 -i 95 -u 95 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i95u95.delta`

`#make plots`

`echo create mummer plots`

`date`

`mummerplot -p "$reference"_to_"$sample"_l5000i99u99 --png -large "$reference"_to_"$sample"_l5000i99u99.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i98u98 --png -large "$reference"_to_"$sample"_l5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i98u98 --png -large "$reference"_to_"$sample"_gl5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i97u97 --png -large "$reference"_to_"$sample"_gl5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i97u97 --png -large "$reference"_to_"$sample"_l5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i95u95 --png -large "$reference"_to_"$sample"_l5000i95u95.delta`
`date `


`##### chr 2B #####`

`reference=Attraktion_chr2B`

`echo running nucmer $reference to $sample `

`nucmer --prefix="$reference"_to_"$sample" --maxgap=500 --mincluster=100 --threads=40 /project/gbru_wheat/comparison-assemblies/Attraktion/$reference.fasta $sample.fasta`

`#filter file`

`echo start filtering delta files`

`date`

`delta-filter -l 5000 -i 99 -u 99 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i99u99.delta`

`delta-filter -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i98u98.delta`

`delta-filter -g -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i98u98.delta`

`delta-filter -g -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i97u97.delta`

`delta-filter -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i97u97.delta`

`delta-filter -l 5000 -i 95 -u 95 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i95u95.delta`

`#make plots`

`echo create mummer plots`

`date`

`mummerplot -p "$reference"_to_"$sample"_l5000i99u99 --png -large "$reference"_to_"$sample"_l5000i99u99.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i98u98 --png -large "$reference"_to_"$sample"_l5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i98u98 --png -large "$reference"_to_"$sample"_gl5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i97u97 --png -large "$reference"_to_"$sample"_gl5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i97u97 --png -large "$reference"_to_"$sample"_l5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i95u95 --png -large "$reference"_to_"$sample"_l5000i95u95.delta`

`date `


`##### chr 2D #####`

`reference=Attraktion_chr2D`

`echo running nucmer $reference to $sample `

`nucmer --prefix="$reference"_to_"$sample" --maxgap=500 --mincluster=100 --threads=40 /project/gbru_wheat/comparison-assemblies/Attraktion/$reference.fasta $sample.fasta`

`#filter file`

`echo start filtering delta files`

`date`

`delta-filter -l 5000 -i 99 -u 99 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i99u99.delta`

`delta-filter -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i98u98.delta`

`delta-filter -g -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i98u98.delta`

`delta-filter -g -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i97u97.delta`

`delta-filter -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i97u97.delta`

`delta-filter -l 5000 -i 95 -u 95 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i95u95.delta`

`#make plots`

`echo create mummer plots`

`date`

`mummerplot -p "$reference"_to_"$sample"_l5000i99u99 --png -large "$reference"_to_"$sample"_l5000i99u99.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i98u98 --png -large "$reference"_to_"$sample"_l5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i98u98 --png -large "$reference"_to_"$sample"_gl5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i97u97 --png -large "$reference"_to_"$sample"_gl5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i97u97 --png -large "$reference"_to_"$sample"_l5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i95u95 --png -large "$reference"_to_"$sample"_l5000i95u95.delta`

`date `


`##### chr 3A #####`

`reference=Attraktion_chr3A`

`echo running nucmer $reference to $sample `

`nucmer --prefix="$reference"_to_"$sample" --maxgap=500 --mincluster=100 --threads=40 /project/gbru_wheat/comparison-assemblies/Attraktion/$reference.fasta $sample.fasta`

`#filter file`

`echo start filtering delta files`

`date`

`delta-filter -l 5000 -i 99 -u 99 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i99u99.delta`

`delta-filter -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i98u98.delta`

`delta-filter -g -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i98u98.delta`

`delta-filter -g -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i97u97.delta`

`delta-filter -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i97u97.delta`

`delta-filter -l 5000 -i 95 -u 95 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i95u95.delta`

`#make plots`

`echo create mummer plots`

`date`

`mummerplot -p "$reference"_to_"$sample"_l5000i99u99 --png -large "$reference"_to_"$sample"_l5000i99u99.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i98u98 --png -large "$reference"_to_"$sample"_l5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i98u98 --png -large "$reference"_to_"$sample"_gl5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i97u97 --png -large "$reference"_to_"$sample"_gl5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i97u97 --png -large "$reference"_to_"$sample"_l5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i95u95 --png -large "$reference"_to_"$sample"_l5000i95u95.delta`

`date `


`##### chr 3B #####`

`reference=Attraktion_chr3B`

`echo running nucmer $reference to $sample `

`nucmer --prefix="$reference"_to_"$sample" --maxgap=500 --mincluster=100 --threads=40 /project/gbru_wheat/comparison-assemblies/Attraktion/$reference.fasta $sample.fasta`

`#filter file`

`echo start filtering delta files`

`date`

`delta-filter -l 5000 -i 99 -u 99 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i99u99.delta`

`delta-filter -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i98u98.delta`

`delta-filter -g -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i98u98.delta`

`delta-filter -g -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i97u97.delta`

`delta-filter -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i97u97.delta`

`delta-filter -l 5000 -i 95 -u 95 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i95u95.delta`

`#make plots`

`echo create mummer plots`

`date`

`mummerplot -p "$reference"_to_"$sample"_l5000i99u99 --png -large "$reference"_to_"$sample"_l5000i99u99.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i98u98 --png -large "$reference"_to_"$sample"_l5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i98u98 --png -large "$reference"_to_"$sample"_gl5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i97u97 --png -large "$reference"_to_"$sample"_gl5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i97u97 --png -large "$reference"_to_"$sample"_l5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i95u95 --png -large "$reference"_to_"$sample"_l5000i95u95.delta`

`date `


`##### chr 3D #####`

`reference=Attraktion_chr3D`

`echo running nucmer $reference to $sample `

`nucmer --prefix="$reference"_to_"$sample" --maxgap=500 --mincluster=100 --threads=40 /project/gbru_wheat/comparison-assemblies/Attraktion/$reference.fasta $sample.fasta`

`#filter file`

`echo start filtering delta files`

`date`

`delta-filter -l 5000 -i 99 -u 99 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i99u99.delta`

`delta-filter -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i98u98.delta`

`delta-filter -g -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i98u98.delta`

`delta-filter -g -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i97u97.delta`

`delta-filter -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i97u97.delta`

`delta-filter -l 5000 -i 95 -u 95 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i95u95.delta`

`#make plots`

`echo create mummer plots`

`date`

`mummerplot -p "$reference"_to_"$sample"_l5000i99u99 --png -large "$reference"_to_"$sample"_l5000i99u99.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i98u98 --png -large "$reference"_to_"$sample"_l5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i98u98 --png -large "$reference"_to_"$sample"_gl5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i97u97 --png -large "$reference"_to_"$sample"_gl5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i97u97 --png -large "$reference"_to_"$sample"_l5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i95u95 --png -large "$reference"_to_"$sample"_l5000i95u95.delta`

`date `


`##### chr 4A #####`

`reference=Attraktion_chr4A`

`echo running nucmer $reference to $sample `

`nucmer --prefix="$reference"_to_"$sample" --maxgap=500 --mincluster=100 --threads=40 /project/gbru_wheat/comparison-assemblies/Attraktion/$reference.fasta $sample.fasta`

`#filter file`

`echo start filtering delta files`

`date`

`delta-filter -l 5000 -i 99 -u 99 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i99u99.delta`

`delta-filter -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i98u98.delta`

`delta-filter -g -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i98u98.delta`

`delta-filter -g -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i97u97.delta`

`delta-filter -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i97u97.delta`

`delta-filter -l 5000 -i 95 -u 95 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i95u95.delta`

`#make plots`

`echo create mummer plots`

`date`

`mummerplot -p "$reference"_to_"$sample"_l5000i99u99 --png -large "$reference"_to_"$sample"_l5000i99u99.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i98u98 --png -large "$reference"_to_"$sample"_l5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i98u98 --png -large "$reference"_to_"$sample"_gl5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i97u97 --png -large "$reference"_to_"$sample"_gl5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i97u97 --png -large "$reference"_to_"$sample"_l5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i95u95 --png -large "$reference"_to_"$sample"_l5000i95u95.delta`

`date `


`##### chr 4B #####`

`reference=Attraktion_chr4B`

`echo running nucmer $reference to $sample `

`nucmer --prefix="$reference"_to_"$sample" --maxgap=500 --mincluster=100 --threads=40 /project/gbru_wheat/comparison-assemblies/Attraktion/$reference.fasta $sample.fasta`

`#filter file`

`echo start filtering delta files`

`date`

`delta-filter -l 5000 -i 99 -u 99 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i99u99.delta`

`delta-filter -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i98u98.delta`

`delta-filter -g -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i98u98.delta`

`delta-filter -g -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i97u97.delta`

`delta-filter -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i97u97.delta`

`delta-filter -l 5000 -i 95 -u 95 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i95u95.delta`

`#make plots`

`echo create mummer plots`

`date`

`mummerplot -p "$reference"_to_"$sample"_l5000i99u99 --png -large "$reference"_to_"$sample"_l5000i99u99.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i98u98 --png -large "$reference"_to_"$sample"_l5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i98u98 --png -large "$reference"_to_"$sample"_gl5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i97u97 --png -large "$reference"_to_"$sample"_gl5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i97u97 --png -large "$reference"_to_"$sample"_l5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i95u95 --png -large "$reference"_to_"$sample"_l5000i95u95.delta`

`date `


`##### chr 4D #####`

`reference=Attraktion_chr4D`

`echo running nucmer $reference to $sample `

`nucmer --prefix="$reference"_to_"$sample" --maxgap=500 --mincluster=100 --threads=40 /project/gbru_wheat/comparison-assemblies/Attraktion/$reference.fasta $sample.fasta`

`#filter file`

`echo start filtering delta files`

`date`

`delta-filter -l 5000 -i 99 -u 99 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i99u99.delta`

`delta-filter -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i98u98.delta`

`delta-filter -g -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i98u98.delta`

`delta-filter -g -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i97u97.delta`

`delta-filter -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i97u97.delta`

`delta-filter -l 5000 -i 95 -u 95 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i95u95.delta`

`#make plots`

`echo create mummer plots`

`date`

`mummerplot -p "$reference"_to_"$sample"_l5000i99u99 --png -large "$reference"_to_"$sample"_l5000i99u99.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i98u98 --png -large "$reference"_to_"$sample"_l5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i98u98 --png -large "$reference"_to_"$sample"_gl5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i97u97 --png -large "$reference"_to_"$sample"_gl5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i97u97 --png -large "$reference"_to_"$sample"_l5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i95u95 --png -large "$reference"_to_"$sample"_l5000i95u95.delta`

`date `


`##### chr 5A #####`

`reference=Attraktion_chr5A`

`echo running nucmer $reference to $sample `

`nucmer --prefix="$reference"_to_"$sample" --maxgap=500 --mincluster=100 --threads=40 /project/gbru_wheat/comparison-assemblies/Attraktion/$reference.fasta $sample.fasta`

`#filter file`

`echo start filtering delta files`

`date`

`delta-filter -l 5000 -i 99 -u 99 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i99u99.delta`

`delta-filter -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i98u98.delta`

`delta-filter -g -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i98u98.delta`

`delta-filter -g -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i97u97.delta`

`delta-filter -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i97u97.delta`

`delta-filter -l 5000 -i 95 -u 95 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i95u95.delta`

`#make plots`

`echo create mummer plots`

`date`

`mummerplot -p "$reference"_to_"$sample"_l5000i99u99 --png -large "$reference"_to_"$sample"_l5000i99u99.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i98u98 --png -large "$reference"_to_"$sample"_l5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i98u98 --png -large "$reference"_to_"$sample"_gl5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i97u97 --png -large "$reference"_to_"$sample"_gl5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i97u97 --png -large "$reference"_to_"$sample"_l5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i95u95 --png -large "$reference"_to_"$sample"_l5000i95u95.delta`

`date `


`##### chr 5B #####`

`reference=Attraktion_chr5B`

`echo running nucmer $reference to $sample `

`nucmer --prefix="$reference"_to_"$sample" --maxgap=500 --mincluster=100 --threads=40 /project/gbru_wheat/comparison-assemblies/Attraktion/$reference.fasta $sample.fasta`

`#filter file`

`echo start filtering delta files`

`date`

`delta-filter -l 5000 -i 99 -u 99 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i99u99.delta`

`delta-filter -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i98u98.delta`

`delta-filter -g -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i98u98.delta`

`delta-filter -g -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i97u97.delta`

`delta-filter -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i97u97.delta`

`delta-filter -l 5000 -i 95 -u 95 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i95u95.delta`

`#make plots`

`echo create mummer plots`

`date`

`mummerplot -p "$reference"_to_"$sample"_l5000i99u99 --png -large "$reference"_to_"$sample"_l5000i99u99.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i98u98 --png -large "$reference"_to_"$sample"_l5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i98u98 --png -large "$reference"_to_"$sample"_gl5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i97u97 --png -large "$reference"_to_"$sample"_gl5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i97u97 --png -large "$reference"_to_"$sample"_l5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i95u95 --png -large "$reference"_to_"$sample"_l5000i95u95.delta`

`date `


`##### chr 5D #####`

`reference=Attraktion_chr5D`

`echo running nucmer $reference to $sample `

`nucmer --prefix="$reference"_to_"$sample" --maxgap=500 --mincluster=100 --threads=40 /project/gbru_wheat/comparison-assemblies/Attraktion/$reference.fasta $sample.fasta`

`#filter file`

`echo start filtering delta files`

`date`

`delta-filter -l 5000 -i 99 -u 99 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i99u99.delta`

`delta-filter -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i98u98.delta`

`delta-filter -g -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i98u98.delta`

`delta-filter -g -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i97u97.delta`

`delta-filter -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i97u97.delta`

`delta-filter -l 5000 -i 95 -u 95 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i95u95.delta`

`#make plots`

`echo create mummer plots`

`date`

`mummerplot -p "$reference"_to_"$sample"_l5000i99u99 --png -large "$reference"_to_"$sample"_l5000i99u99.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i98u98 --png -large "$reference"_to_"$sample"_l5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i98u98 --png -large "$reference"_to_"$sample"_gl5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i97u97 --png -large "$reference"_to_"$sample"_gl5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i97u97 --png -large "$reference"_to_"$sample"_l5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i95u95 --png -large "$reference"_to_"$sample"_l5000i95u95.delta`

`date `


`##### chr 6A #####`

`reference=Attraktion_chr6A`

`echo running nucmer $reference to $sample `

`nucmer --prefix="$reference"_to_"$sample" --maxgap=500 --mincluster=100 --threads=40 /project/gbru_wheat/comparison-assemblies/Attraktion/$reference.fasta $sample.fasta`

`#filter file`

`echo start filtering delta files`

`date`

`delta-filter -l 5000 -i 99 -u 99 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i99u99.delta`

`delta-filter -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i98u98.delta`

`delta-filter -g -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i98u98.delta`

`delta-filter -g -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i97u97.delta`

`delta-filter -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i97u97.delta`

`delta-filter -l 5000 -i 95 -u 95 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i95u95.delta`

`#make plots`

`echo create mummer plots`

`date`

`mummerplot -p "$reference"_to_"$sample"_l5000i99u99 --png -large "$reference"_to_"$sample"_l5000i99u99.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i98u98 --png -large "$reference"_to_"$sample"_l5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i98u98 --png -large "$reference"_to_"$sample"_gl5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i97u97 --png -large "$reference"_to_"$sample"_gl5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i97u97 --png -large "$reference"_to_"$sample"_l5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i95u95 --png -large "$reference"_to_"$sample"_l5000i95u95.delta`

`date `


`##### chr 6B #####`

`reference=Attraktion_chr6B`

`echo running nucmer $reference to $sample `

`nucmer --prefix="$reference"_to_"$sample" --maxgap=500 --mincluster=100 --threads=40 /project/gbru_wheat/comparison-assemblies/Attraktion/$reference.fasta $sample.fasta`

`#filter file`

`echo start filtering delta files`

`date`

`delta-filter -l 5000 -i 99 -u 99 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i99u99.delta`

`delta-filter -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i98u98.delta`

`delta-filter -g -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i98u98.delta`

`delta-filter -g -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i97u97.delta`

`delta-filter -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i97u97.delta`

`delta-filter -l 5000 -i 95 -u 95 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i95u95.delta`

`#make plots`

`echo create mummer plots`

`date`

`mummerplot -p "$reference"_to_"$sample"_l5000i99u99 --png -large "$reference"_to_"$sample"_l5000i99u99.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i98u98 --png -large "$reference"_to_"$sample"_l5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i98u98 --png -large "$reference"_to_"$sample"_gl5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i97u97 --png -large "$reference"_to_"$sample"_gl5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i97u97 --png -large "$reference"_to_"$sample"_l5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i95u95 --png -large "$reference"_to_"$sample"_l5000i95u95.delta`

`date `


`##### chr 6D #####`

`reference=Attraktion_chr6D`

`echo running nucmer $reference to $sample `

`nucmer --prefix="$reference"_to_"$sample" --maxgap=500 --mincluster=100 --threads=40 /project/gbru_wheat/comparison-assemblies/Attraktion/$reference.fasta $sample.fasta`

`#filter file`

`echo start filtering delta files`

`date`

`delta-filter -l 5000 -i 99 -u 99 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i99u99.delta`

`delta-filter -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i98u98.delta`

`delta-filter -g -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i98u98.delta`

`delta-filter -g -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i97u97.delta`

`delta-filter -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i97u97.delta`

`delta-filter -l 5000 -i 95 -u 95 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i95u95.delta`


`#make plots`

`echo create mummer plots`

`date`

`mummerplot -p "$reference"_to_"$sample"_l5000i99u99 --png -large "$reference"_to_"$sample"_l5000i99u99.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i98u98 --png -large "$reference"_to_"$sample"_l5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i98u98 --png -large "$reference"_to_"$sample"_gl5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i97u97 --png -large "$reference"_to_"$sample"_gl5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i97u97 --png -large "$reference"_to_"$sample"_l5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i95u95 --png -large "$reference"_to_"$sample"_l5000i95u95.delta`

`date `


`##### chr 7A #####`

`reference=Attraktion_chr7A`

`echo running nucmer $reference to $sample `

`nucmer --prefix="$reference"_to_"$sample" --maxgap=500 --mincluster=100 --threads=40 /project/gbru_wheat/comparison-assemblies/Attraktion/$reference.fasta $sample.fasta`

`#filter file`

`echo start filtering delta files`

`date`

`delta-filter -l 5000 -i 99 -u 99 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i99u99.delta`

`delta-filter -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i98u98.delta`

`delta-filter -g -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i98u98.delta`

`delta-filter -g -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i97u97.delta`

`delta-filter -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i97u97.delta`

`delta-filter -l 5000 -i 95 -u 95 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i95u95.delta`

`#make plots`

`echo create mummer plots`

`date`

`mummerplot -p "$reference"_to_"$sample"_l5000i99u99 --png -large "$reference"_to_"$sample"_l5000i99u99.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i98u98 --png -large "$reference"_to_"$sample"_l5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i98u98 --png -large "$reference"_to_"$sample"_gl5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i97u97 --png -large "$reference"_to_"$sample"_gl5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i97u97 --png -large "$reference"_to_"$sample"_l5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i95u95 --png -large "$reference"_to_"$sample"_l5000i95u95.delta`

`date `


`##### chr 7B #####`

`reference=Attraktion_chr7B`

`echo running nucmer $reference to $sample `

`nucmer --prefix="$reference"_to_"$sample" --maxgap=500 --mincluster=100 --threads=40 /project/gbru_wheat/comparison-assemblies/Attraktion/$reference.fasta $sample.fasta`

`#filter file`

`echo start filtering delta files`

`date`

`delta-filter -l 5000 -i 99 -u 99 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i99u99.delta`

`delta-filter -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i98u98.delta`

`delta-filter -g -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i98u98.delta`

`delta-filter -g -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i97u97.delta`

`delta-filter -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i97u97.delta`

`delta-filter -l 5000 -i 95 -u 95 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i95u95.delta`

`#make plots`

`echo create mummer plots`

`date`

`mummerplot -p "$reference"_to_"$sample"_l5000i99u99 --png -large "$reference"_to_"$sample"_l5000i99u99.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i98u98 --png -large "$reference"_to_"$sample"_l5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i98u98 --png -large "$reference"_to_"$sample"_gl5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i97u97 --png -large "$reference"_to_"$sample"_gl5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i97u97 --png -large "$reference"_to_"$sample"_l5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i95u95 --png -large "$reference"_to_"$sample"_l5000i95u95.delta`

`date `


`##### chr 7D #####`

`reference=Attraktion_chr7D`

`echo running nucmer $reference to $sample `

`nucmer --prefix="$reference"_to_"$sample" --maxgap=500 --mincluster=100 --threads=40 /project/gbru_wheat/comparison-assemblies/Attraktion/$reference.fasta $sample.fasta`

`#filter file`

`echo start filtering delta files`

`date`

`delta-filter -l 5000 -i 99 -u 99 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i99u99.delta`

`delta-filter -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i98u98.delta`

`delta-filter -g -l 5000 -i 98 -u 98 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i98u98.delta`

`delta-filter -g -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_gl5000i97u97.delta`

`delta-filter -l 5000 -i 97 -u 97 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i97u97.delta`

`delta-filter -l 5000 -i 95 -u 95 "$reference"_to_"$sample".delta > "$reference"_to_"$sample"_l5000i95u95.delta`

`#make plots`

`echo create mummer plots`

`date`

`mummerplot -p "$reference"_to_"$sample"_l5000i99u99 --png -large "$reference"_to_"$sample"_l5000i99u99.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i98u98 --png -large "$reference"_to_"$sample"_l5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i98u98 --png -large "$reference"_to_"$sample"_gl5000i98u98.delta`

`mummerplot -p "$reference"_to_"$sample"_gl5000i97u97 --png -large "$reference"_to_"$sample"_gl5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i97u97 --png -large "$reference"_to_"$sample"_l5000i97u97.delta`

`mummerplot -p "$reference"_to_"$sample"_l5000i95u95 --png -large "$reference"_to_"$sample"_l5000i95u95.delta`

`date `


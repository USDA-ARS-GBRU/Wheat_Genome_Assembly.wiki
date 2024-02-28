Alignment-based QC was done using MUMMER: [https://mummer4.github.io/](https://mummer4.github.io/). Whole genome alignment between two wheat genomes was computationally intractable. A workaround was conceived to provide whole-genome alignment of the query draft assembly by creating a separate alignment for each chromosome in the reference assembly. This results in 21 total alignments for each of the wheat chromosomes. Dot plots are generated and visualized to detect the presence of alignments to regions in other chromosomes. Such regions were flagged for further inspection using input read mappings.

CERES file path:

Script:


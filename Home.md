This repository stores the code used to develop two long-read based wheat genome sequences using PacBio HiFi sequencing input data.

### Wheat (_Triticum aestivum_) Whole Genome Assembly

Use of a high performance computer is needed. Scripts are written for SLURM batch job submission to a high-performance computing cluster. Quality control steps are included throughout the workflow.

STEPS:
1. [Adaptor removal](https://github.com/USDA-ARS-GBRU/Wheat_Genome_Assembly/wiki/01_Adaptor-Removal)
2. [Hifiasm contig assembly](https://github.com/USDA-ARS-GBRU/Wheat_Genome_Assembly/wiki/02_Hifiasm_contig_assembly)
3. [gfastats summary statistics](https://github.com/USDA-ARS-GBRU/Wheat_Genome_Assembly/wiki/03_gfastats_summary_statistics)
1. [RagTag scaffold assembly](https://github.com/USDA-ARS-GBRU/Wheat_Genome_Assembly/wiki/04_RagTag_scaffold_assembly)
1. [gfastats summary statistics](https://github.com/USDA-ARS-GBRU/Wheat_Genome_Assembly/wiki/03_gfastats_summary_statistics)
1. [Alignment-based QC](https://github.com/USDA-ARS-GBRU/Wheat_Genome_Assembly/wiki/06_Alignment%E2%80%90based_QC)
1. [Input read mapping QC]
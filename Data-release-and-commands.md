# Showcases of nanoCEM
On this page, we released all data we used and related commands in our paper
## Data release
1. Uploaded to the [FigShare](
https://figshare.com/projects/Nanopore_Current_Events_Magnifier_nanoCEM_a_novel_tool_for_visualizing_current_events_in_modification_sites_of_nanopore_sequencing/172293).
2. Uploaded to the [release](https://github.com/lrslab/nanoCEM/releases/tag/main) in our git.

## Commands
### RNA showcase(A2030 on rRNA from _E.coli_)

```sh
wget https://github.com/lrslab/nanoCEM/releases/download/main/23s_rRNA_A2030.tar.gz
tar -zxvf 23s_rRNA_A2030.tar.gz
cd 23s_rRNA_A2030
current_events_magnifier.py f5c -i wt/file -c ivt/file -o f5c_result \
--chrom NR_103073.1 --strand + \
--pos 2030 \
--ref 23S_rRNA.fasta \
--base_shift 2 --rna --norm

current_events_magnifier.py tombo -i wt/single -c ivt/single -o tombo_result \
--chrom NR_103073.1 --strand + \
--pos 2030 \
--ref 23S_rRNA.fasta \
--cpu 4  --rna --norm
```
### DNA showcase (C at chr17:43281378 from hg38)
The file size of the human reference is too large, you can download it from NCBI first and unzip it.
https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000001405.26/
```sh
wget https://github.com/lrslab/nanoCEM/releases/download/main/hg38_chr17_43281378.tar.gz
tar -zxvf hg38_chr17_43281378.tar.gz
cd hg38_chr17_43281378/

current_events_magnifier.py f5c -i WGS_r941/file -c scWGA_941/file -o f5c_result \
 --chrom 17 --pos 43281378 --len 10 --strand + \
 --ref hg38.fa --base_shift 2 --norm

current_events_magnifier.py tombo -i WGS_r941/single -c scWGA_941/single -o tombo_result \
 --chrom 17 --pos 43281378 --len 10 --strand + \
 --ref hg38.fa --cpu 4 --norm

```
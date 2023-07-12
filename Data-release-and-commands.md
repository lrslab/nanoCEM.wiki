# nanoCEM
Welcome to the nanoCEM wiki! In this page, we released all data we used and related commands in our paper
## RNA showcase(A2030 on rRNA from _E.coli_)
Data:
Uploaded to the [FigShare](
https://figshare.com/projects/Nanopore_Current_Events_Magnifier_nanoCEM_a_novel_tool_for_visualizing_current_events_in_modification_sites_of_nanopore_sequencing/172293)

cmds: 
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
## DNA showcase(A2030 on chr17 from hg38)
wget 
current_events_magnifier.py f5c -i WGS_r941/file -c scWGA_941/file -o f5c_result \
 --chrom 17 --pos 43281378 --len 10 --strand + \
--ref ../../r1041_test/hg38.fa --base_shift 2 --norm
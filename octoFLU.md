# Description

A light wrapper around the [octoFLU pipeline](https://github.com/flu-crew/octoFLU).

# Instructions

```
git clone https://github.com/j23414/mini_nf.git
cd mini_nf

# Pull sample data
wget https://raw.githubusercontent.com/flu-crew/octoFLU/master/sample_data/query_sample.fasta

# Run octoFlu classification
nextflow run run_octoflu.nf --query_fasta query_sample.fasta
```

Which should generate output similar to:

```
nextflow run PATH/TO/mini_nf/run_octoflu.nf \
  --query_fasta input.fasta \
  -resume

N E X T F L O W  ~  version 21.10.6
Launching `/Users/jenchang/github/j23414/mini_nf/run_octoflu.nf` [magical_fermi] - revision: 234c78072f
[07/0ab44b] process > run_octoFLU (1) [100%] 1 of 1, ✔
```

Where final files are:

```
Downloads/octoFLU-master/input.fasta_output/
  |_ H3.tre  #<= check quality of tree
  |_ H3_aln.fa
  |_ N2.tre   
  |_ N2_aln.fa
  |_ ... other 6 segments
  |_ blast_output.txt
  |_ input.fasta_Final_Output.txt #<= clade assignments
```

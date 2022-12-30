zika.nf

Pulls the zika github repo. Similar behavior can be used for pulling default reference files.

```
git clone https://github.com/j23414/mini_nf.git
cd mini_nf/pathogens

nextflow run zika.nf

N E X T F L O W  ~  version 22.10.0
Launching `zika.nf` [naughty_dubinsky] DSL2 - revision: 3f9c62ce54
8f1719/sequeexecutor >  local (12)
[83/166d70] process > download (1)      [100%] 1 of 1 ✔
[c8/71aa47] process > decompress (1)    [100%] 1 of 1 ✔
[8b/79c826] process > count_records (1) [100%] 1 of 1 ✔
[dc/d37068] process > get_zika_configs  [100%] 1 of 1 ✔
[f7/4604ae] process > filter (1)        [100%] 1 of 1 ✔
[8a/97c847] process > align (1)         [100%] 1 of 1 ✔
[ef/67386f] process > tree (1)          [100%] 1 of 1 ✔
[4f/601cff] process > refine (1)        [100%] 1 of 1 ✔
[60/515149] process > ancestral (1)     [100%] 1 of 1 ✔
[c6/122b1d] process > translate (1)     [100%] 1 of 1 ✔
[80/d51973] process > traits (1)        [100%] 1 of 1 ✔
[13/faec9e] process > export (1)        [100%] 1 of 1 ✔
[zika, /Users/jchang3/github/j23414/mini_nf/pathogens/work/4f/601cffc786ceb0d5ce5ab8f2325990/sequences_filtered_aligned.nwk, /Users/jchang3/github/j23414/mini_nf/pathogens/work/4f/601cffc786ceb0d5ce5ab8f2325990/sequences_filtered_aligned_branch_lengths.json]
[[/Users/jchang3/github/j23414/mini_nf/pathogens/work/4f/601cffc786ceb0d5ce5ab8f2325990/sequences_filtered_aligned_branch_lengths.json, /Users/jchang3/github/j23414/mini_nf/pathogens/work/80/d5197395712280173a939708558277/sequences_filtered_aligned_traits.json, /Users/jchang3/github/j23414/mini_nf/pathogens/work/60/515149f31938b54f6106e2c419ac09/sequences_filtered_aligned_nt_muts.json, /Users/jchang3/github/j23414/mini_nf/pathogens/work/c6/122b1d80404cc080beeefdc58f1719/sequences_filtered_aligned_aa_muts.json]]
[zika, /Users/jchang3/github/j23414/mini_nf/pathogens/work/4f/601cffc786ceb0d5ce5ab8f2325990/sequences_filtered_aligned.nwk, /Users/jchang3/github/j23414/mini_nf/pathogens/work/c8/71aa4773550ba971b811539e23c1f8/metadata.tsv, [/Users/jchang3/github/j23414/mini_nf/pathogens/work/4f/601cffc786ceb0d5ce5ab8f2325990/sequences_filtered_aligned_branch_lengths.json, /Users/jchang3/github/j23414/mini_nf/pathogens/work/80/d5197395712280173a939708558277/sequences_filtered_aligned_traits.json, /Users/jchang3/github/j23414/mini_nf/pathogens/work/60/515149f31938b54f6106e2c419ac09/sequences_filtered_aligned_nt_muts.json, /Users/jchang3/github/j23414/mini_nf/pathogens/work/c6/122b1d80404cc080beeefdc58f1719/sequences_filtered_aligned_aa_muts.json], /Users/jchang3/github/j23414/mini_nf/pathogens/work/dc/d3706828771ef85183668042573072/colors.tsv, /Users/jchang3/github/j23414/mini_nf/pathogens/work/dc/d3706828771ef85183668042573072/auspice_config.json, /Users/jchang3/github/j23414/mini_nf/pathogens/work/dc/d3706828771ef85183668042573072/description.md,  --include-root-sequence ]
Completed at: 30-Dec-2022 10:59:31
Duration    : 14m 22s
CPU hours   : 0.2
Succeeded   : 12
```
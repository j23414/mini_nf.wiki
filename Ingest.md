# Description

Spec-d out a [nextflow](https://www.nextflow.io/docs/latest/getstarted.html) ingest pipeline modeled after zika, dengue, monkeypox, and ebola.

* [modules/ingest.nf#L418-L412](https://github.com/j23414/mini_nf/blob/8d7816e385cbce53efbc9273d2f7c56dc4e3cd85/modules/ingest.nf#L418-L452)

<details><summary>view workflow</summary>

```
workflow {
  general_geolocation_rules_ch = fetch_general_geolocation_rules()

  fetch_from_genbank(186536) // Ebola NCBI TaxonID
  | combine(channel.of('collected=date submitted=date_submitted genbank_accession=accession submitting_organization=institution'))
  | transform_field_names
  | transform_string_fields
  | combine(channel.of('^.+\$')) // Escape dollarsigns in regex to bypass nextflow interpolation
  | combine(channel.of('accession'))
  | transform_strain_names
  | combine(channel.of('date date_submitted updated'))
  | combine(channel.of('%Y %Y-%m %Y-%m-%d %Y-%m-%dT%H:%M:%SZ'))
  | transform_date_fields
  | transform_genbank_location
  | combine(channel.of('region country division location'))
  | combine(channel.of('and d de del des di do en l la las le los nad of op sur the y'))
  | combine(channel.of('USA'))
  | transform_string_fields2
  | combine(channel.of('authors'))
  | combine(channel.of('?'))
  | combine(channel.of('abbr_authors'))
  | transform_authors
  | combine(general_geolocation_rules_ch)
  | apply_geolocation_rules
  | combine(channel.of('https://raw.githubusercontent.com/nextstrain/ebola/ingest/ingest/source-data/annotations.tsv')) // what the heck is this?
  | combine(channel.of('accession'))
  | merge_user_metadata
  | combine(channel.of('accession genbank_accession_rev strain strain_s viruslineage_ids date updated region country division location host date_submitted sra_accession abbr_authors reverse authors institution title publications'))
  | combine(channel.of('accession'))
  | combine(channel.of('sequence'))
  | ndjson_to_tsv_and_fasta
  | map { n -> n.get(1)}
  | post_process_metadata
  | view
}
```

</details>

# Instructions

Assuming the user has a working install of [nextflow](https://www.nextflow.io/docs/latest/getstarted.html):

```
nextflow -version

#>      N E X T F L O W
#>      version 22.10.0 build 5826
#>      created 13-10-2022 05:44 UTC (12-10-2022 22:44 PDT)
#>      cite doi:10.1038/nbt.3820
#>      http://nextflow.io
```

And has the requisite python dependencies. (Linking to [nextstrain:ncov-ingest Docker image](https://hub.docker.com/r/nextstrain/ncov-ingest/tags) via a `-with-docker nextstrain:ncov-ingest` is not fully tested).

```
git clone https://github.com/j23414/mini_nf.git
cd mini_nf/modules
nextflow run ingest.nf -resume
```

Which should result stdout similar to:

```
N E X T F L O W  ~  version 22.10.0
Launching `ingest.nf` [disturbed_lichterman] DSL2 - revision: 668cc60476
executor >  local (13)
[60/25faae] process > fetch_general_geolocation_rules [100%] 1 of 1 ✔
[3c/182c26] process > fetch_from_genbank              [100%] 1 of 1 ✔
[bd/0bffac] process > transform_field_names (1)       [100%] 1 of 1 ✔
[68/cc2309] process > transform_string_fields (1)     [100%] 1 of 1 ✔
[18/4edc95] process > transform_strain_names (1)      [100%] 1 of 1 ✔
[da/ee1bbb] process > transform_date_fields (1)       [100%] 1 of 1 ✔
[2a/17a14c] process > transform_genbank_location (1)  [100%] 1 of 1 ✔
[d4/26b39c] process > transform_string_fields2 (1)    [100%] 1 of 1 ✔
[5b/d600c5] process > transform_authors (1)           [100%] 1 of 1 ✔
[fd/82ece1] process > apply_geolocation_rules (1)     [100%] 1 of 1 ✔
[85/7971c9] process > merge_user_metadata (1)         [100%] 1 of 1 ✔
[d7/4fa323] process > ndjson_to_tsv_and_fasta (1)     [100%] 1 of 1 ✔
[fe/bed7cd] process > post_process_metadata (1)       [100%] 1 of 1 ✔
/Users/jchang3/github/j23414/mini_nf/modules/work/fe/bed7cd20106391324b823ea785df7b/metadata.tsv
Completed at: 29-Dec-2022 15:50:48
Duration    : 1m 28s
CPU hours   : (a few seconds)
Succeeded   : 13
```

And final output files:

```
ls -ltr results

#> results/
#> |_ingest/
#>   |_fetch_general_geolocation_rules/general_geolocation_rules.tsv
#>   |_fetch_from_genbank/genbank_186536.ndjson
#>   |_transform_field_names/genbank_186536_tfn.ndjson
#>   |_transform_string_fields/genbank_186536_tfn_tsf.ndjson
#>   |_transform_strain_names/genbank_186536_tfn_tsf_tsn.ndjson
#>   |_transform_date_fields/genbank_186536_tfn_tsf_tsn_tdf.ndjson
#>   |_transform_genbank_location/genbank_186536_tfn_tsf_tsn_tdf_tgl.ndjson
#>   |_transform_string_fields2/genbank_186536_tfn_tsf_tsn_tdf_tgl_tsf.ndjson
#>   |_transform_authors/genbank_186536_tfn_tsf_tsn_tdf_tgl_tsf_ta.ndjson
#>   |_apply_geolocation_rules/genbank_186536_tfn_tsf_tsn_tdf_tgl_tsf_ta_agr.ndjson
#>   |_merge_user_metadata/genbank_186536_tfn_tsf_tsn_tdf_tgl_tsf_ta_agr_mum.ndjson
#>   |_ndjson_to_tsv_and_fasta/
#>   |  |_raw_metadata.tsv
#>   |  |_sequences.fasta                 # <= FINAL OUTPUT
#>   |_post_process_metadata/metadata.tsv # <= FINAL OUTPUT
```

This pipeline is currently pulling Ebola sequences as an example, but feel free to modify the NCBI Taxon ID to a different virus:

https://github.com/j23414/mini_nf/blob/f766ec8be26ae3998dc29d0908623c554ffef2c4/modules/ingest.nf#L420
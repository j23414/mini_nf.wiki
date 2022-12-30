```
(nextstrain) pathogens % nextflow run mkpx_ingest.nf 
N E X T F L O W  ~  version 22.10.0
Launching `mkpx_ingest.nf` [clever_mayer] DSL2 - revision: 88e5cd9c95
executor >  local (9)
[46/625c09] process > nextclade_dataset (1)           [100%] 2 of 2 ✔
[71/152c3f] process > fetch_from_genbank              [100%] 1 of 1 ✔
[b9/e3590a] process > get_monkeypox_ingest_configs    [100%] 1 of 1 ✔
[f7/5b0fab] process > fetch_general_geolocation_rules [100%] 1 of 1 ✔
[d0/b484e6] process > concat_geolocation_rules        [100%] 1 of 1 ✔
[f2/b53265] process > transform (1)                   [100%] 1 of 1 ✔
[ee/5cb9be] process > nextclade_align (2)             [100%] 2 of 2 ✔
[[sources:[genbank], transform:[field_map:[collected=date, submitted=date_submitted, genbank_accession=accession, submitting_organization=institution], strain_regex:^.+$, strain_backup_fields:[accession], date_fields:[date, date_submitted], expected_date_formats:[%Y, %Y-%m, %Y-%m-%d, %Y-%m-%dT%H:%M:%SZ], titlecase:[abbreviations:[USA], articles:[and, d, de, del, des, di, do, en, l, la, las, le, los, nad, of, op, sur, the, y], fields:[region, country, division, location]], authors_field:authors, authors_default_value:?, abbr_authors_field:abbr_authors, geolocation_rules_url:https://raw.githubusercontent.com/nextstrain/ncov-ingest/master/source-data/gisaid_geoLocationRules.tsv, local_geolocation_rules:./source-data/geolocation-rules.tsv, annotations:./source-data/annotations.tsv, annotations_id:accession, id_field:accession, sequence_field:sequence, metadata_columns:[accession, genbank_accession_rev, strain, date, region, country, division, location, host, date_submitted, sra_accession, abbr_authors, reverse, authors, institution]]], /Users/jchang3/github/j23414/mini_nf/pathogens/work/ee/5cb9be523fdad130543bdb805e60f3/source-data, /Users/jchang3/github/j23414/mini_nf/pathogens/work/ee/5cb9be523fdad130543bdb805e60f3/alignment_aln.fasta, /Users/jchang3/github/j23414/mini_nf/pathogens/work/ee/5cb9be523fdad130543bdb805e60f3/metadata_raw.tsv, /Users/jchang3/github/j23414/mini_nf/pathogens/work/ee/5cb9be523fdad130543bdb805e60f3/insertions.csv, /Users/jchang3/github/j23414/mini_nf/pathogens/work/ee/5cb9be523fdad130543bdb805e60f3/translations.zip]
Completed at: 30-Dec-2022 11:12:34
Duration    : 9m 22s
CPU hours   : 0.2
Succeeded   : 9
```
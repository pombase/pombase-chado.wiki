## Location

https://curation.pombase.org/dumps/latest_build/logs/ or https://www.pombase.org/nightly_update/logs/

### Contig files

The gene structures are loaded from EMBL format files in the [[Subversion repository|Subversion-Repository]]:

### Logs files from loading the contig files:

`all_warnings.txt` - the main log file containing all load warnings

Each type of warning is also written to one of these files:

#### `cv_name_mismatches.txt`
 - the CV name at the start of a term field of an annotation doesn't match the `cv` qualifier.  eg. `term=sequence feature, transmembrane helices; cv=seq_feat`
#### `db_xref_problems.txt`
 - a db_xref is missing
#### `duplicated_sub_qual_problems.txt`
 - a qualifier is duplicated
#### `evidence_problems.txt`
 - missing or unknown evidence code
#### `feature_warnings.txt`
  - there is no CDS feature corresponding to the `/systematic_id` in a UTR or intron
  - or a CDS has no `/systematic_id`
#### `mapping_problems.txt`
 - a term is missing from a mapping file
#### `misc_term_warnings.txt`
 - problems with IDs in `/GO` annotation
#### `mismatches.txt`
 - cases where the cv name in the term doesn't match the cv qualifier eg.
    `/controlled_curation="term=sequence feature, transmembrane helices; cv=seq_feat; date=19700101"`

#### `ortholog_problems.txt`
 - warn if a human or cerevisiae gene from an ortholog annotation isn't in Chado

#### `pseudogene_mismatches.txt` -
#### `qualifier_problems.txt` -
#### `synonym_match_problems.txt` -
#### `target_problems.txt` -
#### `unknown_cv_names.txt` -
#### `unknown_term_names.txt` -
 


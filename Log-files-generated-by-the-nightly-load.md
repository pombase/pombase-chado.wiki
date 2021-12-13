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
 - a human or cerevisiae gene from an ortholog annotation isn't in Chado
 - the ortholog couldn't be store in Chado, perhaps because of a duplicate

#### `pseudogene_mismatches.txt`
 - feature has `/colour=13` but isn't a pseudogene

#### `qualifier_problems.txt`
 - general qualifier problems

#### `synonym_match_problems.txt`
 - more than one term is found by synonym in Chado for a term name in an annotation 

#### `target_problems.txt`
 - unused?

#### `unknown_cv_names.txt`
 - `cv=` has a name that isn't in Chado

#### `unknown_term_names.txt`
 - `term=` has a term name that isn't in Chado

### Log files generated after loading the contig files:

All these log files have a date and time prefix so the file names look like: `log.2021-12-11-23-30-05.biogrid-load-output`

#### add-missing-allele-names

#### allele-comments

#### allele-synonyms

#### alleles_of_type_other

#### annotation_counts_by_cv

#### biogrid-load-output

#### compara-orth-load-output

#### curation-tool-data-load-output

#### disease_associations

#### excluded_fypo_terms

#### excluded_fypo_terms_softcheck

#### excluded_go_terms_softcheck

#### export_warnings

#### extension_relation_counts

#### fix-allele-names

#### gaf-load-output

#### go-filter-uniprot-duplicates

#### go-term-mapping

#### kegg-pathway

#### legacy_go_from_contigs

#### malacards_data

#### manual-1-1-orths-output

#### manual-multi-orths-output

#### modification

#### phenotypes_from_PMID_..._phaf

One file for each PHAF file we load

#### protein_family_term_annotation

#### qualifier_counts_by_cv

#### qualitative

#### quantitative

#### web-json-write


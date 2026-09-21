### SGD features

Data file: `/var/pomcur/sources/sgd_yeastmine_genes.tsv`

Update by running:

```sh
pombase-legacy/etc/query_yeastmine_genes.py > /var/pomcur/sources/sgd_yeastmine_genes.tsv.new &&
  cp /var/pomcur/sources/sgd_yeastmine_genes.tsv /var/pomcur/sources/sgd_yeastmine_genes.tsv.old &&
  cp /var/pomcur/sources/sgd_yeastmine_genes.tsv.new /var/pomcur/sources/sgd_yeastmine_genes.tsv
```

### RNAcentral structures

From here: https://rnacentral.org/expert-database/pombase \
Click on "Browse all PomBase sequences" to get to this list: \
https://rnacentral.org/search?q=expert_db:%22PomBase%22

Then tick the "Secondary structure: available" checkbox to get:
https://rnacentral.org/search?q=expert_db:%22PomBase%22%20AND%20has_secondary_structure:%22True%22

Use menu: Download -> RNAcentral ids

The filename will be something like `372c0371-ecc2-40ff-9b66-8470b6cf51c3.txt.gz`

```sh
cd /tmp/
curl --compressed https://curation.pombase.org/dumps/latest_build/misc/gene_IDs_names_products.tsv > /tmp/gene_IDs_names_products.tsv

gzip -d < 372c0371-ecc2-40ff-9b66-8470b6cf51c3.txt.gz |
   pombase-scripts/format_rnacentral_data.pl > /tmp/rna_genes_with_2d_structure.tsv

cp /tmp/rna_genes_with_2d_structure.tsv pombe-embl/supporting_files
```

Then SVN commit `supporting_files/rna_genes_with_2d_structure.tsv`
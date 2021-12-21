### SGD features

Data file: `/var/pomcur/sources/sgd_yeastmine_genes.tsv`

Update by running:

```sh
pombase-legacy/etc/query_yeastmine_genes.py > /var/pomcur/sources/sgd_yeastmine_genes.tsv.new &&
  cp /var/pomcur/sources/sgd_yeastmine_genes.tsv /var/pomcur/sources/sgd_yeastmine_genes.tsv.old &&
  cp /var/pomcur/sources/sgd_yeastmine_genes.tsv.new /var/pomcur/sources/sgd_yeastmine_genes.tsv
```

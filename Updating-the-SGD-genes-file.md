### (re-)creating the SGD data file

In the `pombase-legacy` directory, run:

```
uv run --python 3.9 --with pandas --with intermine --with requests ./etc/query_yeastmine_genes.py > /var/pomcur/sources/sgd_yeastmine_genes.tsv
```

or if the modules are installed:

```
./etc/query_yeastmine_genes.py > /var/pomcur/sources/sgd_yeastmine_genes.tsv
```

This script requires the [InterMine python package](https://pypi.org/project/intermine/)
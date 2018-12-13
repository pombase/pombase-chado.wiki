### PomBase Chado loader types

The wrapper script for the loaders is `pombase-import.pl` which has six main arguments:

- config file in YAML format
- loader type (run `pombase-import.pl` with no arguments for a list)
  - there are loader specific flags which must come after the loader type in the command line
  - see below for examples
- host name
- database name
- database user
- database password

#### Generic

eg.
```
cd pombase-chado
./script/pombase-import.pl ../pombase-legacy/load-pombase-chado.yaml generic-annotation \
   --organism-taxonid=4896 localhost pombase-test-database user pw < generic.tsv)
```
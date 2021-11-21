## Nightly update

### Cron job

```
(cd $HOME/git/pombase-legacy; git pull) && $HOME/git/pombase-legacy/etc/nightly_load 
```

The `nightly_load` script:
 - gets the latest versions of data, code and config from Git (`git pull`)
   - `https://github.com/pombase/pombase-config`
   - `https://github.com/pombase/pombase-chado`
   - `https://github.com/pombase/pombase-legacy`
   - `https://github.com/pombase/website`
   - `https://github.com/pombase/chobo`
 - runs `pombase-legacy/script/make-db` to:
   - create a new temporary database (eg. `pombase-chado-base-2021-11-20`)
   - initialise it with a Chado schema from `pombase-legacy/pombase-chado-base.dump`
   - updates local copies of ontologies (GO, SO, PRO, FYPO)
   - loads OBO files into `pombase-chado-base-2021-11-20`
   - loads misc. PomBase specific OBO files
   - populate cvtermpath using owltools (via `pombase-chado/script/relation-graph-chado-closure.pl`)
   - create PomBase specific materialized views
 - runs `pombase-legacy/etc/load-all.sh` to:
   - create `pombase-build-2021-11-20` using `pombase-chado-base-2021-11-20` as a template
   - 
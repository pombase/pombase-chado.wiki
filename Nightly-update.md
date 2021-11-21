## Nightly update

### Cron job

```
(cd $HOME/git/pombase-legacy; git pull) && $HOME/git/pombase-legacy/etc/nightly_load 
```

The `nightly_load` script:
 - runs `pombase-legacy/script/make-db` to:
   - create a new temporary database (`pombase-chado-base-2021-11-20`)
   - initialise it with a Chado schema from `pombase-legacy/pombase-chado-base.dump`
   - updates local copies of ontologies (GO, SO, PRO, FYPO)
   - 
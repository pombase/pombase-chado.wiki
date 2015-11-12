## Building Chado

### stage 1:
    (cd ~/git/pombase-chado; git pull) && (cd ~/git/pombase-legacy; git pull) &&
    (cd ~/git/pombase-legacy;
     OWLTOOLS_CHADO_CLOSURE=/home/kmr44/git/pombase-chado/script/owltools-chado-closure.pl \
     PERL5LIB=$HOME/git/pombase-chado \
     time nice -19 ./script/make-db 2015-11-10 localhost kmr44 kmr44)

Change "2015-11-10" to the release date.

### stage 2:

     (date; cd /home/kmr44/chado/embl_load/; rm sapiens_genes cerevisiae_genes; \
      (cd ~/git/pombase-legacy; git pull); (cd ~/git/pombase-chado; git pull);
       date; time nice -19 ~/git/pombase-legacy/etc/load-all.sh \
       oliver0 pombase-build-2015-11-09-v1 kmr44 kmr44 v55 2015-09-09; date) 2>&1 | tee log

Change "pombase-build-2015-11-09-v1" to the DB name at the end of make-db.  Change "v55" to the _previous_ release number and change "2015-09-09" to the _previous_ release date.

## Releasing Chado

Run in the pombase-legacy:

    etc/release-chado.sh BUILD_NAME vVERSION

eg.

    etc/release-chado.sh pombase-build-2015-11-09-v1-l1 v56

The BUILD_NAME should be the Chado database name and the name of the release directory in /var/www/pombase/dumps/builds/


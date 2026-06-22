### Running InterProScan V6

```sh
INTERPROSCAN_DATE=`date --iso-8601`
mkdir -p /data/pombase/interproscan6/$INTERPROSCAN_DATE
cd /data/pombase/interproscan6/$INTERPROSCAN_DATE
INTERPROSCAN_VERSION=6.0.1
(cd ~/git/pombase-domain-process; git pull)
```

Optional: update `deeptmhmm_pombe_peptide.fa.json` (18 hours):
```sh
nextflow run ebi-pf-team/interproscan6 -r $INTERPROSCAN_VERSION -profile docker --datadir data --interpro latest --input pombe_peptide.fa --max-workers 1 -c /data/pombase/interproscan6/licensed.conf --applications deeptmhmm

cp pombe_peptide.fa.json /var/pomcur/sources/interpro/deeptmhmm_pombe_peptide.fa.json
```

Run InterProScan and process the results:
```
INTERPROSCAN_VERSION=6.0.1
(cd ~/git/pombase-domain-process; git pull)
nice -19 bash -x ~/git/pombase-domain-process/etc/run_and_process_interpro.sh $INTERPROSCAN_VERSION
```

If successful, this produces `pombe_domain_results.json` and `japonicus_domain_results.json`

```sh
cp pombe_domain_results.json /var/pomcur/sources/interpro/
sudo cp japonicus_domain_results.json /var/pomcur/japonicus_sources/japonicus_domain_results.json
sudo chown japonicus:japonicus /var/pomcur/japonicus_sources/japonicus_domain_results.json
```


### Previous instructions: Running `InterProScan V5` on the server

#### Quick version:

Follow download instructions here: https://interproscan-docs.readthedocs.io/en/latest/HowToDownload.html

```sh
cd /data/pombase/interproscan
INTERPROSCAN_VERSION=5.75-106.0
wget https://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/$INTERPROSCAN_VERSION/interproscan-$INTERPROSCAN_VERSION-64-bit.tar.gz
tar -pxvzf interproscan-$INTERPROSCAN_VERSION-64-bit.tar.gz &&
  cd interproscan-$INTERPROSCAN_VERSION &&
  nice -19 bash -x ~/git/pombase-domain-process/etc/run_and_process_interpro.sh
```

If successful, this produces `$INTERPROSCAN_VERSION/pombe_domain_results.json` and `$INTERPROSCAN_VERSION/japonicus_domain_results.json`

```
cp pombe_domain_results.json /var/pomcur/sources/interpro/
sudo cp japonicus_domain_results.json /var/pomcur/japonicus_sources/japonicus_domain_results.json
sudo chown japonicus:japonicus /var/pomcur/japonicus_sources/japonicus_domain_results.json
```

#### Alternative: run InterProScan manaully

Follow download instructions here: https://interproscan-docs.readthedocs.io/en/latest/HowToDownload.html

```sh
INTERPROSCAN_VERSION=interproscan-5.69-101.0
tar -pxvzf $INTERPROSCAN_VERSION-bit.tar.gz
cd $INTERPROSCAN_VERSION
python3 setup.py -f interproscan.properties
```

Get protein data:
```sh
curl https://curation.pombase.org/dumps/latest_build/fasta/feature_sequences/peptide.fa.gz | gzip -d | perl -pne 's/\*$//' > pombe_peptide.fa
```

Run InterProScan:
```sh
PATH=/usr/local/jdk-14.0.1/bin:$PATH nice -19 ./interproscan.sh -i pombe_peptide.fa -f json
```

Run domain processor:
```
PATH=/usr/local/tmhmm-2.0c/bin:$PATH /var/pomcur/bin/pombase-domain-process -v $INTERPROSCAN_VERSION -p pombe_peptide.fa -i pombe_peptide.fa.json -o pombe_domain_results.json
```

If successful:
```
mv pombe_domain_results.json /var/pomcur/sources/interpro/
```

### Old system: parse `match_complete.xml.gz`

Create a backup of /var/pomcur/sources/interpro/pombe_domain_results.json

Then, in a temporary directory:

 - download XML with:                               
    wget -N ftp://ftp.ebi.ac.uk/pub/databases/interpro/current/match_complete.xml.gz

 - then run:

   `  PATH=/usr/local/tmhmm-2.0c/bin:$PATH /var/pomcur/bin/pombase-domain-process -p "postgres://kmr44:kmr44@localhost/pombase-build-2018-03-20" -i <(gzip -d < match_complete.xml.gz) -o pombe_domain_results.json`
    
   (changing `pombase-build-2018-03-20` to the latest database)
 - move pombe_domain_results.json to /var/pomcur/sources/interpro/ on success.
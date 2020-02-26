Create a backup of /var/pomcur/sources/interpro/pombe_domain_results.json

Then, in a temporary directory:

 - download XML with:                               
    wget -N ftp://ftp.ebi.ac.uk/pub/databases/interpro/current/match_complete.xml.gz

 - then run:

   `  PATH=/usr/local/tmhmm-2.0c/bin:$PATH /var/pomcur/bin/pombase-domain-process -p "postgres://kmr44:kmr44@localhost/pombase-build-2018-03-20" -i <(gzip -d < match_complete.xml.gz) -o pombe_domain_results.json`
    
   (changing `pombase-build-2018-03-20` to the latest database)
 - move pombe_domain_results.json to /var/pomcur/sources/interpro/ on success.


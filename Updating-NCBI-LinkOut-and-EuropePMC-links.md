(From /data/pombase/MAH_archive/MAH_task_notes/linkout.txt)

#### Summary

Nothing has changed since we got the linking to PomBase publication
pages set up (it was quick and easy with NCBI; a morass of
communication failures and false starts and trips round houses with
EuropePMC).

All we have to do now is update PubMed ID list periodically. NCBI
requires minimum yearly, maximum weekly, so I do it on the first
working day of each month. When I do the update, NCBI sends an
auto-reply to the helpdesk (and to me, until I go). There's radio
silence from EuropePMC unless there's a problem.

#### Preparing the PMID file

Get the file of publications with annotations:
https://curation.pombase.org/dumps/latest_build/publications_with_annotations.txt

Remove the 'PMID:' prefixes. Name the resulting file
`holdings.uid'. Send it to NCBI uncompressed; gzip it for EuropePMC.

#### Sending the file

The fun thing about this is that both NCBI and EuropePMC use FTP ("how
quaint"), so you'll have to have an ftp client working.

For some reason, I have to manually specify binary mode for EuropePMC
but not for NCBI. Maybe it's because EuropePMC takes gzipped files.

For each site, log in (details below), switch to "our" directory, and
'put' the updated file. That's it.

NCBI
Server: ftp-private.ncbi.nlm.nih.gov
Username: pombase
Password: REDACTED - [SEE linkout.txt](/data/pombase/MAH_archive/MAH_task_notes/linkout.txt)
PomBase directory: holdings
command: put holdings.uid

EuropePMC
 - Server: labslink.ebi.ac.uk
 - Username: elinks
 - Password: REDACTED - [SEE linkout.txt](/data/pombase/MAH_archive/MAH_task_notes/linkout.txt)
 - PomBase directory: REDACTED - [SEE linkout.txt](/data/pombase/MAH_archive/MAH_task_notes/linkout.txt)
     - Note from EuropePMC email: "That folder is hidden. So, if you
       use an FTP client with a graphic user interface, you will need
       to enter the above folder name in the remote path field."
 - commands:
   - binary
   - put holdings.uid.gz


#### Additional notes

Copies of the static files are stored in pombe-embl/documentation/:
  - NCBI_LinkOut_pombaseresources.xml
  - NCBI_LinkOut_providerinfo.xml

Places to find LinkOut documentation:
  - https://www.ncbi.nlm.nih.gov/books/NBK3806/
  - https://www.ncbi.nlm.nih.gov/projects/linkout/doc/nonbibfaq.shtml

EuropePMC link documentation
  - http://europepmc.org/LabsLink

The PDB data is loaded each night from:
```
pombe-embl/external_data/protein_structure/systematic_id_to_pdbe_mapping.tsv
```

This file is used:
  - by the nightly load to populate Chado with PDB IDs which allows the web code to know when to show the PDB structure widget and what PDB IDs area available
  - by the web site processing code ([pombase-chado-json](https://github.com/pombase/pombase-chado-json)) to add the method and resolution to the PDB table on the web pages (see the [pot1 page](https://www.pombase.org/gene/SPAC26H5.06) for an example) 

The data file needs to be updated occasionally to get the latest structures.

Steps 
 - use the [PDBe Advanced search](https://www.ebi.ac.uk/pdbe/entry/search/index/?advancedSearch%3Atrue) to search for all PDB entries with genus "Schizosaccharomyces"
 - [example search results](https://www.ebi.ac.uk/pdbe/entry/search/index/?searchParams=%7B%22q_genus%22:%5B%7B%22value%22:%22schizosaccharomyces%22,%22condition1%22:%22AND%22,%22condition2%22:%22Equal%20to%22%7D%5D,%22resultState%22:%7B%22tabIndex%22:0,%22paginationIndex%22:1,%22perPage%22:%2210%22,%22sortBy%22:%22Sort%20by%22%7D%7D)
 - on the results page, use "Select All" in the "Download" dialog
 - save the results as CSV to: `pombe-embl/external_data/protein_structure/pdbe_all_schizosaccharomyces_entries.csv`
 - in the `pombe-embl/external_data/protein_structure/` directory run:
   - `./process_pdbe_data_file.py ../../ftp_site/pombe/names_and_identifiers/PomBase2UniProt.tsv pdbe_all_schizosaccharomyces_entries.csv > systematic_id_to_pdbe_mapping.tsv`
 - `svn commit pdbe_all_schizosaccharomyces_entries.csv systematic_id_to_pdbe_mapping.tsv`



(Historical GitHub issue: https://github.com/pombase/website/issues/1997)

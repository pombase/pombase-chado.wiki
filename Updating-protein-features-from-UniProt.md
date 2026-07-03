In `pombe-embl`:
```
curl -L 'https://rest.uniprot.org/uniprotkb/stream?compressed=true&fields=accession%2Cid%2Cft_act_site%2Cft_binding%2Ccc_catalytic_activity%2Ccc_cofactor%2Ckinetics%2Cft_transit%2Cft_signal%2Ccc_ptm%2Cft_mod_res%2Cxref_pombase%2Cft_strand%2Cft_helix%2Cft_turn%2Cft_propep%2Cft_chain%2Cft_carbohyd%2Cft_disulfid%2Cft_lipid%2Csequence&format=tsv&query=%28%28organism_id%3A284812%29%29' |
   gzip -dv | perl -pne 's/\tPomBase\t/\tUniquename\t/' > external_data/new_uniprot_data_from_api.tsv
```
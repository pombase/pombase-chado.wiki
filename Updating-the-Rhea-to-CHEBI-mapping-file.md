### Updating mapping file using a Rhea SPARQL query

`/var/pomcur/sources/rhea_chebi_id_mapping-2026-05-19.csv`

#### From the Rhea helpdesk:

```sparql
SELECT ?rhea ?chebi ?name
WHERE
{
  ?rhea rdfs:subClassOf rh:Reaction .
  ?rhea rh:side/rh:contains/rh:compound ?compound .
  #
  # the ChEBI can be used either as a small molecule, the reactive part of a macromolecule or as a polymer.
  #
  ?compound (rh:chebi|(rh:reactivePart/rh:chebi)|rh:underlyingChebi) ?chebi .
  ?chebi up:name ?name .
}
ORDER BY ?rhea ?chebi ?name
```

You can remove the '?name' if you want just the IDs.

Then press the "CSV" button to download a csv file.

##### Optional step:

With a bit of Perl you can convert this to tsv and also strip out the RDF namespaces, e.g.

```sh
file=...
cat $file.csv | \
perl -MText::CSV \
     -ne 'BEGIN { $csv = Text::CSV->new({ binary => 1 }) }' \
     -ne 'if ($csv->parse($_)) { $_ = join("\t", $csv->fields()); }' \
     -ne 's|[http://purl.obolibrary.org/obo/||g](http://purl.obolibrary.org/obo/%7C%7Cg);' \
     -ne 's|[http://rdf.rhea-db.org/||g](http://rdf.rhea-db.org/%7C%7Cg);' \
     -ne 'print "$_\n";' > $file.tsv
```
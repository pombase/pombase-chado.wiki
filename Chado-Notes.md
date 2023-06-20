### PomBase Chado notes

This page documents PomBase Chado ideas that are extensions or otherwise unique to PomBase.

#### Alleles

Alleles are stored as features with SO type `allele`.

Allele feature have these possible featureprops:
- allele_type - see below
- canto_session - the Canto session ID if this allele was created in Canto 
- description - eg. "A123K", "1-159,274-372", "119->opal"

##### Allele types

- nonsense_mutation
- deletion
- nucleotide_mutation
- partial_amino_acid_deletion
- other
- partial_nucleotide_deletion
- unrecorded
- wild_type
- unknown
- amino_acid_mutation


#### Genotype modelling

Genotypes are stored as features with SO type `genotype`.  `allele` features are `part_of` `genotype` feature via the `feature_relationship` table.  Genotypes have uniquenames like "8c6ccb0ae9834279-genotype-7" that aren't meant to displayed.  Some genotype have a `name` that may be useful on gene pages but this needs discussion.

The expression of an allele is stored as a `feature_relationshipprop` of the `part_of` relation.

##### Genotype featureprops

The following featureprops may be stored for a genotype:
- `genotype_background` the background for the genotype (optional)

#### Genotype/phenotype annotation

Phenotypes are annotated to genotypes via the `feature_cvterm` table

#### Annotation extensions

See the [GMOD extension docs](http://wiki.geneontology.org/index.php/Annotation_Extension) for an overview.

##### Cvterm names
We store extensions using a post-composed terms in the `cv` "PomBase annotation extension terms".  The new term names have the form "\<term name> \[\<extension relation name>] \<extension relation object> ...".  eg. "O-phospho-L-threonine \[absent_during] mitotic G1 phase".  There may be multiple extensions:
- "decreased protein kinase activity \[assayed_enzyme] SPCC24B10.07 \[assayed_substrate] SPBC16G5.15c \[has_expressivity] high"
- "cell pole \[dependent_on] actin cytoskeleton \[occurs_during] mitotic M phase"

The relation objects can be terms or can be genes as with dependent_on() here:
- "medial cortical node \[dependent_on] SPAC57A10.02 \[exists_during] mitotic interphase"

##### Relationships in Chado

The new post-composed term is an `is_a` child of the original term.  eg. "O-phospho-L-threonine \[absent_during] mitotic G1 phase" `is_a` "O-phospho-L-threonine".  That relation is stored in the usual Chado way in the `cvterm_relationship` table.


##### GAF output

When exported as GAF that last example would look like this in column 16:
- "dependent_on(PomBase:SPAC57A10.02),exists_during(GO:0051329)"


##### See also:
- http://gmod.827538.n3.nabble.com/Storing-GO-annotation-extensions-in-Chado-td3151946.html#a3222112
- http://gmod.org/wiki/Chado_CV_Module#Post-coordinating_Terms

#### Views

`pombase_feature_cvterm_ext_resolved_terms`

Has the columns and rows of the `feature_cvterm` table but with three extra columns:
   base_cvterm_name
   base_cvterm_id
   base_cv_name

If the cvterm_id in a row refers to an annotation extension term (like
"O-phospho-L-serine [present_during] mitotic M phase") then the
base_cvterm_id (and friends) will refer to the parent of the term -
"O-phospho-L-serine" in this case.

If the cvterm_id is a normal term, base_cvterm_id will be the same as
cvterm_id.


#### Extra phenotype details

See: https://github.com/pombase/pombase-chado/issues/1066 and https://github.com/pombase/pombase-chado/issues/1087

These details are stored as `feature_cvtermprop` values with the following types:

 - allele_variant (eg. "III:g.1837499_1840092del")
 - annotation_phenotype_score (eg. "fitness_log2(-3.74)" or "normalised_difference(-0.225)")
 - condition_detail (for temperature and concentration)
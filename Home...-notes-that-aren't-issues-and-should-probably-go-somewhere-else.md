## # _ is wildcard suffix for graph names

## loinc_rxnorm_snomed.brf.gz Imported successfully in 13m 59s. 

## What drivetrain class "documents" Acorn classes and predicates?
> RunDrivetrainProcess.validateGraphModelTerms()

## Synthea OMOP ETL: measurement some units wrong

Had to manually assert units for BP

```SQL
select
	m.*,
	c.vocabulary_id,
	(case
		when m.unit_source_value = 'mmHg' then 8876 
		else m.unit_concept_id
	end ) as more_units
from
	cdm_synthea10.measurement m
join cdm_synthea10.concept c on
	m.measurement_source_concept_id = c.concept_id
```

In the context of blood cell counts, K/ul should be interpreted as thousands/microliter 

|measurement_source_concept_id|vocabulary_id|concept_code|concept_name|concept_code|concept_name|unit_concept_id|count|
|-----------------------------|-------------|------------|------------|------------|------------|---------------|-----|
|3010813|LOINC|26464-8|Leukocytes [#/volume] in Blood|K/uL|Kelvin per microliter|8792|2|

## try to create a bad recipe that will result in a log message
use the required if predicate
  
## time stamp modeling may not be exactly right 
stamps are being used for datums, starts and ends are being used for processes
the nature of OMOP drug_exposure (prescriptions?) and condition_occurrence (diagnoses) are still unclear, but are being modeled as data to match our previous work with PDS
additionally time/date modeling could be done multiple ways (OBI vs APOLLO)

## previous style for provenance included JDBC DSN

```Turtle
drivetrain:ProcProvDatabaseAnnotation
  a drivetrain:DatatypeConnectionRecipe ;
  drivetrain:multiplicity drivetrain:1-1 ;
  drivetrain:subject ontologies:TURBO_0010404 ;
  drivetrain:predicate drivetrain:database ;
  drivetrain:object "jdbc:postgresql://localhost:5432/syntheaomop_post_icbo?currentSchema=cdm_synthea10" ;
.
```

## parthood assumptions may cause under-instantiation

_even if they are in separate recipes?_

- Are all measurements part of an Enc? NO.
- Are all diagnoses part of an Enc?
- Are all prescriptions part of an Enc?

## axioms aren't required for data item provenance, are they?

```Turtle
drivetrain:DiagMentionAxiomSource
  a drivetrain:ObjectConnectionToInstanceRecipe ;
  drivetrain:multiplicity drivetrain:1-1 ;
  drivetrain:object obo:OGMS_0000073 ;
  drivetrain:predicate owl:annotatedSource ;
  drivetrain:subject owl:Axiom ;
  drivetrain:subjectUsesContext drivetrain:DiagMentionAxiomContext ;
.

drivetrain:DiagMentionAxiomProp
  a drivetrain:ObjectConnectionToTermRecipe ;
  drivetrain:multiplicity drivetrain:many-1 ;
  drivetrain:object obo:IAO_0000142 ;
  drivetrain:predicate owl:annotatedProperty ;
  drivetrain:subject owl:Axiom ;
  drivetrain:subjectUsesContext drivetrain:DiagMentionAxiomContext ;
.

drivetrain:DiagMentionAxiomTarget
  a drivetrain:ObjectConnectionToTermRecipe ;
  drivetrain:multiplicity drivetrain:many-1 ;
  drivetrain:object drivetrain:CondMentionedClassList ;
  drivetrain:predicate owl:annotatedTarget ;
  drivetrain:subject owl:Axiom ;
  drivetrain:subjectUsesContext drivetrain:DiagMentionAxiomContext ;
.

drivetrain:DiagMentionAxiomHasDbXref
  a drivetrain:ObjectConnectionToInstanceRecipe ;
  drivetrain:multiplicity drivetrain:1-1 ;
  drivetrain:object ontologies:TURBO_0010404 ;
  drivetrain:objectUsesContext drivetrain:DiagMentionAxiomContext ;
  drivetrain:predicate oboInOwl:hasDbXref ;
  drivetrain:subject owl:Axiom ;
  drivetrain:subjectUsesContext drivetrain:DiagMentionAxiomContext ;
.

drivetrain:DiagMentionAxiomDbXrefHasRepresentation
  a drivetrain:DatatypeConnectionRecipe ;
  drivetrain:multiplicity drivetrain:1-1 ;
  drivetrain:object drivetrain:condition_type_LiteralValue ;
  drivetrain:predicate ontologies:TURBO_0010094 ;
  drivetrain:subject ontologies:TURBO_0010404 ;
  drivetrain:subjectUsesContext drivetrain:DiagMentionAxiomContext ;
.

drivetrain:DiagMentionAxiomDbXrefPartOfColumn
  a drivetrain:ObjectConnectionToTermRecipe ;
  drivetrain:multiplicity drivetrain:many-1 ;
  drivetrain:object ontologies:TURBO_0010605 ;
  drivetrain:predicate obo:BFO_0000050 ;
  drivetrain:subject ontologies:TURBO_0010404 ;
  drivetrain:subjectUsesContext drivetrain:DiagMentionAxiomContext ;
.

drivetrain:DiagKeyDenotesProv4Mention
  a drivetrain:ObjectConnectionToInstanceRecipe ;
  drivetrain:multiplicity drivetrain:1-1 ;
  drivetrain:object ontologies:TURBO_0010404 ;
  drivetrain:objectUsesContext drivetrain:DiagMentionAxiomContext ;
  drivetrain:predicate obo:IAO_0000219 ;
  drivetrain:referencedInGraph properties:expandedNamedGraph ;
  drivetrain:subject ontologies:TURBO_0010433 ;
  drivetrain:subjectUsesContext drivetrain:KeyContext ;
.
```
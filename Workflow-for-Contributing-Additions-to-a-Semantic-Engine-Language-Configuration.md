On this page I will try to outline the process that has worked for me in the past for adding on to a pre-existing Semantic Engine Language configuration, in order to incorporate new types of data. This workflow is one of many possible ways to approach this task, and it is just what has worked for me.

**Step 1: Determine which pre-existing components to use**

Think conceptually about your data source and how data from it will be represented. Will it fit into the model defined in a pre-existing Graph Specification? If so, how will it connect to already modeled entities? Have other types of data from this data source already been incorporated? If so, probably using the pre-existing Transformation Instruction Set would be appropriate. If not, a new Transformation Instruction Set perhaps should be created.

**Step 2: Analyze what is already in the configuration**

Review the current Graph Specification model and the Transformation Instruction Set for the relevant data source. What Update Specifications already exist? Would the new data be better added on to a pre-existing Update Specification, or should a new Update Specification be created?

**Step 3: Create some toy shortcuts and expanded triples as a reference**

NOTE: Carnival has been modified to generate cohorts based on a custom list of EMPIs. Using this feature with a small number of EMPI samples would facilitate the creation of toy shortcuts that use real data.

Review the fields that will be included from the data source and blueprint some simple shortcut and expanded triples. Shortcut triples can now be generated using Carnival with a custom EMPI list. Make sure to include any relevant connections to elements already in the model. For example, let's say we want to tack on data about Measurements to Healthcare Encounters (`obo:OGMS_0000097`) and Homo Sapiens (`obo:NCBITaxon_9606`) that are already in the model. Below in the shortcut triples, we reference the `:shortcutEncounter` because that is the URI that Carnival will have access to; it doesn't know the expanded URIs of Healthcare Encounters because they haven't been created yet. We will then need to reference the connection from a `:shortcutEncounter` to an `obo:OGMS_0000097` and from an `obo:OGMS_0000097` to an `obo:NCBITaxon_9606`.

```
Shortcut triples:

:shortcutEncounter1 :scEnc2ScMeas :shortcutMeasurement1 .
:shortcutEncounter1 rdf:type :shortcutEncounter .
:shortcutMeasurement1 rdf:type :shortcutMeasurement .
:shortcutMeasurement1 :scMeasHasUnitLabel :someUnitTerm .
:shortcutMeasurement1 :scMeasHasType :someMeasurementTypeTerm .
:shortcutMeasurement1 :scMeasHasValue "1"^^xsd:integer .

Expanded triples:

:shortcutMeasurement1 turbo:TURBO_0010113 :expandedMeasurement1 .
:expandedMeasurement1 rdf:type :someMeasurementTypeTerm .
:shortcutMeasurement1 rdf:type :shortcutMeasurement .
:expandedEncounter1 obo:OBI_0000299 :expandedMeasurement1 .
:expandedEncounter1 rdf:type obo:OGMS_0000097 .
:expandedMeasurement1 obo:IAO_0000136 :expandedPerson1 .
:expandedPerson1 rdf:type obo:NCBITaxon_9606 .
:expandedMeasurement1 obo:IAO_0000039 :someUnitTerm .
:expandedMeasurement1 obo:OBI_0001938 :valSpec1 .
:valSpec1 a obo:OBI_0001933 .
:valSpec1 obo:OBI_0002135 "1"^^xsd:integer .
```

Start to conceptualize what recipes would need to be created and what pre-existing recipes would have to be referenced in order to build this expanded pattern from the shortcut pattern. For example, note that a recipe connecting a `:shortcutEncounter` and an `obo:OGMS_0000097` will need to be referenced  as input so that`:expandedMeasurement1` can connect to an expanded Encounter based on its connection to a shortcut encounter. This recipe probably already exists! We will also need to reference a recipe as input connecting a `obo:NCBITaxon_9606 (homo sapiens)` and an `obo:OGMS_0000097` so that `:expandedMeasurement1` can be "about" (`obo:IAO_0000136`) a homo sapiens.

**Step 4: Build new recipes**

Let's assume for this example we are going to create a new Update Specification in a pre-existing Instruction Set. In order to build the recipes required to be input for this Update, we should look at the shortcut triples. We need to classify each subject and object as an Instance, Term, or Literal. See the [Semantic Engine Language Feature Guide](https://github.com/PennTURBO/semantic-engine/blob/master/docs/Semantic_Engine_Language_Guide.md) for some reminders on how these are defined. Remember that types of Instances are assigned automatically, so we don't need to create recipes for those. 

We also should consider the cardinality relationships between elements in the pattern and encode that in the recipes with the `:cardinality` predicate. Can an encounter have multiple measurements, or should we restrict that to one measurement per encounter? Another important thing to think about is which connections are required for certain elements. Can an encounter exist without a measurement? Can a measurement exist without an encounter? We also should encode this in the recipes so that incoming data can be properly validated using the `:mustExecuteIf` predicate.

We might build the following recipes based on the above shortcut pattern in the Transformation Instruction Set:

```
:shortcutEncounterHasShortcutMeasurement a :InstanceToInstanceRecipe ;
    :subject :shortcutEncounter ;
    :predicate :scEnc2ScMeas ;
    :object :shortcutMeasurement ;
    :cardinality :1-many ;
    :mustExecuteIf :objectExists ;
.
:shortcutMeasurementHasType a :InstanceToTermRecipe ;
    :subject :shortcutMeasurement ;
    :predicate :scMeasHasType ;
    :object :measurementType ;
    :cardinality :1-1 ;
    :mustExecuteIf :subjectExists ;
.
:measurementType a :ClassResourceList ;
    :range efo:EFO_0004340 ;
    :range obo:IAO_0000414 ;
    :range obo:IAO_0000408 ;
.
:shortcutMeasurementHasUnit a :InstanceToTermRecipe ;
    :subject :shortcutMeasurement ;
    :predicate :scMeasHasUnitLabel ;
    :object :measurementUnitLabel ;
    :cardinality :1-1 ;
    :mustExecuteIf :subjectExists ;
.
:measurementUnitLabel a :ClassResourceList .

:shortcutMeasurementHasValue a :InstanceToLiteralRecipe ;
    :subject :shortcutMeasurement ;
    :predicate :scMeasHasValue ;
    :object :measurementValue ;
    :cardinality :1-1 ;
    :mustExecuteIf :subjectExists ;
.
:measurementValue a :IntegerLiteralResourceList .
```

Some recipes will likely need to be added to the Graph Specification as well. As discussed above, some of the relevant recipes likely already exist. It's important to review what recipes are already there so that recipes can be re-used when possible.

**Step 5: Build new Update Specification**

For the Update Specification, we need to consider which triples may be considered optional, and which will be required, and encode that in the Update (using `:hasRequiredInput` or `:hasOptionalInput`). This is probably dependent on the original data source to some extent. We should think about whether any Optional Groups should be created (groups of multiple recipes that are all within a single optional block).

```
:measurementUpdate a turbo:TURBO_0010354 ;
   :inputNamedGraph pmbb:Shortcuts_ ;
   :outputNamedGraph properties:expandedNamedGraph ; 
   :precedes :someOtherUpdate ;
   # input recipes that we created just now
   :hasRequiredInput :shortcutEncounterHasShortcutMeasurement ;
   :hasRequiredInput :shortcutMeasurementHasType ;
   :hasRequiredInput :shortcutMeasurementHasUnit ;
   :hasRequiredInput :shortcutMeasurementHasValue ;
   # input that was already available and necessary for connecting measurements to pre-existing elements
   :hasRequiredInput :shortcutEncounterToExpandedEncounter ;
   :hasRequiredInput :homoSapiensParticipatesInEncounter ;
   # output recipes that we create in the graph specification
   :hasOutput :MeasTypingRecipe ;
   :hasOutput :MeasAboutPat ;
   :hasOutput :EncHsoMeas ;
   :hasOutput :MeasHasValspec ;
   :hasOutput :ValspecHasSpecVal ;
   :hasOutput :MeasHasMul ;
.
```
Although I didn't show the output recipes in this document, these are all actual recipes that exist in the current graph specification and can be looked up there for reference.

**Step 6: Debug**

`run printQueryForUpdate :measurementUpdate` from the SBT console. Make sure the query looks correct. Check the inputs in the WHERE clause (ensuring that optionals are in the right place, optional groups are in place, and the correct named graphs have been assigned to each triple). Check the outputs in the INSERT clause. Check the automatically generated Bind clause and make sure that an appropriate cardinality enforcer has been assigned for each new Instance.

`run debug :measurementUpdate` from SBT console. Check the graph database for examples of input and output data. Browse through the graph and make sure everything looks correct.

**Step 7: Build Snapshot Tests**

`run buildTest :measurementUpdate` from SBT console. This will put a Snapshot test for your new process in `drivetrain\src\test\scala\edu\upenn\turbo\AutoGenTests`. The test is based on the same synthetic input triples generated by the debug mode. The test class should be uploaded to the Github repository for as long as the relevant Transformation Instruction Set is active.

Click [here](https://github.com/PennTURBO/semantic-engine/blob/master/docs/snapshotTestDocs.md) for more detailed information on snapshot test generation.

**Step 8: Build shortcut model in Carnival**

Make sure vines are available, tested, and ready to pull the new data. The `DrivetrainSower` class can be used to modify the types of data sent to the `DrivetrainVine`. Methods here can be modified or new methods may be created as necessary. Ensure that `DrivetrainSowerSpec` is properly updated and all tests pass. `DrivetrainVineSpec` should also be updated and all tests should be passing before pulling any real data. Methods in `DrivetrainVine` sow data to the RDF repository specified in `application.yml`.
The v2.2 release of Baleen introduced some relationship extraction capabilities. A number of these require training and configuration before use, and this page will take you through doing that. This information will eventually appear as a guide in the Baleen documentation as well, although much of this information is already captured on the Javadoc.

This documentation applies to the following relationship annotators:
* SimpleInteraction
* UbmreConstituent
* UbmreDependency

## Approach

The general approach is as follows:

1. Perform entity extraction on a small subset of your data (i.e. a training set), and then run pattern extraction on that subset, saving the outputs into Mongo.

2. Run the IdentifyInteractions job, which will produce a CSV of interactions between entities. The CSV should be checked after this stage and any unwanted or spurious interactions removed.

3. Run the EnhanceInteractions job, which will take the CSV from the previous stage and enhance it using WordNet to identify synonyms. Again, the CSV should be checked after this stage and any unwanted or spurious enhancements removed.

4. Run the UploadInteractionsToMongo job, which will upload the CSV into Mongo for use by relationship extractors/

5. Run your pipeline with entity extraction over your full dataset. At the end of the pipeline (after cleaning of entities and coreferencing), you should:
  1. Run a MongoGazetteer annotator to identify Interactions
  2. Run the RemoveInteractionInEntities and the AssignTypeToInteraction annotators
  3. Run your relationship annotator

Example configuration files are shown below.

### 1_extract_patterns.yml
    collectionreader:
    # Read in your training data set

    annotators:
      # Entity Extraction Here
      - patterns.PatternExtractor

    consumers:
      - MongoPatternSaver

### 2_identify_interactions.yml
    job:
      tasks:
        - class: interactions.IdentifyInteractions
          filename: output/interactions.csv

    # Check and amend interactions.csv after running this job

### 3_enhance_interactions.yml
    job:
      tasks:
        - class: interactions.EnhanceInteractions
          input: output/interactions.csv
          output: output/interactions-enhanced.csv

    # Check and amend interactions-enhanced.csv after running this job

### 4_upload_interactions.yml
    job:
      tasks:
        - class: interactions.UploadInteractionsToMongo
          input: output/interactions-enhanced.csv

### 5_process_documents.yml
    collectionreader:
    # Read in your data set

    annotators:
      # Entity Extraction Here
      - class: gazetteer.MongoStemming
        collection: interactions
        type: Interaction
      - interactions.RemoveInteractionInEntities
      - interactions.AssignTypeToInteraction
      - relations.UbmreDependency    # You can choose which relationship annotator to use here

    consumers:
      # Save out your data
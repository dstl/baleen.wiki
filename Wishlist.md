This page contains a list of major features and changes that we may want to consider for future versions of Baleen. Please contribute any ideas to this list (inclusion on the list is not a guarantee that it will be included in Baleen).

# Automatic ordering of annotators

The capability for Baleen to automatically reorder pipelines into the optimum order would significantly lower the barrier to creating pipelines. For this to happen, we would need to understand the inputs and outputs of each annotator as a minimum, and possibly also have some understanding of the 'type' of annotator - e.g. is it extracting entities, performing cleaning, doing coreference, extracting relations, etc.

As an extension to this, we might get to the stage where users don't specify the annotators they want to use but the desired outputs (e.g. I want a pipeline that finds People and Organisations within my dataset).

This could also pave the way to being able to run Baleen in a distributed fashion. For example, if we could determine that certain annotators could be run separately to others then they could be run on a separate instance of Baleen and then recombined.

# Branching pipelines

The ability to split pipelines and run different sets of annotators based on previous annotators and the content of the document. For instance, if one annotator determined the document type of each document we might then want to run different sets of annotators based on that type.

# Extensible properties on entity types

If annotators could add their own properties to entity types as required, rather than adhering to the strict type system then this would give us a lot more freedom and allow us to simplify and standardise the entity type system (although possibly make it more difficult to exploit the outputs). This could be achieved with, for example, a properties map on all entity types. However, maps aren't currently supported by UIMA 2.x (though might be in UIMA 3.0+).
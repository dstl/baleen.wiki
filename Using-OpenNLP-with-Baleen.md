Many of Baleen’s statistical annotators are based on the [Apache OpenNLP](http://opennlp.apache.org) library, e.g. `stats.OpenNLP`. When using these annotators, the `language.OpenNLP` annotator must precede them in the pipeline (for example, at the top of the annotators section):

    - language.OpenNLP

There are a number of open source OpenNLP models available, many of which are available at the following link: http://opennlp.sourceforge.net/models-1.5/

Download the required models and copy them in to a "models" directory in the same location as the YAML pipeline. This then allows something like the following to be added to the YAML pipeline under the annotators section:

    annotators:
      - language.OpenNLP
      - class: stats.OpenNLP
        model: models/en-ner-person.bin
        type: Person

To run baleen using OpenNLP the allocated heap for the JVM may need to be increased. For example:

    java -jar -Xms512m -Xmx1g baleen-2.1.0.jar config.yaml
 
This increases the heap to start at 512M with a maximum allocation of 1G. Watch out for Virtual Machine exceptions and adjust the maximum size if necessary.
 
_This section assumes that [MongoDB](http://www.mongodb.org) is up and running on the localhost. There is plenty of information available online for how to get MongoDB installed and running._

Baleen is configured via a YAML file (e.g. config.yaml) that is passed on start up, for example:

    java -jar baleen-2.1.0.jar config.yaml

The following is an example configuration file, `config.yaml`. Be aware that YAML files are sensitive to the correct level of indentation, and that spaces should be used not tabs when indenting lines.

    logging:
      loggers:
        - name: console               # this will show all logged data on the console
          minLevel: INFO              # level of logging required for the console
          excludeLoggers:
          - org.eclipse.jetty
          - org.apache.pdfbox
        - name: errors.log            # log filename to write the log to
          minLevel: WARN              # level of logging required for this file
    
    pipelines:
    - name: Pipeline Example        # name of the pipeline to run when Baleen starts
      file: pipeline_example.yaml   # filename of the YAML pipeline file to run when Baleen starts

Below is a simple example pipeline. To use it with the above `config.yaml`, it should be called `pipeline_example.yaml`.

    mongo:
      host: localhost               # where to connect to MongoDB (optional, as Baleen will assume localhost if no host is provided)
      db: baleen_example            # name of the database within MongoDB
    
    collectionreader:
      class: FolderReader           # folders to read the existing data from. In this case, Baleen will poll the documents and reports directories.
      folders:
      - documents
      - reports
    
    annotators:                     # methods/annotators for extracting the entities. These are described in the Baleen Javadoc descriptions
    - class: regex.Email
    - class: regex.Mgrs
    - class: gazetteer.Mongo
      collection: people
      type: Person
    
    consumers:
    - class: Mongo                # use the Mongo consumer to output results into a MongoDB
      entities: output            # collection name within MongoDB to output entities into

A more complete sample pipeline is available on the following wiki page: [Sample Pipeline](https://github.com/dstl/baleen/wiki/Sample-Pipeline)

##Example

Run Baleen with the configuration files above, using the following command:

    java -jar baleen-2.1.0.jar config.yaml

Now navigate to the REST API interface in your web browser: [http://localhost:6413/swagger/](http://localhost:6413/swagger/)

Click on _Pipelines_ then _Get_ and type the name of the file as it was set in the configuration file into the Parameter name section (in this case `PipelineExample`).

Check that the response body shows the name and source as expected and running is set to true. It should look similar to the following:

    {
        name:PipelineExample,
        running:true
    }

To check these example configurations, create an example test file containing e-mail addresses and put it in the documents or reports folder (as specified in the pipeline YAML file). For example:

    Mr Foo foo@example.com
    Mrs Bar bar@example.com

Using the mongo.exe shell, [RoboMongo](http://www.robomongo.org) or similar to check that the data has gone into
the database _baleen_example_.

    use baleen_example
    db.output.find()         # this will show all of the data in the output collection in the baleen_example database

For more information on configuring Baleen, please see the documentation that is in-built into Baleen.
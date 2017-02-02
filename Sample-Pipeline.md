Below is a sample pipeline configuration including some of the most common annotators. This pipeline will read from a folder called _C:\baleen\data_, and output into a Mongo database and an Elasticsearch index. The configuration for these two persistance stores is included below, although the default parameters are used so this information is optional. It is assumed that the relevant OpenNLP models have been downloaded and placed in the _models_ directory.

This pipeline should be considered a sample only, and it is strongly advised that pipelines are tailored to individual corpora to achieve the best results. This can be done either by manually creating a pipeline configuration, or using the Plankton tool that is built into Baleen.

This pipeline is written for Baleen 2.3.

    mongo:
      db: baleen
      host: localhost
    
    elasticsearch:
      cluster: elasticsearch
      host: localhost
    
    collectionreader:
      class: FolderReader
      folders:
      - C:\baleen\data
    
    annotators:
    - language.OpenNLP
    - class: misc.DocumentTypeByLocation
      baseDirectory: C:\baleen\data
    - gazetteer.Country
    - class: gazetteer.Mongo
      type: Buzzword
      collection: buzzwords
    - class: gazetteer.Mongo
      type: Location
      collection: location
    - class: gazetteer.Mongo
      type: Organisation
      collection: organisations
    - class: gazetteer.Mongo
      type: Person
      collection: people
    - regex.Area
    - regex.BritishArmyUnits
    - regex.Callsign
    - regex.Date
    - regex.DateTime
    - regex.Distance
    - regex.Dtg
    - regex.Email
    - regex.FlightNumber
    - regex.Frequency
    - regex.IpV4
    - regex.LatLon
    - regex.Mgrs
    - regex.Money
    - regex.Nationality
    - regex.Osgb
    - regex.Postcode
    - regex.RelativeDate
    - regex.TaskForce
    - regex.Telephone
    - regex.Time
    - regex.TimeQuantity
    - regex.UnqualifiedDate
    - regex.Url
    - regex.Volume
    - regex.Weight
    - class: stats.OpenNLP
      model: models/en-ner-location.bin
      type: Location
    - class: stats.OpenNLP
      model: models/en-ner-organization.bin
      type: Organisation
    - class: stats.OpenNLP
      model: models/en-ner-person.bin
      type: Person
    - cleaners.MergeAdjacentQuantities
    - grammatical.NPTitleEntity
    - grammatical.QuantityNPEntity
    - grammatical.TOLocationEntity
    - cleaners.EntityInitials
    - cleaners.SplitBrackets
    - cleaners.RemoveLowConfidenceEntities
    - cleaners.RemoveNestedEntities
    - cleaners.RemoveNestedLocations
    - cleaners.NormalizeWhitespace
    - cleaners.CleanPunctuation
    - cleaners.CleanTemporal
    - cleaners.AddGenderToPerson
    - cleaners.AddTitleToPerson
    - cleaners.CorefCapitalisationAndApostrophe
    - cleaners.CorefLocationCoordinate
    
    consumers:
    - Mongo
    - Elasticsearch

For a full list of all the annotators, collection readers and consumers available, see the Wiki documentation, the included Javadoc, or the REST API.
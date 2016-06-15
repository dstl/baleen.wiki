The following annotators are included in the Baleen 2.2 release, categorised below by the technique they use to do entity extraction.

Full documentation of all Baleen components is available in the Baleen Javadoc.

# Cleaners

* AddTimeSpans
* AddTitleToPerson
* Blacklist
* CleanDates
* CleanPunctuation
* CurrencyDetection
* MergeAdjacent
* MergeAdjacentQuantities
* NaiveMergeRelations
* NormalizeDates
* NormalizeOSGB
* NormalizeTimes
* NormalizeWhitespace
* ReferentToEntity
* RelationTypeFilter
* RemoveLowConfidenceEntities
* RemoveNestedDateTimes
* RemoveNestedEntities
* RemoveNestedLocations
* RemoveOverlappingEntities

# Coreference

Some of these are currently appear as cleaners in the code.

* CorefBrackets
* CorefCapitalisationAndApostrophe
* SieveCoreference

# Gazetteer

* Country
* File
* Mongo
* MongoRegex
* MongoStemming

# Grammatical

* NPTitleEntity
* QuantityNPEntity
* TOLocationEntity

# Language

* MaltParser
* OpenNLP
* OpenNLPParser
* WordNetLemmatizer

# Miscellaneous

* CommonKeywords
* DocumentTypeByLocation
* DocumentTypeByParameter
* FullDocument
* MentionedAgain
* NationalityToLocation
* RakeKeywords

# Regular Expressions

* Area
* BritishArmyUnits
* Callsign
* Custom
* Date
* DateTime
* Distance
* Dtg
* Email
* FlightNumber
* Frequency
* IpV4
* LatLon
* Mgrs
* Money
* Nationality
* Osgb
* Postcode
* SocialMediaUsername
* TaskForce
* Telephone
* Time
* TimeQuantity
* USTelephone
* Url
* Volume
* Weight

# Relationships

* AssignTypeToInteraction
* NPVNP
* PatternExtractor
* RemoveInteractionInEntities
* SimpleInteraction
* UbmreConstituent
* UbmreDependency

# Statistical

* DocumentLanguage
* DocumentType
* OpenNLP
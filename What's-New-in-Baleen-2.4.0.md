The Baleen 2.4.0 release contains a large number of improvements, new features and changes, including some which will break backwards compatibility.
This document provides details of the release, including any actions required to make existing pipelines work with Baleen 2.4.0.

## Annotators

The majority of annotators have been modified to be aware of text blocks. Where text blocks (e.g. a paragraph, a table cell, a heading) are now extracted by collection readers, text block aware annotators will act on each text block in turn to avoid extracting entities that span across multiple text blocks. Where text blocks aren't extracted by collection readers, these annotators will act on the whole document as before. A new annotator to convert structural elements (such as paragraphs) into text blocks was added, but is included in the StructureContentExtractor by default and so not listed below. Template annotators are also omitted as they are covered separately below.

### New Annotators

* **cleaners.CollapseLocations** - Collapses two adjacent locations into a single entity if certain conditions are met
* **cleaners.ExpandLocationToDescription** - Attempts to expand locations to cover any preceding description (e.g. expand from *London* to *20km east of London*)
* **cleaners.MergeNationalityIntoEntity** - Merges nationality into an adjacent entity, regardless of type
* **cleaners.Surname** - Identify surnames in existing Person entities and find other instances of that Surname within the document (coreferencing where the surname is unique)
* **grammatical.NPAtCoordinate** - Finds coreferenced locations from coordinates by finding the pattern *NP*/*Location* at *Coordinate*
* **grammatical.NPElement** - Identify chemicals by searching for noun phrases containing a chemical element
* **grammatical.NPLocation** - Identify locations by searching for noun phrases containing keywords
* **grammatical.NPOrganisation** - Identify organisations by searching for noun phrases containing keywords
* **misc.DocumentTypeByFilename** - Sets the document type based on part of the filename, selected using a regular expression
* **misc.GenericMilitaryPlatform** - Extracts generically described military platforms by looking for combinations of key words
* **misc.GenericVehicle** - Extracts generically described vehicles by looking for a vehicle type (e.g. car) and then expanding the entity to include descriptive words (e.g. red car)
* **misc.GenericWeapon** - Extracts generically described weapons by looking for a weapon type (e.g. rifle) and then expanding the entity to include descriptive words (e.g. assault rifle)
* **misc.OrganisationPersonRole** - Finds relations between organisations and people/roles, including the extraction of missing roles/people
* **misc.People** - Extracts groups of people and annotates them as an organisation
* **misc.Pronouns** - Extract pronouns and annotate them as either Person entities (for singular pronouns) or Organisation entities (for plural pronouns)
* **regex.CasRegistryNumber** - Extracts CAS Registry Numbers as Chemical entities
* **regex.DocumentNumber** - Finds numeric document (and letters, resolutions) numbers and annotates them as a DocumentReference
* **regex.Hms** - Extracts ships with the prefix HMS (or international variants, e.g. HMCS) from text as a MilitaryPlatform
* **structural.StructuralEntity** - Extract an entity using a structural query
* **structural.StructuralRelation** - Extract a relationship using a set of structural queries
* **structural.TableEntity** - Extract entities from a table using a regular expression to find a the correct column
* **structural.TableRelation** - Extract relations from a table using regular expressions to find the correct columns

### Modified Annotators

* Additional configuration options for **relations.NPVNP** to only use existing entities
* **cleaners.AddTitleToPerson** now picks up previously extracted titles that haven't been assigned to the title field, and accepts periods after the title (e.g. Dr. Jones)
* Common functionality from Keyword annotators moved into StopwordUtils class
* Gazetteer annotators now have the option to disable the use of additional information (e.g. GeoJSON)
* Gazetteer annotators can now pluralise terms and find them in documents
* Improvements to ProperHeadMatchSieve (part of **coreference.SieveCoreference**) to distinguish before more spatial qualifiers and allow number suffixes (e.g. 7k)
* **regex.Mgrs** will now include any GR prefix for MGRS coordinates in the span, but not in the value

### Tests

* Annotator tests were sorted into the correct packages

## Collection Readers

The **StructureContentExtractor** introduces two new component types, the `ContentManipulator` and the `ContentMapper`. The `ContentManipulator` allows a HTML version of the document to be manipulated immediately after extraction before it is converted to a JCas object. The `ContentMapper` maps elements in the HTML version of the document to JCas annotations.

### New Content Extractors

* **StructureContentExtractor** - extracts content structural information from documents (currently supports CSV, HTML, PDF and Microsoft Office), reverting to Apache Tika if it can't handle the document type. Uses the [Krill](https://www.github.com/comitd/krill) library to convert documents into a HTML representation.

### New Content Manipulators

* **CommentArea** - Converts areas marked as a comment (e.g. COMMENT ... COMMENT ENDS) as asides
* **HeaderAndFooterRemover** - Removes headers and footers
* **Jsp101Headings** - Converts JSP 101 style paragraph text into headings
* **NewLineToNewParagraph** - Converts line breaks to new paragraphs
* **ParagraphMarkedClassification** - Creates HTML nodes which captures paragraph marked classifications
* **RemoveEmptyText** - Removes empty HTML elements from the document

### New Content Mappers

* **DataAttributeMapper** - Create Baleen annotations based on the data attributes of HTML tags
* **MetaTags** - Create Metadata annotations based on the meta tags in the HTML document
* **SemanticHtml** - Convert HTML5 tags that have semantic meaning (e.g. time) to Baleen annotations
* **StructuralAnnotations** - Converts HTML elements into structural annotations (e.g. Paragraph); this is the default content mapper

## Modified Collection Readers

* Default Content Extractor now set to StructureContentExtractor (value of BaleenDefaults.DEFAULT_CONTENT_EXTRACTOR)
* **FolderReader** will now log the file name it is currently processing to better allow for identifying problematic documents

## Modified Content Extractors

* ContentExtractors now output information about which content extractor was used to the document metadata

## Consumers

### New Consumers

* **print.Structures** - prints structural information to the log
* **StructuralHtml** - outputs a HTML version of the document containing structural information but no entities

### Modified Consumers

* **Html5** consumer now supports multi-line entities, although the output has changed as a result (see GitHub Issue #41)
* **Mongo** now catches persistence errors and logs them properly
* New **AbstractHtml** consumer introduced to support any consumers producing HTML output
* Support for nested entities and metadata into Elasticsearch mappings, affecting **consumers.Elasticsearch** and **consumers.ElasticsearchRest**

## Jobs

Configuration files no longer require a `job` top level block, and should instead directly list the schedule and tasks.

## Resources

### Modified resources

* Updated geo resources to use a more recent GeoJSON with a more realistic level of accuracy, and to add in missing country codes

## Types

### New Types

* A number of new structural types have been added to the type system to campture information about the structure of the document.
* **Chemical** - for extraction of chemicals and elements from documents

### Modified Types

* **Section** now part of the structure package rather than the language package

## Pipeline Ordering

A major change in Baleen 2.4.0 is that pipelines can now automatically self-order, removing the need for users to have an understanding of how the various annotators interact. This is done through a new `PipelineOrderer` component, which will take the list of annotators or consumers (the two are treated separately) and decide on the best order.

To enable this, all annotators and consumers must now override the getAction() method which tells the pipeline orderer the inputs expected by the component and the outputs produced. This method is called after initialisation, so that the method can take into account any configuration. As a result of this new method though, any components developed prior to 2.4.0 which have not been updated will not be compatible with Baleen 2.4.0 or later. All included components in Baleen have been updated.

A new REST API is provided to list the available pipeline orderers, and two orderers are included with Baleen 2.4.0:

* **DependencyGraph** - Will construct a dependency graph of the annotators and use that to attempt an optimum order. If the graph can't be solved, then this will revert to running the annotators in the order specified. This is the default pipeline orderer.
* **uk.gov.dstl.baleen.core.pipelines.orderers.NoOpOrderer** - Will run the pipeline in the order specified in the configuration

As part of the changes made to Baleen to support pipeline ordering, the framework has moved away from a `CollectionProcessingEngine` implementation of pipelines to a custom implementation. This shouldn't affect the majority of users or developers, but will allow for a lot more freedom in future releases. Once change that may affect users is that pipelines are now started as soon as they are created and cannot be stopped (except by deleting the pipeline). They can however be paused and unpaused whilst running, and the REST API has been updated to reflect these changes.

These changes have affected jobs as well, although at present the runtime order of tasks within a job is always as specified in the configuration.

## Templating

The ability to process documents using a template has been added, building on top of the new structural capabilities. Annotators and Consumers have been added to assist with both the generation of templates and the processing of them. These are all held in the respective `templates` packages, and have not been included in the lists above. For more information on how to use these, please refer to the Baleen Wiki.

## General Changes

* All dependency versions now stored in baleen/pom.xml as properties
* Dependency updates
* Improvements to Javadoc
* Minor bug fixes - too many to list, but in general components should be slightly more reliable and return better quality entities now
* Moved to a single CSV libraru (com.opencsv:opencsv) rather than having a number of different libraries
* Reduction of technical debt
* Removed guides from within Baleen; they will be made available via the GitHub wiki instead
* Upgraded to Swagger UI 3.0.7, and moved to the Swagger 2 specification format
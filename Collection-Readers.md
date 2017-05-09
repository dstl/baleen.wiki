The following collection readers and content extractors are included in the Baleen 2.4 release (and later). In Baleen, a collection reader is responsible for finding data, and a content extractor is responsible for extracting content from the data (e.g. text from a PDF file). Collection readers in Baleen are persistent, and will remain active looking for new data until the pipeline is explicitly destroyed.

Content manipulators and content mappers were added in Baleen 2.4 and work with the StructureContentExtractor to allow the extracted content to be modified prior to processing.

Full documentation of all Baleen components is available in the Baleen Javadoc.

# Collection Readers

* ActiveMQReader
* EmailReader
* FolderReader
* LineReader
* MongoReader
* MucReader
* ReutersReader

# Content Extractors

* CsvContentExtractor
* StructureContentExtractor
* TearlineContentExtractor
* TikaContentExtractor
* UimaContentExtractor

# Content Manipulators

* CommentArea
* HeaderAndFooterRemover
* Jsp101Headings
* NewLineToNewParagraph
* ParagraphMarkedClassification
* RemoveEmptyText

# Content Mappers

* DataAttributeMapper
* MetaTags
* SemanticHtml
* StructuralAnnotations
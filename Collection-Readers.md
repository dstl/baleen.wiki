The following collection readers and content extractors are included in the Baleen 2.2 release. In Baleen, a collection reader is responsible for finding data, and a content extractor is responsible for extracting content from the data (e.g. text from a PDF file). Collection readers in Baleen are generally persistent, and will remain active looking for new data until the pipeline is explicitly destroyed.

Full documentation of all Baleen components is available in the Baleen Javadoc.

# Collection Readers

* EmailReader
* FolderReader
* LineReader
* MongoReader
* MucReader
* ReutersReader

# Content Extractors

* CsvContentExtractor
* TearlineContentExtractor
* TikaContentExtractor
* UimaContentExtractor
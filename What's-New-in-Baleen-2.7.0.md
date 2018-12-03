Baleen 2.7.0 is currently under development. It has not been released but the SNAPSHOT version may be built from the latest committed source code.

## Summary of new functionality
In addition to bug fixes and general improvements the following major functionality changes have been implemented.

### Content Extractors are now first class Baleen objects
This enables content extractors to use Baleen Resources, which was not previously possible. 

**This is a potentially breaking change for third party collection readers which specifically depend of a content extractor**

The yaml pipeline syntax has also changed but in this case backwards compatibility has been maintained, so existing pipeline yaml files should still be valid. For example the following two yaml files are equivalent and valid 

#### New syntax 
```
collectionreader:
  class: FolderReader
  folders: input
  
contentextractor: TikaContentExtractor
```
#### Old syntax
```
collectionreader:
  class: FolderReader
  folders: input
  contentExtractor: TikaContentExtractor
```
Using the new syntax content extractor parameters may be specified as
```
contentextractor:
  class: CsvContentExtractor
  contentColumn: 2
```
### Extension of yaml "include" functionality
Baleen 2.6.0 introduced the ability to include common sets of pipeline entities within a nested yaml file, for example the following yaml file would include a list of annotators
```
annotators:
-include: path/to/my/annotators.yml
```
It is now also possible to include an entire map section, for example
```
include: collectionreader.yml

annotators:
- insert (or include) annotators here

consumers:
- insert (or include) consumers here
```
where collectionreader.yml contains
```
collectionreader:
  class: FolderReader
  folders: input
```

#What is Baleen?

Baleen is a text processing engine for extracting metadata, entities, relationships and other information from unstructured and semi-structured text. It is also a framework for the development of new text analytics techniques and algorithms, allowing users to leverage off existing algorithms and thereby focus on the cutting edge.

#How do I get it?

Baleen is available through a dedicated GitHub repository: https://github.com/dstl/baleen

A pre-built version of Baleen is available on the [Releases Tab](https://github.com/dstl/baleen/releases) of the repository, and instructions are also provided on how to build your own version from the source. There is a
[README.md](https://github.com/dstl/baleen/blob/master/README.md) file describing how to get the pre-built version up and running.

#How do I use it?

Once the code has been retrieved from GitHub, read the [README.md](https://github.com/dstl/baleen/blob/master/README.md) file. This explains how to run Baleen. The Baleen JAR, either the pre-built version or one built by the user can be run as follows. Ensure that the baleen-2.2.0-javadoc.jar is in the same location if you want Javadoc to be available.</p>

    java -jar baleen-2.2.0.jar

Then navigate to [http://localhost:6413/](http://localhost:6413/) in your browser. This provides the Javadoc, a REST API interface, the Plankton configuration tool, and some documentation. The About page, which is the first page that will load, provides an example of a configuration file and a pipeline file, along with some instructions on how to get going.
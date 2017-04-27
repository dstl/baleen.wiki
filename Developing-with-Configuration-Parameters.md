Configuration allows users to tailor components of Baleen to suit specific data and deployments. Developers should make use of configuration parameters wherever possible to ensure their annotators are as broadly applicable as possible.

Baleen components can access configuration information using the parameter injection provided by UimaFIT. For example:

<pre>
/**
 * The Mongo host to connect to
 * 
 * @baleen.config localhost
 */
public static final String PARAM_HOST = "mongo.host";
@ConfigurationParameter(name = PARAM_HOST, defaultValue="localhost")
private String mongoHost;

/**
 * The port to connect to Mongo on
 * 
 * @baleen.config 27017
 */
public static final String PARAM_PORT = "mongo.port";
@ConfigurationParameter(name = PARAM_PORT, defaultValue="27017")
private int mongoPort;
</pre>

This would populate parameters from the following configuration:

<pre>
mongo:
	host: another.mongoserver.com
	port: 27016		
</pre>

There are couple of points to note from the above:

* This is the standard UimaFIT mechanism and users should refer to that documentation for help.
* The YAML hierarchical object system is flattened into a path structure for configuration.
* A `defaultValue` should be given in the `ConfigurationParameter`. A principle of Baleen development is that
 without configuration Baleen (and its elements) should run in a sensible fashion (i.e. with sensible defaults). This is either a String or String[] (array) depending on the type of the data.
* This approach provides 'type safe' (from the element's perspective) configuration parameter. Most standard Java types are supported (including non-primitives like lists and arrays).
* Often though configuration are supplied and initialisation will be required to in order to use them. For example server will be supplied as an IP to the database server, but initialisation will be required to connect to that and produce a DB connection object. In some cases data will need to be transformed from one type to another (e.g. string to dateformat) due to deserialisation limitations.
* Baleen has specific processing for JavaDocs in order to automatically create a table for configuration parameters in the output documentation. Configuration must follow a specific structure (which aligns to the structure required for UimaFIT) for this to work. Note that this necessitates the creation of the constant PARAM_ string and the replication of the default value. The line `@baleen.javadoc` should also be added to the **class's** JavaDoc.

        /**
         * [description here]
         * 
         * @baleen.config [default value here]
         */
        public static final String PARAM_NAME = "[path of the configuration]";
        @ConfigurationParameter(name = PARAM_NAME, defaultValue="[default value again]")
        private int mongoPort;	

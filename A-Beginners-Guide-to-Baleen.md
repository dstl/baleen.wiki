<h1>A Beginners Guide to Baleen</h1>


<h2>What is Baleen?</h2>

<p>Baleen is a text processing engine for extracting metadata, entities and other information from
unstructured and semi-structured text. It is also a framework for the
development of new text analytics techniques and algorithms, allowing users to
leverage off existing algorithms and thereby focus on the cutting edge.</p>

<h2>How do I get it?</h2>

<p >Baleen is available
through a dedicated GitHub repo:&nbsp;<a
href="https://github.com/dstl/baleen"><span >https://github.com/dstl/baleen</span></a></p>

<p >A pre-built version
of Baleen is available on the Releases tab of the repository, and instructions
are also provided on how to build your own version from the source. There is a
README file describing how to get the pre-built version up and running.<o:p></o:p></span></p>

<h2>How do I use it?</h2>

<p>Once the code has been retrieved from GitHub, read the README.md file. This explains how to run
Baleen. The Baleen JAR, either the pre-built version or one built by the user
can be run as follows. Ensure that the baleen-2.1.0-javadoc.jar is in the same
location.</p>

<p class=MsoNormal><span style='font-family:Consolas;mso-bidi-font-family:"Times New Roman";
mso-bidi-theme-font:minor-bidi;mso-fareast-language:EN-GB'>&gt; <span
class=GramE>java</span> -jar baleen-2.1.0.jar<o:p></o:p></span></p>

<p >Then navigate to
<a
href="http://localhost:6413/"><span >http://localhost:6413</span></a><span
> 
in your browser. This provides the Javadoc,
a REST API interface and some documentation. The About page, which is the first
page that will load, provides an example of a configuration file and a pipeline
file, along with some instructions on how to get going.
</p>

<h2>Configuring Baleen</h2>

<p>This section assumes that MongoDB is up and running on the localhost. Refer to&nbsp;</span><a
href="../../../../wiki/index.php/Getting_Started_With_MongoDB"
title="Getting Started With MongoDB"><span >Getting
Started <span class=GramE>With</span> MongoDB</span></a><span style='mso-fareast-language:
EN-GB'>&nbsp;for setting up MongoDB.</p>

<p >Baleen is configured via a YAML file (e.g. config.yaml) that is passed on start up, for example:
</p>

<pre>
> java -jar baleen-2.1.0.jar config.yaml
</pre>

<p >The following is an
example configuration file. Be aware that YAML files are sensitive to the
correct level of indentation, and that spaces should be used not tabs when
indenting lines.
</p>

<pre>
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
</pre>
<p>
Below is an example pipeline. To use it with the above config.yaml, it should be called pipeline_example.yaml.
</p>
<pre>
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
</pre>
<h2>Example</h2>

<p >Run Baleen with the configuration files above, using the following command:
</p>

<pre>
> java -jar baleen-2.1.0.jar config.yaml
</pre>
<p >Now navigate to the REST API interface in your web browser:&nbsp;</span><a
href="http://localhost:6413/swagger/"><span >http://localhost:6413/swagger/</span></a><span
>
</p>

<p>Click on &quot;Pipelines&quot; then &quot;Get&quot; and type the name of the file as it was set in the configuration file into the Parameter name section (in this case PipelineExample).
</p>

<p >Check that the response body shows the name and source as expected and running is set to true. It should look similar to the following:
</p>

<pre>
{
	name:PipelineExample,
	running:true
}
</pre>
<p >To check these example configurations, create an example test file containing e-mail addresses and put it in the documents or reports folder (as specified in the pipeline YAML file). For example:
</p>

<pre>
Mr Foo foo@example.com
Mrs Bar bar@example.com
</pre>

<p >Using the mongo.exe shell, RoboMongo or similar to check that the data has gone into
the database "baleen_example"
</p>

<pre>
> use baleen_example
> db.output.find() # this will show all of the data in the output collection in the baleen_example database
</pre>
<p >Refer to Getting
Started with MongoDB for information on the data stored in the database.</p>
<h2>Using OpenNLP with Baleen</h2>
<p >Many of Baleen&#8217;s statistical annotators are based on Apache&#8217;s <span
class=SpellE>OpenNLP</span> library, e.g. <span class=SpellE>stats.OpenNLP</span>.
When using these annotators, the <span class=SpellE>language.OpenNLP</span>
annotator must precede them in the pipeline (for example, at the top of the
annotators section):
</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;tab-stops:45.8pt 91.6pt 137.4pt 183.2pt 229.0pt 274.8pt 320.6pt 366.4pt 412.2pt 458.0pt 503.8pt 549.6pt ><span
style='font-size:10.0pt;font-family:"Courier New";mso-fareast-font-family:"Times New Roman";
color:black;mso-fareast-language:EN-GB'>- <span class=SpellE>language.OpenNLP</span><o:p></o:p></span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;tab-stops:45.8pt 91.6pt 137.4pt 183.2pt 229.0pt 274.8pt 320.6pt 366.4pt 412.2pt 458.0pt 503.8pt 549.6pt ><span
style='font-size:10.0pt;font-family:"Courier New";mso-fareast-font-family:"Times New Roman";
color:black;mso-fareast-language:EN-GB'><o:p>&nbsp;</o:p></span></p>

<p >There are a number
of open source <span class=SpellE>OpenNLP</span> models available, many of
which are available at the following link:<o:p></o:p></span></p>

<pre><span>&nbsp;</span></span><a
href="http://opennlp.sourceforge.net/models-1.5/">http://opennlp.sourceforge.net/models-1.5/</a><span
style='color:black'><o:p></o:p></span></pre>

<p >Download
the required models and copy them in to a &quot;models&quot; directory in the
same location as the YAML pipeline. This then allows something like the
following to be added to the YAML pipeline under &quot;annotators:<span
class=GramE>&quot;:</span></p>

<pre>
- class: stats.OpenNLP
	models/en-ner-person.bin
	type: Person
</pre>
<p>To run baleen using OpenNLP the allocated heap for the JVM may need to be increased. For example:</p>
<p6pt ><o:p>&nbsp;</o:p></p>

<pre><span>&nbsp;</span><span
class=GramE>java</span> -jar -Xms512m -Xmx1g baleen-2.1.0.jar <span
class=SpellE>config.yaml</span><o:p></o:p></span></pre><pre><span
style='color:black'><o:p>&nbsp;</o:p></span></pre>

<p6pt >This
increases the heap to start at 512M with a maximum allocation of 1G. Watch out
for Virtual Machine exceptions and adjust the maximum size if necessary.</p>
<p ><o:p>&nbsp;</o:p></p>

<div style='mso-element:para-border-div;border:none;border-bottom:solid #4F81BD 1.0pt;
mso-border-bottom-themecolor:accent1;padding:0cm 0cm 4.0pt 0cm'>
<p>Configuring Baleen Annotators</p>
<p >The following provides some examples of how to configure some of the common annotators within Baleen, and what results to expect. The outputs are demonstrated using the Mongo output format, but are of course applicable to other consumers too.
</p>
<h2>Regex Annotators</h2>
<h3>Email</h3>

<p >Adding
</p>
<p ><span
style='font-family:Consolas'>- <span class=SpellE>regex.Email</span><o:p></o:p></span></p>

<p >Under annotators in the YAML pipeline file will result in email addresses found in the text being added to the Mongo database with the following format:<o:p></o:p></span></p>

<pre>
   "_id" : ObjectId("56b0a399c1a9065cb6d3a172"),
   "docId" : "05ebf2889a74fd9b0f4e154ef7d00c2da93d40b87d94c8a8eb93911edf23728b",
   "entities" : [ 
       {
           "confidence" : 1,
           "externalId" : "fc21ae7c37159344b0a73a1f2f47615f69474cb40adc83f25c1980c356eacbb0",
           "end" : 550,
           "identifierType" : "email",
           "type" : "CommsIdentifier",
           "begin" : 531,
           "value" : "s.jones@example.com"
       }
    ]
</pre>

<h3>Postcode</h3>
<p >Adding
</p>

<p ><span
style='font-family:Consolas'>- <span class=SpellE>regex.Postcode</span><o:p></o:p></span></p>

<p >Under annotators in
the YAML pipeline file will result in UK post codes found in the text being
added to the Mongo database with the following format:<o:p></o:p></span></p>

<pre>
   "_id" : ObjectId("56b0a399c1a9065cb6d3a17f"),
   "docId" : "05ebf2889a74fd9b0f4e154ef7d00c2da93d40b87d94c8a8eb93911edf23728b",
   "entities" : [ 
       {
           "geoJson" : {
               "type" : "Point",
               "coordinates" : [ 
                   -1.6355, 
                   53.8408
               ]
           },
           "confidence" : 1,
           "coordinateType" : "postcode",
           "externalId" : "de71a072d13743fdd08d9597903363a95f34fedb8abca4d73a76f55a425ee604",
           "end" : 510,
           "type" : "Coordinate",
           "begin" : 502,
           "value" : "LS18 4AA",
           "coordinateValue" : "-1.6355,53.8408"
       }
   ]
</pre>
<h3>Telephone</h3>
<p >Adding regex.Telephone</p>
<p >Under annotators in the YAML pipeline file will result in telephone numbers found in the text being added to the Mongo database with the following format:
</p>

<pre>
   "_id" : ObjectId("56b0a399c1a9065cb6d3a16f"),
   "docId" : "05ebf2889a74fd9b0f4e154ef7d00c2da93d40b87d94c8a8eb93911edf23728b",
   "entities" : [ 
       {
           "confidence" : 1,
           "externalId" : "d8b23da532b6af2b025d11fe3e2723588cdd1280b2aa3c5c209984e35e94239b",
           "end" : 529,
           "identifierType" : "telephone",
           "type" : "CommsIdentifier",
           "begin" : 517,
           "value" : "01234 987654"
       }
   ]
</pre>

<p >Note that the text containing the phone numbers seems to needs a prefix such as Phone: or Tel: before the number; the number on its own is not recognised as a string of numbers is not necessarily a phone number.</p>

<h3>Nationality</h3>
<p >Adding regex.Nationality</p>

<p >Under annotators in
the YAML pipeline file will result in nationalities (e.g. British) found in the
text being added to the Mongo database with the following format:<o:p></o:p></span></p>

<pre>
   "_id" : ObjectId("56b0a399c1a9065cb6d3a175"),
   "docId" : "05ebf2889a74fd9b0f4e154ef7d00c2da93d40b87d94c8a8eb93911edf23728b",
   "entities" : [ 
       {
           "countryCode" : "USA",
           "confidence" : 1,
           "externalId" : "aa3cc6d4fc32915e76092538e82ed8948ad4950d8039ad57f4814e404b70ef96",
           "end" : 171,
           "type" : "Nationality",
           "begin" : 163,
           "value" : "American"
       }
   ] 
</pre>

<h3>Other Regex Annotators</h3>
<p >The above list is not exhaustive and is meant to illustrate some of the annotators available and how to configure them. The other Regex annotators work in a similar manner. A full list of all annotators is available on the wiki.
</p>

<h2>Gazetteers</h2>

<h3>Country</h3>

<p >Adding
</p>

<p ><span
style='font-family:Consolas'>- <span class=SpellE>gazetteer.Country</span><o:p></o:p></span></p>

<p >Under annotators in
the YAML pipeline file will result in countries found in the text being added to
the Mongo database with the following format:<o:p></o:p></span></p>

<pre>
   "_id" : ObjectId("56b0a399c1a9065cb6d3a16e"),
   "docId" : "05ebf2889a74fd9b0f4e154ef7d00c2da93d40b87d94c8a8eb93911edf23728b",
   "entities" : [ 
       {
           "geoJson" : {
               "type" : "Polygon",
               "coordinates" : [ 
                   [ 
                     ...
                   ]
               ]
           },
           "confidence" : 1,
           "externalId" : "fafcb28bc7db44a5bb8d55dc0557a60cccd537ee636623a6692b5d9c135cb2c9",
           "end" : 324,
           "type" : "Location",
           "begin" : 319,
           "value" : "Spain"
       }
   ]
</pre>

<p >The list of countries is embedded within Mongo.
</p>

<h3>Other Gazetteers Annotators</h3>

<p >There are a number of other gazetteer annotators available that will allow you to provide your own list of terms to find, either as a file or more commonly as a Mongo database.</p>

<h2>OpenNLP</h2>
<p >Refer to 
<a href="../../../../wiki/index.php/Using_OpenNLP_with_Baleen"
title="Using OpenNLP with Baleen"> Using OpenNLP with Baleen
</a> for more information. All of these require 'language.OpenNLP' to be added to the pipeline.
</p>

<h3>NPTitleEntity</h3>
<p>This annotator looks for noun phrases (NP) that start with a known title, e.g. Mr, and annotates these as people.
</p>
<p >Adding grammatical.NPTitleEntity</p>
<p>Under annotators in the YAML pipeline file will result in people with titles (e.g. Mr) found in the text being added to the Mongo database with the following format:
</p>

<pre>
   "_id" : ObjectId("56b088e1c1a988b6759a0b83"),
   "docId" : "7414b31e98a4321f16eb896041f73f1211a5a18f42911de93ebcead3d1837e2c",
   "entities" : [ 
       {
           "confidence" : 0,
           "externalId" : "37668d694bfbf7824f5927d263e652eb1f206ff4545bcbafd5d6c78069417501",
           "end" : 23,
           "title" : "Mr",
           "type" : "Person",
           "begin" : 9,
           "value" : "Mr. Joe Bloggs"
       }
   ]
</pre>

<h3>OpenNLP Models</h3>
<p>Refer to <a
href="../../../../wiki/index.php/Using_OpenNLP_with_Baleen"
title="Using OpenNLP with Baleen"> with Baleen
</a> 
for information on how to get and use the models.
</p>

<p >To use the Person model add the following to the annotators in the YAML pipeline file:
</p>
<pre>
 - class: stats.OpenNLP
   model: models/en-ner-person.bin
   type: Person
</pre>

<p> This will result in entities being added to the Mongo database with the following format:</p>
<pre> - class: stats.OpenNLP
   model: models/en-ner-person.bin
   type: Person
This will result in entities being added to the Mongo database with the following format:
   "_id" : ObjectId("56b088e1c1a988b6759a0b84"),
   "docId" : "7414b31e98a4321f16eb896041f73f1211a5a18f42911de93ebcead3d1837e2c",
   "entities" : [ 
       {
           "confidence" : 0.99709540605545,
           "externalId" : "095ad1282df223aad77f16c36c93b818a420679ca6407b39cef856d52755e32f",
           "end" : 277,
           "title" : null,
           "type" : "Person",
           "begin" : 265,
           "value" : "Alice Parker"
       }
   ]
</pre>
<h2>Frequently Asked Questions</h2>
<p class=MsoListParagraphCxSpFirst style='text-indent:-18.0pt;mso-list:l0 level1 lfo2;
tab-stops:45.8pt 91.6pt 137.4pt 183.2pt 229.0pt 274.8pt 320.6pt 366.4pt 412.2pt 458.0pt 503.8pt 549.6pt ><![if !supportLists]><span
style='font-family:Symbol;mso-fareast-font-family:Symbol;mso-bidi-font-family:
Symbol;mso-fareast-language:EN-GB'><span style='mso-list:Ignore'>&middot;<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></span><![endif]><b style='mso-bidi-font-weight:normal'><span
>I can&#8217;t submit a YAML pipeline via the
REST API interface (Swagger)?</span></b><span ><br>
Unfortunately, Swagger &#8211; the REST API UI we use &#8211; doesn&#8217;t
support submitting multi line strings and so this is not possible. However, you
are able to submit the YAML pipeline directly to the REST endpoint and bypass
Swagger.<o:p></o:p></span></p>

<p class=MsoListParagraphCxSpLast style='text-indent:-18.0pt;mso-list:l0 level1 lfo2;
tab-stops:45.8pt 91.6pt 137.4pt 183.2pt 229.0pt 274.8pt 320.6pt 366.4pt 412.2pt 458.0pt 503.8pt 549.6pt ><![if !supportLists]><span
style='font-family:Symbol;mso-fareast-font-family:Symbol;mso-bidi-font-family:
Symbol;mso-fareast-language:EN-GB'><span style='mso-list:Ignore'>&middot;<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></span><![endif]><b style='mso-bidi-font-weight:normal'><span
>The <span class=SpellE>OpenNLP</span>
annotators aren&#8217;t extracting anything?</span></b><span style='mso-fareast-language:
EN-GB'><br>
When using the <span class=SpellE>OpenNLP</span> annotators, make sure you are
also including <span class=SpellE>language.OpenNLP</span> in the pipeline
(see&nbsp;<span class=SpellE><a
href="../../../../wiki/index.php/Using_OpenNLP_with_Baleen"
title="Using OpenNLP with Baleen"><span style='color:windowtext'>Using_OpenNLP_with_Baleen</span></a></span>).<o:p></o:p></span>
</p>
</div>
The following is a list of some example outputs from different annotators into MongoDB, to give an idea of the kind of format you can expect the results in. The exact format will vary between entity types, and will be different for different consumers.

##Regex Annotators
###Email

The annotator `regex.Email` will extract email addresses from the text and they will be persisted to the Mongo database with the following format:

    {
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
    }

###Postcode
The annotator `regex.Postcode` will extract UK postcodes from the text and they will be persisted to the Mongo database with the following format:

    {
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
    }

###Telephone</h3>

The annotator `regex.Telephone` will extract telephone numbers from the text and they will be persisted to the Mongo database with the following format:

    {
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
    }

Note that the text containing the phone numbers seems to needs a prefix such as Phone: or Tel: before the number; the number on its own is not recognised as a string of numbers is not necessarily a phone number.

###Nationality
The annotator `regex.Nationality` will extract nationalities (e.g. British) from the text and they will be persisted to the Mongo database with the following format:

    {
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
    }

##Gazetteer Annotators
###Country

The annotator `gazetteer.Country` will extract countries from the text and they will be persisted to the Mongo database with the following format:

    {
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
    }

The list of countries is embedded within Baleen.
</p>

##OpenNLP and Grammatical Annotators

Refer to [Using OpenNLP with Baleen](https://github.com/dstl/baleen/wiki/Using-OpenNLP-with-Baleen) for more information. All of these require `language.OpenNLP` to be added to the pipeline.

###NPTitleEntity
This annotator looks for noun phrases (NP) that start with a known title, e.g. Mr, and annotates these as people. Adding `grammatical.NPTitleEntity` to the pipeline will result in people with titles (e.g. Mr) found in the text being extracted and persisted to the Mongo database with the following format:

    {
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
    }

###OpenNLP
To use the Person model add the following to the annotators in the YAML pipeline file:

    - class: stats.OpenNLP
      model: models/en-ner-person.bin
      type: Person

This will result in entities being added to the Mongo database with the following format:

    {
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
    }
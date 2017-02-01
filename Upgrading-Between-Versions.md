# Upgrading 2.2.0 to 2.3.0

## Changes to Type System

Baleen 2.3.0 introduces some fairly large changes to the TypeSystem, in particular to the Temporal aspects. The following classes have been replaced with a new `Temporal` type:

* `DateTime`
* `DateType`
* `Time`
* `TimeSpan`

This will affect both the outputs of Baleen (and may impact on downstream tools that use Baleen), as well as the required configuration. The following annotators will need removing from existing configurations and replacing with new annotators.

* _TODO_

The `Temporal` type has the following properties:

* `precision` - EXACT, RELATIVE or UNQUALIFIED depending on the known precision of the temporal instance
* `scope` - SINGLE or RANGE depending on the whether the entity represents a single temporal instance (e.g 2nd Feb 2017), or a range of temporal instances (2-12 Feb 2017)
* `temporalType` - DATE, TIME or DATETIME depending on the type of the temporal instance
* `timestampStart` - the Unix timestamp (inclusive) in seconds of the start of the temporal period being represented
* `timestampStop` - the Unix timestamp (exclusive) in seconds of the end of the temporal period being represented

In addition, a new `Weapon` type has been added to the type system.

## Removed components

In addition to the changes detailed above, the following components have been removed:

* `consumers.LegacyMongo`

## New and improved components

The following components have now been added to the standard Baleen build, and you may wish to include these in your configuration. For more information, view the relevant Javadoc.

* `cleaners.AddGenderToPerson` - add gender information to Person entities
* `cleaners.AddSourceToMetadata` - add source information to the document as a Metadata annotation
* `cleaners.EntityInitials` - identify initials following an entity and associate these initials with the entity (including other occurrences)
* `cleaners.SplitBrackets` - identify entities that include brackets and split the brackets into a separate coreferenced entity
* `collectionreaders.ActiveMQReader` - read documents from an [ActiveMQ](http://activemq.apache.org/) topic
* `consumers.ActiveMQ` - publish outputs onto an ActiveMQ topic

The following components have been improved, and may now have additional functionality that you wish to use.
* All gazetteers now support the subtype parameter, allowing you to assign subtype information to any entity from a gazetteer
* `consumers.MoveSource` - source files can now optionally be moved to folders based on the document type

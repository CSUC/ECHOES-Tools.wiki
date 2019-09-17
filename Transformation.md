This module downloads and transforms structured metadata via OAI-PMH to EDM according to the schemes defined and implemented in the [Metadata Schema Definitions](../wiki/Metadata-Schema-Definitions) and [EDM-Transformations](../wiki/EDM-Transformations) modules respectively.


* [Maven Dependencies](#mavendependencies)
* [Settings](#settings)
* [Examples](#examples)
* [Command line](#command-line)
    
## Maven Dependencies
```xml
<dependency>
   <groupId>org.csuc</groupId>
   <artifactId>transformation</artifactId>
   <version>${VERSION}</version>
</dependency>
```

## Module settings

### Type
Define kind of input type to analyze:
* OAI: an OAI-PMH set
* URL: specific adress
* File: an uploaded file

### Schema
Define metadata schema used in input:
* A2A: Archive 2 All is a schema for historical records concerning persons
* DC: Dublin Core  is a standard used for describe digital resources
* EAD: Encoded Archival Description is a standard for encoding decriptive information regarding archival records
* Memorix: Custsom metadata schema

### Format
Define result format file
* RDFXML
* NTRIPLES
* TURTLE
* JSONLD
* JSONRDF
* NQ
* NQUADS
* TRIG
* RDFTHRIFT
* TRIX

If you want to test result file on Quality Assurance module you will need to choose RDFXML.

### EDM Type
Define kind of records content
* Text
* Image
* Audio
* 3D

### Provider
Identify the metadata provider.

### Properties
Additional metadata to include in all records found in input:
* Data provider
* Language
* Rights

# Examples

## Example 1


# Command line
```
Usage: 
 {edmType | provider | rights | language | dataProvider}                                          : Example: { edmType=IMAGE,language=ca ... } (default: {})
 --format [RDFXML | NTRIPLES | TURTLE | JSONLD | RDFJSON | NQ | NQUADS | TRIG | RDFTHRIFT | TRIX] : format out (default: RDFXML)
 --hdfs                                                                                           : hdfs (default: false)
 --hdfs-home VAL                                                                                  : hdfs-home (default: /user/hdfs/echoes)
 --hdfs-uri VAL                                                                                   : hdfs-uri (default: hdfs://localhost:54310)
 --hdfs-user VAL                                                                                  : hdfs-user (default: hdfs)
 --input (-i) VAL                                                                                 : input
 --schema (-s) [A2A | DC | MEMORIX | EAD]                                                         : SCHEMA
 -l (--log-file) PATH                                                                             : log4j2.xml
 -o (--out) PATH                                                                                  : out
 -t (--type) [oai | url | file]                                                                   : choice type
 -th (--threads) <int>                                                                            : threads (default: 1)
```
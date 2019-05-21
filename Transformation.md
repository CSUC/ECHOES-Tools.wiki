This module downloads and transforms structured metadata via OAI-PMH to EDM according to the schemes defined and implemented in the [Metadata Schema Definitions](../wiki/Metadata-Schema-Definitions) and [EDM-Transformations](../wiki/EDM-Transformations) modules respectively.


* [Maven Dependencies](#mavendependencies)
* [Command line](#command-line)
    
## Maven Dependencies
```xml
<dependency>
   <groupId>org.csuc</groupId>
   <artifactId>transformation</artifactId>
   <version>${VERSION}</version>
</dependency>
```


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
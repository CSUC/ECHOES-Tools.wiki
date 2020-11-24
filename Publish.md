Allows to ingest the EDM data into [database](../wiki/Blazegraph).

# Maven Dependencies
```xml
<dependency>
   <groupId>org.csuc</groupId>
   <artifactId>publish</artifactId>
   <version>${VERSION}</version>
</dependency>
```

## Module settings
* SPARQL ENDPOINT: Ednpoint URL
* Data: a valid job from Quality Assurance module
* Content-Type: job content type
* Context-URI: Virtual graph name
* Replace data: Select this option if you want to replace data from data lake node  using source information. If it's not checked current node will be updated.

![Screen1](https://github.com/CSUC/ECHOES-Tools/blob/master/background-information/quality2.png)
Screen 1: Jobs publish screen


# Command line

```
Usage: 
 --content-type [RDFXML | NTRIPLES | TURTLE | JSONLD | RDFJSON | NQ | NQUADS | TRIG | RDFTHRIFT | TRIX]  : content type (default: RDFXML)
 --context-uri VAL                                                                                       : virtual graph
 --datastore                                                                                             : datastore (default: false)
 --datastore-host VAL                                                                                    : host (default: localhost)
 --datastore-name VAL                                                                                    : database name (default: quality)
 --datastore-port N                                                                                      : port (default: 27017)
 --deleteFiles (--deleteFiles)                                                                           : delete files (default: false)
 --hostname VAL                                                                                          : hostname (default: localhost:9999)
 --quality-id VAL                                                                                        : quality identifier
 --replace-data                                                                                          : replace data (default: true)
 -c (--charset) [UTF-8 | ISO_8859_1 | US_ASCII | UTF_16 | UTF_16BE | UTF_16LE]                                : charset out (default: UTF-8)
 -i (--input) PATH                                                                                       : file or folder input
 -n (--namespace) VAL                                                                                    : namespace (default: kb)
 -t (--threads) N   
```
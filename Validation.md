This module validate objects via jibx ([**corelib-edm-definitions** external ])

(http://www.europeana.eu/schemas/edm/EDM.xsd)

* [Maven Dependencies](#mavendependencies)
* [Command line](#command-line)

## Maven Dependencies
```xml
<dependency>
   <groupId>org.csuc</groupId>
   <artifactId>Validation-Core</artifactId>
   <version>${VERSION}</version>
</dependency>
```

# Command line

```
Usage: 
 -c (--charset) [UTF-8, ISO_8859_1, US_ASCII, UTF_16, UTF_16BE, UTF_16LE] : charset
 -i (--input) <Path>                                                      : file or folder input
 -o (--output) <Path>                                                     : output
 -s (--schematron) <Path>                                                 : schmematron
 -t (--threads) <int>                                                     : threads
```
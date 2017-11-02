Validation of objects through jibx **corelib-edm-definitions** external http://www.europeana.eu/schemas/edm/EDM.xsd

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
java -jar Validation-Core-jar-with-dependencies.jar --file ${file} --sch ${sch_file}
```
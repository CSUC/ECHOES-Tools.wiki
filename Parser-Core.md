Transparently map ECHOES entities to MongoDB documents and back.

* [Maven Dependencies](#mavendependencies)
* [Type](#type)
* [Command line](#command-line)
    

## Maven Dependencies
```xml
<dependency>
   <groupId>org.csuc</groupId>
   <artifactId>Parser-Core</artifactId>
   <version>${VERSION}</version>
</dependency>
```
## Type
* oai
* url
* file

## Method
* sax
* dom4j
* dom
* stax
* xom
* xslt

```java
Parser factory = FactoryParser.createFactory(Type(Method()));
factory.execute(URL);
factory.execute(fileOrFolder);

factory.XML(OutputStream)
factory.JOSN(OutputStream)
```
```java
Parser factory = FactoryParser.createFactory(new ParserURL(new Dom4j()));
factory.execute(new URL("https://webservices.picturae.com/a2a/20a181d4-c896-489f-9d16-20a3b7306b15?verb=ListRecords&metadataPrefix=a2a");
factory.XML(System.out);

```


# Command line
```
java -jar Parser-Core-${version}-jar-with-dependencies.jar --type [oai, url, file] --method [sax, dom4j, dom, stax, xom, xslt] --input [input] --out [out] --format [xml or json]



Transparently map ECHOES entities to MongoDB documents and back.

* [Maven Dependencies](#mavendependencies)
* [Command line](#command-line)
     * [OAI](#oai)
     * [URL](#url)
     * [FILE](#file)

## Maven Dependencies
```xml
<dependency>
   <groupId>org.csuc</groupId>
   <artifactId>Parser-Core</artifactId>
   <version>${VERSION}</version>
</dependency>
```

# Command line

## OAI

```
java -jar Parser-Core-${version}-jar-with-dependencies.jar --type oai --url ${url} --out ${out}
```

## URL

```
java -jar Parser-Core-${version}-jar-with-dependencies.jar --type url --url ${url} --out ${out}
```

## FILE

```
java -jar Parser-Core-${version}-jar-with-dependencies.jar --type file --file ${url} --out ${out}
```


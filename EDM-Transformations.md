EDM Transformations

All the schemas implement the EDM interface:

```java
public interface EDM {
	XSLTTransformations transformation(OutputStream out, Map<String,String> xsltProperties) throws Exception;
	XSLTTransformations transformation(String xslt, OutputStream out, Map<String,String> xsltProperties) throws Exception;
	XSLTTransformations transformation(String xslt) throws Exception;
	void creation();
	void creation(Charset encoding, boolean alone, OutputStream outs);
	void creation(Charset encoding, boolean alone, Writer writer);
	JibxUnMarshall validateSchema(InputStream ins, Charset enc, Class<?> classType);
	JibxUnMarshall validateSchema(InputStream ins, String name, Charset enc, Class<?> classType);
	JibxUnMarshall validateSchema(Reader rdr, Class<?> classType);
	JibxUnMarshall validateSchema(Reader rdr, String name, Class<?> classType);
	void modify(RDF rdf);
}
``` 
## Flowchart

![Flowchart](https://i.imgur.com/UGAYulx.png)

* [A2A](#a2a)
* [DC](#dc)
* [MEMORIX](#memorix)
* [EAD](#ead)


## A2A
Instance object
```java
FactoryEDM.createFactory(new A2A2EDM(String identifier, A2AType type, Map<String, String> properties));
```
## DC
Instance object
```java
FactoryEDM.createFactory(new DC2EDM(String identifier, OaiDcType dcType, Map<String, String> properties));
```
## MEMORIX
Instance object
```java
FactoryEDM.createFactory(new MEMORIX2EDM(String identifier, Memorix type, Map<String, String> properties));
```
## EAD
Instance object
```java
FactoryEDM.createFactory(new EAD2EDM(String identifier, Ead type, Map<String, String> properties));
```

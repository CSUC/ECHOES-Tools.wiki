XML Marshaling and Unmarshaling jaxb and jibx objects

* [JAXB](#jaxb)
  * [Marshal](#marshal)
  * [Unmarshal](#unmarshal)
* [JIBX](#jibx)
  * [Marshal](#marshal)
  * [Unmarshal](#unmarshal)

## JAXB

### Marshal
Instance object
```java
JaxbMarshal(Object object, Class<?> classType);
```
Options

```java
marshaller(OutputStream stream);
marshaller(OutputStream stream, Charset charset, boolean formatted, boolean fragment);
marshaller(Writer writer);
marshaller(Node node);

```

### Unmarshal
Instance object
```java
JaxbUnmarshal(File file, Class[] classType)
JaxbUnmarshal(InputStream inputStream, Class[] classType)
JaxbUnmarshal(URL url, Class[] classType)
JaxbUnmarshal(StringBuffer stringbuffer, Class[] classType)
JaxbUnmarshal(Node node, Class<?> classType)
JaxbUnmarshal(SAXSource saxSource, Class[] classType)
JaxbUnmarshal(XMLStreamReader xmlStreamReader, Class[] classType)
JaxbUnmarshal(XMLEventReader xmlEventReader, Class[] classType)
```
Options
```java
getObject()     // return data unmarshalling
isValidating()  // return boolean. Validate schema
```

## JIBX

### Marshal

```java
marshall(Object root, Class<?> classType)
marshall(Object root, String enc, Boolean alone, Class<?> classType)
marshall(Object root, String enc, Boolean alone, OutputStream outs, Class<?> classType)
marshall(Object root, String enc, Boolean alone, Writer outw, Class<?> classType)
```

### Unmarshal
```java
JibxUnMarshall(InputStream ins, Charset enc, Class<?> classType)
JibxUnMarshall(InputStream ins, String name, Charset enc, Class<?> classType)
JibxUnMarshall(Reader rdr, Class<?> classType)
JibxUnMarshall(Reader rdr, String name, Class<?> classType)
```

Options

```java
getElement() // return element unmarshalling
```
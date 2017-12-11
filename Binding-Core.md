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
JaxbMarshal jxb = new JaxbMarshal(Object object, Class<?> classType);
```
Options

```java
jxb.marshaller(OutputStream stream);
jxb.marshaller(OutputStream stream, Charset charset, boolean formatted, boolean fragment);
jxb.marshaller(Writer writer);
jxb.marshaller(Node node);

```

### Unmarshal


## JIBX

### Marshal

### Unmarshal
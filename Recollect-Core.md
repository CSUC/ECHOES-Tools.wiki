* [Maven Dependencies](#mavendependencies)
* [OAIClient](#oaiclient)
* [Command line](#command-line)
    * [ListRecords](#listrecords)
    * [Identify](#identify)
    * [ListMetadataFormats](#listmetadataformats)
    * [ListSets](#listsets)
    * [GetRecord](#getrecord)
    * [ListIdentifiers](#listidentifiers)

## Maven Dependencies
```xml
<dependency>
   <groupId>org.csuc</groupId>
   <artifactId>Recollect-Core</artifactId>
   <version>${VERSION}</version>
</dependency>
```
## OAIClient
```java
OAIClient oaiClient = new HttpOAIClient(host);         	
Recollect recollect = new Recollect(oaiClient);
```
La classe **Recollect** conté els handlers dels verbs. Només fa falta passar-li el llistat de paràmetres idoni per cada cas. Per això s'ha creat la interfície *VerbInterface* per implementar aquests handlers. Aquests són de tipus **Iterator**. S'ha reescrit el mètode **hasNext** perquè de forma recursiva es cridi fins que arribi al final de la iteració del OAI.   

```java
VerbInterface example = new VerbInterface() {
		
		@Override
		public void ListSets() throws Exception {
			
		}
		
		@Override
		public void ListRecords(String metadataPrefix, String from, String until, String granularity, String set)
				throws Exception {
			
		}
		
		@Override
		public void ListMedataFormats() throws Exception {
			
		}
		
		@Override
		public void ListIdentifiers(String metadataPrefix, String from, String until, String granularity, String set)
				throws Exception {
			
		}
		
		@Override
		public void Identify() throws Exception {
			
		}
		
		@Override
		public void GetRecord(String identifier, String metadataPrefix) throws Exception {
			
		}
	};
```
Com podria ser la implementació de *ListRecords*:

```java
@Override
public void ListRecords(String metadataPrefix, String from, String until, String granularity, String set)
		throws Exception {

			OAIClient oaiClient = new HttpOAIClient(host);         	
			Recollect recollect = new Recollect(oaiClient);
				    	
			ListRecordsParameters listRecordsParameters = new ListRecordsParameters();
			listRecordsParameters.withMetadataPrefix(metadataPrefix);
			listRecordsParameters.withSetSpec(set);
			listRecordsParameters.withFrom(dateProvider.parse(from, Granularity.fromRepresentation(granularity)));
			listRecordsParameters.withUntil(dateProvider.parse(until, Granularity.fromRepresentation(granularity)));

			Iterator<RecordType> records = recollect.listRecords(listRecordsParameters);

			DownloadListRecordData downloadData = new DownloadListRecordData(pathWithSetSpec);
			downloadData.executeWithNode(records);
}
```

# Command line

## ListRecords

```
java -jar Recollect-${version}-jar-with-dependencies.jar --host ${host} --verb ListRecords --metadataPrefix ${prefix} --edmType ${type} --provider ${provider}
```

## Identify

```
java -jar Recollect-${version}-jar-with-dependencies.jar --host ${host} --verb Identify
```

## ListMetadataFormats

```
java -jar Recollect-${version}-jar-with-dependencies.jar --host ${host} --verb ListMetadataFormats
```

## ListSets

```
java -jar Recollect-${version}-jar-with-dependencies.jar --host ${host} --verb ListSets
```

## GetRecord

```
java -jar Recollect-jar-with-dependencies.jar --host ${host}--verb GetRecord --identifier ${identifier} --metadataPrefix ${prefix} --edmType ${type} --provider ${provider}
```

## ListIdentifiers

```
java -jar Recollect-jar-with-dependencies.jar --host ${host}--verb ListIdentifiers --metadataPrefix ${prefix}
```
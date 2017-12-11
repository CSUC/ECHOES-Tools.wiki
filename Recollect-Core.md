* [Maven Dependencies](#mavendependencies)
* [OAIClient](#oaiclient)
* [Command line](#command-line)
    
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
		recollect.listRecords(listRecordsParameters, new Class[]{OAIPMHtype.class, A2AType.class, OaiDcType.class})		throws Exception {
			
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

                        recollect.listRecords(listRecordsParameters).forEach(record->{
                               //Download
                        });
}
```

# Command line
```
Usage: 
 --host VAL                                                                                                : host
 -f (--from) VAL                                                                                           : from 
 -g (--granularity) VAL                                                                                    : granularity
 -i (--identifier) VAL                                                                                     : identifier 
 -m (--metadataPrefix) VAL                                                                                 : metadataPrefix 
 -o (--out) PATH                                                                                           : out
 -r (--resumptionToken) VAL                                                                                : resumptionToken
 -s (--set) VAL                                                                                            : set 
 -u (--until) VAL                                                                                          : until 
 -v (--verb) [IDENTIFY | LIST_METADATA_FORMATS | LIST_SETS | GET_RECORD | LIST_IDENTIFIERS | LIST_RECORDS] : verb 
 -x (--xslt) PATH                                                                                          : xslt
[Arguments] {edmType | provider | rights | language | dataProvider ... }
```
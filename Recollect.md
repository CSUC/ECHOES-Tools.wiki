This module downloads and transforms structured metadata via OAI-PMH to EDM according to the schemes defined and implemented in the [Metadata Schema Definitions](../wiki/Metadata-Schema-Definitions) and [EDM-Transformations](../wiki/EDM-Transformations) modules respectively.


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
The **Recollect** class contains the verb handlers. Only the list of suitable parameters are needed as input. Due to it, the *VerbInterface* interface has been created to implement these handlers. These objects are of type **Iterator**. The method **hasNext** has been rewritten so that it is recursively called until the end of the OAI iteration.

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
Like the implementation of *ListRecords*:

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
 --format [RDFXML | NTRIPLES | TURTLE | JSONLD | RDFJSON | NQ | NQUADS | TRIG | RDFTHRIFT | TRIX | CSV | TSV] : format out (default: RDFXML)
 --host VAL                                                                                                   : host
 --schema [A2A | DC | MEMORIX | EAD]                                                                          : SCHEMA
 -f (--from) VAL                                                                                              : from 
 -g (--granularity) VAL                                                                                       : granularity
 -i (--identifier) VAL                                                                                        : identifier 
 -m (--metadataPrefix) VAL                                                                                    : metadataPrefix 
 -o (--out) PATH                                                                                              : out
 -r (--resumptionToken) VAL                                                                                   : resumptionToken
 -s (--set) VAL                                                                                               : set 
 -t (--threads) <int>                                                                                         : threads (default: 1)
 -u (--until) VAL                                                                                             : until 
 -v (--verb) [IDENTIFY | LIST_METADATA_FORMATS | LIST_SETS | GET_RECORD | LIST_IDENTIFIERS | LIST_RECORDS]    : verb
```
This module downloads and transforms structured metadata via OAI-PMH to EDM according to the schemes defined and implemented in the [Metadata Schema Definitions](../wiki/Metadata-Schema-Definitions) and [EDM-Transformations](../wiki/EDM-Transformations) modules respectively.


* [Maven Dependencies](#mavendependencies)
* [OAIClient](#oaiclient)
* [Command line](#command-line)
    
## Maven Dependencies
```xml
<dependency>
   <groupId>org.csuc</groupId>
   <artifactId>transformation</artifactId>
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
 {edmType | provider | rights | language | dataProvider ... }                                                 : {edmType | provider | rights | language | dataProvider ... } (default: {})
 --format [RDFXML | NTRIPLES | TURTLE | JSONLD | RDFJSON | NQ | NQUADS | TRIG | RDFTHRIFT | TRIX | CSV | TSV] : format out (default: RDFXML)
 --getRecord                                                                                                  : This verb is used to retrieve an individual metadata record from a repository (default: false)
 --hdfs                                                                                                       : hdfs (default: false)
 --hdfs-home VAL                                                                                              : hdfs-home (default: /user/hdfs/echoes)
 --hdfs-uri VAL                                                                                               : hdfs-uri (default: hdfs://localhost:54310)
 --hdfs-user VAL                                                                                              : hdfs-user (default: hdfs)
 --host VAL                                                                                                   : host
 --identify                                                                                                   : This verb is used to retrieve information about a repository (default: false)
 --listIdentifiers                                                                                            : This verb is an abbreviated form of ListRecords, retrieving only headers rather than records (default: false)
 --listMetadataFormats                                                                                        : This verb is used to retrieve the metadata formats available from a repository (default: false)
 --listRecords                                                                                                : This verb is used to harvest records from a repository (default: false)
 --listSets                                                                                                   : This verb is used to retrieve the set structure of a repository (default: false)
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
```
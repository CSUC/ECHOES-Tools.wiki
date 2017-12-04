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
<details>
 <summary>input</summary>
```xml
<?xml version="1.0" encoding="UTF-8"?>
<OAI-PMH xmlns="http://www.openarchives.org/OAI/2.0/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/ http://www.openarchives.org/OAI/2.0/OAI-PMH.xsd">
  <responseDate>2017-12-04T10:44:19Z</responseDate>
  <request verb="ListRecords" metadataPrefix="a2a">http://webservices-a2a.picturae.pro/20a181d4-c896-489f-9d16-20a3b7306b15/</request>
  <ListRecords xmlns:a2a="http://Mindbus.nl/A2A">
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08191b0-8e6a-cf11-b7e8-b270aef553e2</identifier>
        <datestamp>2017-11-30T22:43:35Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:293da116-bda8-a639-e28d-b1acf7c8b70a">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Wilhelmina</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Stolk</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:160e975a-808d-6246-6eb3-9d19358f4e47">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Reynier</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Geer</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
            <a2a:BirthDate>
              <a2a:Year>1767</a2a:Year>
              <a2a:Month>8</a2a:Month>
              <a2a:Day>23</a2a:Day>
            </a2a:BirthDate>
          </a2a:Person>
          <a2a:Person pid="Person:ee716084-1f0b-e882-56e6-4ac6226f6ea6">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Gerrit</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Geer</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1767</a2a:Year>
              <a2a:Month>8</a2a:Month>
              <a2a:Day>23</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:293da116-bda8-a639-e28d-b1acf7c8b70a</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:160e975a-808d-6246-6eb3-9d19358f4e47</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:ee716084-1f0b-e882-56e6-4ac6226f6ea6</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1767-08-31</a2a:From>
              <a2a:To>1767-08-31</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1767</a2a:Year>
              <a2a:Month>8</a2a:Month>
              <a2a:Day>31</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Remonstrants Dopen (1663-1930), Deel: 284, Periode: 1663-1811</a2a:Collection>
              <a2a:Book>Dopen Remonstrantsche Gemeenten Doopboek, 1663 - 1811.</a2a:Book>
              <a2a:RegistryNumber>284</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/9ca81596-f221-521c-53d8-913de2b0b670.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08191b0-8e6a-cf11-b7e8-b270aef553e2</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/9ca81596-f221-521c-53d8-913de2b0b670.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2012-07-25</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08191b0-8e6a-cf11-b7e8-b270aef553e2</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08191b0-8e6a-cf11-b7e8-b270aef553e2}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/284"&gt;Inventarisnummer 284 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b081b6e1-1814-ac19-4820-0a9d5964d3a2</identifier>
        <datestamp>2017-11-30T22:43:35Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:83063227-d187-4b7d-470c-ee2666163dc7">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Frans</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Graaf</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:b636b62a-4118-8d63-ec0d-d1740e825b32">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Lijsbeth</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Graaf</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:7a8a4f30-83d3-b789-b0ee-a8358b16d293">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Sara</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Graaf</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:690514e5-1d56-7540-8eb0-23adbf4bb8e1">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Lijsbet</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Verbrugge</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:a8b2a56f-cd25-dc86-3e5d-3061b802e415">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Daniel</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Verbrugge</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1708</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>4</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:83063227-d187-4b7d-470c-ee2666163dc7</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:b636b62a-4118-8d63-ec0d-d1740e825b32</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:7a8a4f30-83d3-b789-b0ee-a8358b16d293</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:690514e5-1d56-7540-8eb0-23adbf4bb8e1</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:a8b2a56f-cd25-dc86-3e5d-3061b802e415</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1708-01-04</a2a:From>
              <a2a:To>1708-01-04</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1708</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>4</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Pieterskerk, Deel: 226, Periode: 1699-1710</a2a:Collection>
              <a2a:Book>Dopen Pieterskerk 1699 - 30 april 1710.</a2a:Book>
              <a2a:RegistryNumber>226</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/8f0b0c4b-7ec9-173c-857d-243945bd37cb.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b081b6e1-1814-ac19-4820-0a9d5964d3a2</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/8f0b0c4b-7ec9-173c-857d-243945bd37cb.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2013-09-17</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b081b6e1-1814-ac19-4820-0a9d5964d3a2</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b081b6e1-1814-ac19-4820-0a9d5964d3a2}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/226"&gt;Inventarisnummer 226 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b081b7e4-5418-b037-027d-42785bf80f61</identifier>
        <datestamp>2017-11-30T22:43:35Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:1e4344de-78dc-4a46-eb56-cfa5033ca99f">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Albert</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Cornelis</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:b7010be9-7d4a-8b92-d41a-701fb153442b">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Catherine</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Jane</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:a9cad1fa-caec-ac57-df70-77ed22c9b633">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Lea</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Kelder</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:5fd42427-5078-bd02-77f9-a3466800ea18">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Antonius</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>le</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Prestre</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:b7b05df9-e8de-0777-0f05-a76459eb38fe">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jean</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>le</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Prestre</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1694</a2a:Year>
              <a2a:Month>5</a2a:Month>
              <a2a:Day>27</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:1e4344de-78dc-4a46-eb56-cfa5033ca99f</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:b7010be9-7d4a-8b92-d41a-701fb153442b</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:a9cad1fa-caec-ac57-df70-77ed22c9b633</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:5fd42427-5078-bd02-77f9-a3466800ea18</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:b7b05df9-e8de-0777-0f05-a76459eb38fe</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1694-05-27</a2a:From>
              <a2a:To>1694-05-27</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1694</a2a:Year>
              <a2a:Month>5</a2a:Month>
              <a2a:Day>27</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: DTB, Deel: 305, Periode: 1683-1811</a2a:Collection>
              <a2a:Book>Dopen en Trouwen RK gemeente - Kerk de Zon 3 oktober 1683 - 1811.</a2a:Book>
              <a2a:RegistryNumber>305</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/30868fb1-8a66-b9ff-1dd0-4fb7bb071065.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b081b7e4-5418-b037-027d-42785bf80f61</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/30868fb1-8a66-b9ff-1dd0-4fb7bb071065.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2013-07-02</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b081b7e4-5418-b037-027d-42785bf80f61</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b081b7e4-5418-b037-027d-42785bf80f61}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/305"&gt;Inventarisnummer 305 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b081e995-dc84-6b6c-2e90-81dc016f3e88</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:0845375a-c9da-4849-b94a-bb3315bb1b4f">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Nicolaus</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Heemskerk</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:4e2c163a-e4bd-236e-63b9-281fec9c8c1d">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Clasina</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Heemskerk</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:006c5e08-b71c-50c0-922d-4bc868d5a685">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Anna</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Spirenburg</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:3c0e0e39-3f45-a7c1-0786-0a27a5f359da">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Catharina</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van der</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Meel</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:107dfc3f-29ae-f66c-acdf-b61e07953a35">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Nicolaas</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van der</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Meel</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1796</a2a:Year>
              <a2a:Month>5</a2a:Month>
              <a2a:Day>23</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:0845375a-c9da-4849-b94a-bb3315bb1b4f</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:4e2c163a-e4bd-236e-63b9-281fec9c8c1d</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:006c5e08-b71c-50c0-922d-4bc868d5a685</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:3c0e0e39-3f45-a7c1-0786-0a27a5f359da</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:107dfc3f-29ae-f66c-acdf-b61e07953a35</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1796-05-23</a2a:From>
              <a2a:To>1796-05-23</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1796</a2a:Year>
              <a2a:Month>5</a2a:Month>
              <a2a:Day>23</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Doopboek RK Kuipersteeg, Deel: 301, Periode: 1793-1811</a2a:Collection>
              <a2a:Book>Dopen RK gemeente - Kerk aan de Kuipersteeg Doopboek, 1793 - 1811.</a2a:Book>
              <a2a:RegistryNumber>301</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/b3176601-6d46-d69c-d732-214190a5396a.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b081e995-dc84-6b6c-2e90-81dc016f3e88</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/b3176601-6d46-d69c-d732-214190a5396a.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2012-07-24</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b081e995-dc84-6b6c-2e90-81dc016f3e88</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b081e995-dc84-6b6c-2e90-81dc016f3e88}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/301"&gt;Inventarisnummer 301 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0820b71-eb49-a128-3496-cae811072210</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:0f55c20d-d949-f786-d3d0-0bf1e1293e5e">
            <a2a:PersonName>
              <a2a:PersonNameLastName>Damassie Chielen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:9dbbbdf6-7094-e55b-5dd8-f1a65918be6b">
            <a2a:PersonName>
              <a2a:PersonNameLastName>Jacob Chielen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:99491d1b-78a6-62ea-c44d-4b583bb9f462">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Marijtie Pieters</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:fa0b135c-358d-fea1-2aa9-2790db2b6390">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Michael</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:851201c7-1af0-0dd7-32dc-0e4e3fb7938b">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Dirck Chielen</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1680</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>1</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Alkemade</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:0f55c20d-d949-f786-d3d0-0bf1e1293e5e</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:9dbbbdf6-7094-e55b-5dd8-f1a65918be6b</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:99491d1b-78a6-62ea-c44d-4b583bb9f462</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:fa0b135c-358d-fea1-2aa9-2790db2b6390</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:851201c7-1af0-0dd7-32dc-0e4e3fb7938b</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Alkemade</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1680-01-01</a2a:From>
              <a2a:To>1680-01-01</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1680</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>1</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>170.1.05</a2a:Archive>
              <a2a:Collection>Deel: 170.1.05-16, Periode: 1675-1732</a2a:Collection>
              <a2a:Book>Doopboeken, 1667 - 1812.</a2a:Book>
              <a2a:Folio>40</a2a:Folio>
              <a2a:RegistryNumber>170.1.05-16</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceLastChangeDate>2017-01-09</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0820b71-eb49-a128-3496-cae811072210</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0820b71-eb49-a128-3496-cae811072210}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>* Aktenaam: Doopinschrijving Michael, 1680, Alkemade
* beginjaar: 1680
* eindjaar: 1680
* Registratiedatum: 05-05-1680
* Religie: Rooms-katholiek
* Kerk: Rijpwetering
* Gemeente: Alkemade
* Adres: Oud Ade
* Toegangsnummer: 170.1.05
* Inventarisnummer: 16

&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/170.1.05/inventarisnr/16"&gt;Inventarisnummer 170.1.05-16 van archiefnummer 170.1.05 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0821806-3174-53f9-8450-77cdbf334a4f</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:2b1efa3b-8031-51f9-d3c3-947c18dc7d09">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Celia</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Moor</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:10c75f81-f9d1-e756-d290-583b6be1ac33">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Josijntje</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Wicke</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:e780427b-4e3a-bfff-a2dd-a06a7b97a142">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Reinier</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Belfoij</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:3c2f91e8-1f69-a61c-5236-3a7b6fc42f51">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jacob</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:1af6d2eb-5726-300b-3e69-e50c0aac94f7">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Cornelis</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Schoutten</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1695</a2a:Year>
              <a2a:Month>9</a2a:Month>
              <a2a:Day>4</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:2b1efa3b-8031-51f9-d3c3-947c18dc7d09</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:10c75f81-f9d1-e756-d290-583b6be1ac33</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:e780427b-4e3a-bfff-a2dd-a06a7b97a142</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:3c2f91e8-1f69-a61c-5236-3a7b6fc42f51</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:1af6d2eb-5726-300b-3e69-e50c0aac94f7</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1695-09-04</a2a:From>
              <a2a:To>1695-09-04</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1695</a2a:Year>
              <a2a:Month>9</a2a:Month>
              <a2a:Day>4</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 243, Periode: 1691-1696</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 18 november 1691 - 23 april 1696. </a2a:Book>
              <a2a:RegistryNumber>243</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/336679a2-d87c-14f6-8fc6-368b5bd8e4a4.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0821806-3174-53f9-8450-77cdbf334a4f</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/336679a2-d87c-14f6-8fc6-368b5bd8e4a4.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0821806-3174-53f9-8450-77cdbf334a4f</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0821806-3174-53f9-8450-77cdbf334a4f}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/243"&gt;Inventarisnummer 243 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08240d4-5ad0-7a85-7ee6-6382c44b23ea</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:2783750a-09e2-fa9e-a3c5-783ececa9328">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Joannes</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Brouwer</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:0f3a8372-df77-2647-c4cd-971da1bbc29f">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Alida</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Jacops</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:f67e4343-afda-615d-dab7-f9a0b0591e3c">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Chatarina</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Brouwers</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:cfca90e4-a7c0-bb01-4a47-566c021864d1">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Nicolaus</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Bodijn</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:e060a672-5dbc-66af-c59f-f914f044079d">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Nicolaas</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Bodijn</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1734</a2a:Year>
              <a2a:Month>6</a2a:Month>
              <a2a:Day>5</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:2783750a-09e2-fa9e-a3c5-783ececa9328</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:0f3a8372-df77-2647-c4cd-971da1bbc29f</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:f67e4343-afda-615d-dab7-f9a0b0591e3c</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:cfca90e4-a7c0-bb01-4a47-566c021864d1</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:e060a672-5dbc-66af-c59f-f914f044079d</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1734-06-05</a2a:From>
              <a2a:To>1734-06-05</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1734</a2a:Year>
              <a2a:Month>6</a2a:Month>
              <a2a:Day>5</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: DTB, Deel: 293, Periode: 1705-1757</a2a:Collection>
              <a2a:Book>Dopen en Trouwen RK gemeente - Kerk aan de Bakkersteeg 1705 - 1757.</a2a:Book>
              <a2a:RegistryNumber>293</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/e03d53bc-060d-0ca2-cbfa-c26420745f70.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08240d4-5ad0-7a85-7ee6-6382c44b23ea</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/e03d53bc-060d-0ca2-cbfa-c26420745f70.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2012-08-28</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08240d4-5ad0-7a85-7ee6-6382c44b23ea</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08240d4-5ad0-7a85-7ee6-6382c44b23ea}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/293"&gt;Inventarisnummer 293 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b082bf67-5068-d8f8-74f2-de90c763bc44</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:44e1bb80-ccac-6b37-0d45-5914f5ff9bd3">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Lijsbeth</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Hendrickxdr</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:b4f3cfe9-ffbb-14fa-6711-45d228475adc">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Catelijntgen</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Hendricxdr</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:51c0ac89-ce08-a267-6a98-f70a0595e535">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>NN</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:0a8b9e10-a4a6-04c5-96b3-ee12c98944a7">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Pieter</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Hendricksz</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1661</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>9</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:44e1bb80-ccac-6b37-0d45-5914f5ff9bd3</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:b4f3cfe9-ffbb-14fa-6711-45d228475adc</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:51c0ac89-ce08-a267-6a98-f70a0595e535</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:0a8b9e10-a4a6-04c5-96b3-ee12c98944a7</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1661-01-09</a2a:From>
              <a2a:To>1661-01-09</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1661</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>9</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 237, Periode: 1659-1666</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 1 juli 1659 - 1666.</a2a:Book>
              <a2a:RegistryNumber>237</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/4fb0fa08-32a0-c568-c141-1afbda547e3e.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b082bf67-5068-d8f8-74f2-de90c763bc44</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/4fb0fa08-32a0-c568-c141-1afbda547e3e.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2017-02-20</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b082bf67-5068-d8f8-74f2-de90c763bc44</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b082bf67-5068-d8f8-74f2-de90c763bc44}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>Toevoeging bij doopdatum: In 't Gasthuijs
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/237"&gt;Inventarisnummer 237 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0832592-027c-0d36-e93f-3052e31e9aeb</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:a40e0129-9877-9ea0-fc74-326bc0e1cd2a">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Janneken</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Gillis</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:43c33ea7-bcbf-3603-1f29-3b05a53ce1ec">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jaquemijntjen</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Jans</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:37d4d83b-b2a4-f586-ccad-b69eda3dff7d">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Lodewijk</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Marijt</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:d26bf010-9906-ec8c-bd74-e92175e1fadb">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Gillis</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:9ea58281-6808-09ef-80a1-63add94c1243">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jan</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Schoute</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1651</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>25</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:a40e0129-9877-9ea0-fc74-326bc0e1cd2a</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:43c33ea7-bcbf-3603-1f29-3b05a53ce1ec</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:37d4d83b-b2a4-f586-ccad-b69eda3dff7d</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:d26bf010-9906-ec8c-bd74-e92175e1fadb</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:9ea58281-6808-09ef-80a1-63add94c1243</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1651-01-25</a2a:From>
              <a2a:To>1651-01-25</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1651</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>25</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Pieterskerk, Deel: 222, Periode: 1644-1664</a2a:Collection>
              <a2a:Book>Dopen Pieterskerk 8 juni 1644 - 29 februari 1664.</a2a:Book>
              <a2a:RegistryNumber>222</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/56dd8ba5-0afb-ff8f-43e5-5805f0527b1a.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0832592-027c-0d36-e93f-3052e31e9aeb</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/56dd8ba5-0afb-ff8f-43e5-5805f0527b1a.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2014-01-11</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0832592-027c-0d36-e93f-3052e31e9aeb</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0832592-027c-0d36-e93f-3052e31e9aeb}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/222"&gt;Inventarisnummer 222 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0832bac-8224-c527-edd6-d36afc0a4586</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:bee6b0e4-c83c-15fe-84ea-bbcffd0127ed">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jacquemin</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Paulus</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:aba4b5b4-c2d2-ea55-ff1f-5a30493ae8a7">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Raphaël</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Geer</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:70b2bfe9-2bd3-ea0a-f512-a22bf26dc317">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Barbe</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Paulus</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:b61d7590-93d7-ab6b-2087-603200a3fc97">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Marie</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Paulus</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:b533638b-b907-df5c-dc27-861994e4b0fb">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jenne</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Geer</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:74a3c8c9-55ae-9a99-358b-300ebc96906b">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Hubert</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Paulus</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:d78faf3d-f894-29d1-a390-db2fc9d5cc6b">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Marie</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Paulus</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1651</a2a:Year>
              <a2a:Month>9</a2a:Month>
              <a2a:Day>24</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:bee6b0e4-c83c-15fe-84ea-bbcffd0127ed</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:aba4b5b4-c2d2-ea55-ff1f-5a30493ae8a7</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:70b2bfe9-2bd3-ea0a-f512-a22bf26dc317</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:b61d7590-93d7-ab6b-2087-603200a3fc97</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:b533638b-b907-df5c-dc27-861994e4b0fb</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:74a3c8c9-55ae-9a99-358b-300ebc96906b</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:d78faf3d-f894-29d1-a390-db2fc9d5cc6b</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1651-09-24</a2a:From>
              <a2a:To>1651-09-24</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1651</a2a:Year>
              <a2a:Month>9</a2a:Month>
              <a2a:Day>24</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen Waalse Kerk, Deel: 272, Periode: 1647-1655</a2a:Collection>
              <a2a:Book>Dopen Vrouwekerk 1647 - 28 april 1655.</a2a:Book>
              <a2a:RegistryNumber>272</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/55defe06-3bff-0437-224b-3abbcfe445ef.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0832bac-8224-c527-edd6-d36afc0a4586</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/55defe06-3bff-0437-224b-3abbcfe445ef.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-09</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0832bac-8224-c527-edd6-d36afc0a4586</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0832bac-8224-c527-edd6-d36afc0a4586}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/272"&gt;Inventarisnummer 272 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0832f2b-ce9a-8802-c7f8-b953d70bf9cd</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:c1e46e9d-f2fa-0386-d8af-d5fb053e6db3">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Joannes</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Roode</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:c7b57370-69d1-be72-7425-851c4b5ed971">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maria</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Jans</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:f3adac5a-f254-558d-073d-27cc2fa727c4">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Rosa</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Jans</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:819969c4-6c66-ff76-b720-478f6acec67a">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maria</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Pont</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:dc74a4ed-253f-ed77-ef2c-c5180e877948">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Ludovicus</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Pont</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1723</a2a:Year>
              <a2a:Month>12</a2a:Month>
              <a2a:Day>20</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:c1e46e9d-f2fa-0386-d8af-d5fb053e6db3</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:c7b57370-69d1-be72-7425-851c4b5ed971</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:f3adac5a-f254-558d-073d-27cc2fa727c4</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:819969c4-6c66-ff76-b720-478f6acec67a</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:dc74a4ed-253f-ed77-ef2c-c5180e877948</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1723-12-20</a2a:From>
              <a2a:To>1723-12-20</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1723</a2a:Year>
              <a2a:Month>12</a2a:Month>
              <a2a:Day>20</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: DTB, Deel: 305, Periode: 1683-1811</a2a:Collection>
              <a2a:Book>Dopen en Trouwen RK gemeente - Kerk de Zon 3 oktober 1683 - 1811.</a2a:Book>
              <a2a:RegistryNumber>305</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/d0cd9806-b923-9b48-e452-4ceb18108f19.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0832f2b-ce9a-8802-c7f8-b953d70bf9cd</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/d0cd9806-b923-9b48-e452-4ceb18108f19.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2013-07-13</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0832f2b-ce9a-8802-c7f8-b953d70bf9cd</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0832f2b-ce9a-8802-c7f8-b953d70bf9cd}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/305"&gt;Inventarisnummer 305 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08330be-11ab-79cf-cf39-25504c793bac</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:8a20d216-5a87-fe1c-562d-065d61d1210f">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Karel</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Fielijn</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:ff54994d-b5c9-e471-bf62-0f2d9d18d78b">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Geertruij</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Schouten</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:cfc26a52-7386-4b58-c8aa-0bdf9c6fa084">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Susanna</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van der</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Kieft</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:f42fabf4-221a-4777-5b12-93c0022b5ac8">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Geertruij</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Kwaatgras</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:13af6fcc-7a56-a804-6fe8-c6ec973b94e3">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Abraham</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Kwaatgras</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1730</a2a:Year>
              <a2a:Month>11</a2a:Month>
              <a2a:Day>19</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:8a20d216-5a87-fe1c-562d-065d61d1210f</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:ff54994d-b5c9-e471-bf62-0f2d9d18d78b</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:cfc26a52-7386-4b58-c8aa-0bdf9c6fa084</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:f42fabf4-221a-4777-5b12-93c0022b5ac8</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:13af6fcc-7a56-a804-6fe8-c6ec973b94e3</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1730-11-19</a2a:From>
              <a2a:To>1730-11-19</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1730</a2a:Year>
              <a2a:Month>11</a2a:Month>
              <a2a:Day>19</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Loodskerk, Deel: 267, Periode: 1707-1740</a2a:Collection>
              <a2a:Book>Dopen Loots- of Oosterkerk 4 juli 1707 - 18 september 1740.</a2a:Book>
              <a2a:RegistryNumber>267</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/be8cc575-4a6d-4b27-2733-957f687558d4.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08330be-11ab-79cf-cf39-25504c793bac</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/be8cc575-4a6d-4b27-2733-957f687558d4.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2014-03-15</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08330be-11ab-79cf-cf39-25504c793bac</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08330be-11ab-79cf-cf39-25504c793bac}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/267"&gt;Inventarisnummer 267 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0834889-c2d6-25f6-b06e-92d6bf984a68</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:5ff03e68-9a7f-27dd-fd1f-d2db4af27b5e">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Aeltje</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:f8f21daa-142d-2360-f68a-68790f6a59e2">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Brechje</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:da77e720-5267-dcb6-4c7a-db2a6f661098">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Aeltje</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:ed60ff0c-7bd4-28d8-935d-a700375cc2f1">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Gerbrant</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Hendricsz</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1642</a2a:Year>
              <a2a:Month>4</a2a:Month>
              <a2a:Day>8</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:5ff03e68-9a7f-27dd-fd1f-d2db4af27b5e</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:f8f21daa-142d-2360-f68a-68790f6a59e2</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:da77e720-5267-dcb6-4c7a-db2a6f661098</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:ed60ff0c-7bd4-28d8-935d-a700375cc2f1</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1642-04-08</a2a:From>
              <a2a:To>1642-04-08</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1642</a2a:Year>
              <a2a:Month>4</a2a:Month>
              <a2a:Day>8</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 234, Periode: 1636-1644</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 1636 - 6 december 1644.</a2a:Book>
              <a2a:RegistryNumber>234</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/cfda1d26-793e-65ab-3aa6-a5774f0abd24.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0834889-c2d6-25f6-b06e-92d6bf984a68</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/cfda1d26-793e-65ab-3aa6-a5774f0abd24.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0834889-c2d6-25f6-b06e-92d6bf984a68</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0834889-c2d6-25f6-b06e-92d6bf984a68}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/234"&gt;Inventarisnummer 234 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0835af3-04fa-fc16-398b-f655562d584f</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:8bb27f28-b863-2e90-fc68-6d1734c0b273">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Ariaantje</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Hoogwoning</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:a743a78e-78c9-9716-a7ee-ea73689fc8dd">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Aaltje</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Ravensberg</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:0a9a3925-6ebc-922c-d1b0-eb20d52c50a1">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jan</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Hogewoning</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:15126662-7706-f4e0-a376-b8c04a99daa3">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Willem</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Hogewoning</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1753</a2a:Year>
              <a2a:Month>8</a2a:Month>
              <a2a:Day>19</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Rijnsburg</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:8bb27f28-b863-2e90-fc68-6d1734c0b273</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:a743a78e-78c9-9716-a7ee-ea73689fc8dd</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:0a9a3925-6ebc-922c-d1b0-eb20d52c50a1</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:15126662-7706-f4e0-a376-b8c04a99daa3</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Rijnsburg</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1753-08-19</a2a:From>
              <a2a:To>1753-08-19</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1753</a2a:Year>
              <a2a:Month>8</a2a:Month>
              <a2a:Day>19</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>700</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH, Deel: 1213, Periode: 1675-1787</a2a:Collection>
              <a2a:Book>Doopboeken NH 1675 - 1787.</a2a:Book>
              <a2a:Folio>90</a2a:Folio>
              <a2a:RegistryNumber>1213</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/c7b11a30-4e0f-1edf-70b1-de6d6bbd4956.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0835af3-04fa-fc16-398b-f655562d584f</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/c7b11a30-4e0f-1edf-70b1-de6d6bbd4956.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2012-10-23</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0835af3-04fa-fc16-398b-f655562d584f</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0835af3-04fa-fc16-398b-f655562d584f}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/0700/inventarisnr/1213"&gt;Inventarisnummer 1213 van archiefnummer 700 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0839a55-4751-cb23-6c7e-e4e7d8af19c0</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:cc699683-2cab-53e1-a897-c0d01fb6a0f5">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jasper</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Hulz</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:162c6482-7ea0-2d18-c1d9-ba7ff7311bcd">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Neeltje</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Korsen</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:5403479f-16b8-9e5e-a239-c625475faf74">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maria</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Verburgh</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:eb639933-9d1b-0e83-b889-8dfd748ec25e">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maria</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Pietersdr</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:38bc853a-a6b4-b484-e720-69bd461b7a4a">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maria</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Verburgh</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:fe5a736c-20b3-e8d9-e67a-a1ba054338a5">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Joris</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Verburgh</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1647</a2a:Year>
              <a2a:Month>6</a2a:Month>
              <a2a:Day>6</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:cc699683-2cab-53e1-a897-c0d01fb6a0f5</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:162c6482-7ea0-2d18-c1d9-ba7ff7311bcd</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:5403479f-16b8-9e5e-a239-c625475faf74</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:eb639933-9d1b-0e83-b889-8dfd748ec25e</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:38bc853a-a6b4-b484-e720-69bd461b7a4a</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:fe5a736c-20b3-e8d9-e67a-a1ba054338a5</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1647-06-06</a2a:From>
              <a2a:To>1647-06-06</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1647</a2a:Year>
              <a2a:Month>6</a2a:Month>
              <a2a:Day>6</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 235, Periode: 1644-1652</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 11 december 1644 - 11 augustus 1652.</a2a:Book>
              <a2a:RegistryNumber>235</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/31583166-c5ac-e90e-1902-866b53a18ae8.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0839a55-4751-cb23-6c7e-e4e7d8af19c0</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/31583166-c5ac-e90e-1902-866b53a18ae8.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0839a55-4751-cb23-6c7e-e4e7d8af19c0</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0839a55-4751-cb23-6c7e-e4e7d8af19c0}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/235"&gt;Inventarisnummer 235 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b083c25d-96a6-8d67-37cd-223e7ea3421c</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:a1cce76c-60ec-ae11-ead5-04a5eb48753f">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Janneke</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Jans</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:d24e9052-0ca0-9d4f-29ec-49124b6cdf12">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jan</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Claessen</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:1e35a80f-4e72-928e-1afb-41329b892fd9">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Haesie</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Piters</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:c63553dc-5225-f211-3418-14eaf8beea73">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Joanna</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:b72c0813-884b-99c8-290d-ef8a4e20de02">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Henricus</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Janssen</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1695</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>7</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:a1cce76c-60ec-ae11-ead5-04a5eb48753f</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:d24e9052-0ca0-9d4f-29ec-49124b6cdf12</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:1e35a80f-4e72-928e-1afb-41329b892fd9</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:c63553dc-5225-f211-3418-14eaf8beea73</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:b72c0813-884b-99c8-290d-ef8a4e20de02</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1695-01-07</a2a:From>
              <a2a:To>1695-01-07</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1695</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>7</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Doopboek RK Jezuïetenstatie, Deel: 306, Periode: 1670-1757</a2a:Collection>
              <a2a:Book>Doop- en trouwboek paters Jezuïeten Afschrift doop- en trouwboek van de Paters Jezuïeten te Leiden, 1670-1757. Ca. 1930.</a2a:Book>
              <a2a:RegistryNumber>306</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/04228e20-b11e-26cc-b8ee-d10c90a3c37c.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b083c25d-96a6-8d67-37cd-223e7ea3421c</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/04228e20-b11e-26cc-b8ee-d10c90a3c37c.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2012-07-24</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b083c25d-96a6-8d67-37cd-223e7ea3421c</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b083c25d-96a6-8d67-37cd-223e7ea3421c}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/306"&gt;Inventarisnummer 306 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0844c99-33c6-f6e6-3ed7-0a720b2e8b5e</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:e1654ab0-7d44-b776-53d3-264e41744ede">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Joannes</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Reessen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:4079d25d-a853-76c6-a4f5-9b5d15c7a3f5">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maria</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van der</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Cock</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:697578d9-4086-ae82-a2b6-ac44e6be657b">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Teresia</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Reessen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:928d40ef-280c-0a01-dab4-1556e44c1084">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Joannes</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Reessen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1683</a2a:Year>
              <a2a:Month>5</a2a:Month>
              <a2a:Day>15</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:e1654ab0-7d44-b776-53d3-264e41744ede</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:4079d25d-a853-76c6-a4f5-9b5d15c7a3f5</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:697578d9-4086-ae82-a2b6-ac44e6be657b</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:928d40ef-280c-0a01-dab4-1556e44c1084</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1683-05-15</a2a:From>
              <a2a:To>1683-05-15</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1683</a2a:Year>
              <a2a:Month>5</a2a:Month>
              <a2a:Day>15</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Doopboek RK Jezuïetenstatie, Deel: 306, Periode: 1670-1757</a2a:Collection>
              <a2a:Book>Doop- en trouwboek paters Jezuïeten Afschrift doop- en trouwboek van de Paters Jezuïeten te Leiden, 1670-1757. Ca. 1930.</a2a:Book>
              <a2a:RegistryNumber>306</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/ea874d16-fa08-849c-35b6-5c1cfecca7da.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0844c99-33c6-f6e6-3ed7-0a720b2e8b5e</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/ea874d16-fa08-849c-35b6-5c1cfecca7da.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2012-07-25</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0844c99-33c6-f6e6-3ed7-0a720b2e8b5e</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0844c99-33c6-f6e6-3ed7-0a720b2e8b5e}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>Getuige: R.D. (Reverendus Dominus) Joannes van Reessen
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/306"&gt;Inventarisnummer 306 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0848f6f-33fb-094d-3f52-6dffe4da1ba1</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:7be3133c-76ac-9edc-8c74-703c17b755ba">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Antonie</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Poleet</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:4e53e4af-0223-c5f8-566b-92f4481cf16d">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Geertruij</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Lauwriere</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:d391efad-c8d0-36ee-2789-00f421500596">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jakomijntje</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Lamoote</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:b7f99fbb-7941-8313-7de0-b157e241fe2e">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Willem</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Beneg</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:ede5c30f-97da-de39-da15-011deaf606c0">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Johannes</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Beneg</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1755</a2a:Year>
              <a2a:Month>4</a2a:Month>
              <a2a:Day>23</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:7be3133c-76ac-9edc-8c74-703c17b755ba</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:4e53e4af-0223-c5f8-566b-92f4481cf16d</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:d391efad-c8d0-36ee-2789-00f421500596</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:b7f99fbb-7941-8313-7de0-b157e241fe2e</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:ede5c30f-97da-de39-da15-011deaf606c0</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1755-04-23</a2a:From>
              <a2a:To>1755-04-23</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1755</a2a:Year>
              <a2a:Month>4</a2a:Month>
              <a2a:Day>23</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Pieterskerk, Deel: 229, Periode: 1741-1769</a2a:Collection>
              <a2a:Book>Dopen Pieterskerk 1741 - 1769.</a2a:Book>
              <a2a:RegistryNumber>229</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/086691c7-2502-a63f-262b-612d9f36ea85.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0848f6f-33fb-094d-3f52-6dffe4da1ba1</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/086691c7-2502-a63f-262b-612d9f36ea85.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2013-09-25</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0848f6f-33fb-094d-3f52-6dffe4da1ba1</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0848f6f-33fb-094d-3f52-6dffe4da1ba1}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/229"&gt;Inventarisnummer 229 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b084a49f-87cb-a093-fb24-6e6a922a3a42</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:0ddee6d1-ac95-b1fc-91a7-9a498bdaa56e">
            <a2a:PersonName>
              <a2a:PersonNameLastName>Gijsjen van der Jagt</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:daba96ba-3d67-93b6-bf1c-ae35d1746c06">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Gijsbert</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Molenvliet</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:e732be02-4974-2d4f-9f5d-3f3f02f94ebd">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Harme Dirksz</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Molenvliet</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1710</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>1</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Zevenhoven</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:0ddee6d1-ac95-b1fc-91a7-9a498bdaa56e</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:daba96ba-3d67-93b6-bf1c-ae35d1746c06</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:e732be02-4974-2d4f-9f5d-3f3f02f94ebd</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Zevenhoven</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1710-01-01</a2a:From>
              <a2a:To>1710-01-01</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1710</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>1</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>132.2.01</a2a:Archive>
              <a2a:Collection>Deel: 132.2.01-19, Periode: 1676-1739</a2a:Collection>
              <a2a:Book>Doopregisters, 1676-1889</a2a:Book>
              <a2a:Folio>55</a2a:Folio>
              <a2a:RegistryNumber>132.2.01-19</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceLastChangeDate>2017-01-09</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b084a49f-87cb-a093-fb24-6e6a922a3a42</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b084a49f-87cb-a093-fb24-6e6a922a3a42}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>* Aktenaam: Doopinschrijving Gijsbert Molenvliet, 1710, Zevenhoven
* beginjaar: 1710
* eindjaar: 1710
* Registratiedatum: 07-05-1710
* Religie: Nederduits-gereformeerd
* Gemeente: Zevenhoven
* Toegangsnummer: 132.2.01
* Inventarisnummer: 19

&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/132.2.01/inventarisnr/19"&gt;Inventarisnummer 132.2.01-19 van archiefnummer 132.2.01 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b084aec4-41b1-479b-5f2f-58e12d16e4fd</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:18dc3198-7e3c-fda0-b175-1f91d95cc705">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maria</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Niespen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:11529448-36dc-d03d-55df-620315cfdc85">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Mattheus</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Pietersz</a2a:PersonNamePatronym>
              <a2a:PersonNameLastName>Beij</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:e8d6b61c-66ba-190e-6ed7-c3a29b3050dd">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Lijsabet</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Jansz</a2a:PersonNamePatronym>
              <a2a:PersonNameLastName>Beij</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:381d1d8e-b61a-c97b-889b-6e5df4c9db0d">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Pieter</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Beij</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:ba3733ea-d299-0d7d-b455-1c86b6133fc6">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Johannes</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Pietersz</a2a:PersonNamePatronym>
              <a2a:PersonNameLastName>Beij</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1677</a2a:Year>
              <a2a:Month>8</a2a:Month>
              <a2a:Day>12</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:18dc3198-7e3c-fda0-b175-1f91d95cc705</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:11529448-36dc-d03d-55df-620315cfdc85</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:e8d6b61c-66ba-190e-6ed7-c3a29b3050dd</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:381d1d8e-b61a-c97b-889b-6e5df4c9db0d</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:ba3733ea-d299-0d7d-b455-1c86b6133fc6</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1677-08-12</a2a:From>
              <a2a:To>1677-08-12</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1677</a2a:Year>
              <a2a:Month>8</a2a:Month>
              <a2a:Day>12</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 239, Periode: 1674-1679</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 1 april 1674 - 1679.</a2a:Book>
              <a2a:RegistryNumber>239</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/c6dc3421-8659-ff93-f054-2be5917bae5f.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b084aec4-41b1-479b-5f2f-58e12d16e4fd</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/c6dc3421-8659-ff93-f054-2be5917bae5f.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b084aec4-41b1-479b-5f2f-58e12d16e4fd</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b084aec4-41b1-479b-5f2f-58e12d16e4fd}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/239"&gt;Inventarisnummer 239 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0857ea5-3c86-6d4a-fba4-bf678e3c1113</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:3a08ce1d-bc89-d689-a6cf-ef30a0a6a98e">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maria</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Rootmans</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:d4138c7b-f068-416e-b15f-2f4e00b6694d">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Joannes</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Splenter</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:bd9e8489-0460-f6f7-9174-2a375b00e3f7">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Anna</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Rootmans</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:9831bd10-5608-7043-e125-5b8e9f421fb1">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Gertruda</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Kempen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:26568e31-6684-9d44-22f2-4720acb1b844">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Gerard</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Kempen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1700</a2a:Year>
              <a2a:Month>4</a2a:Month>
              <a2a:Day>29</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:3a08ce1d-bc89-d689-a6cf-ef30a0a6a98e</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:d4138c7b-f068-416e-b15f-2f4e00b6694d</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:bd9e8489-0460-f6f7-9174-2a375b00e3f7</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:9831bd10-5608-7043-e125-5b8e9f421fb1</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:26568e31-6684-9d44-22f2-4720acb1b844</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1700-04-29</a2a:From>
              <a2a:To>1700-04-29</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1700</a2a:Year>
              <a2a:Month>4</a2a:Month>
              <a2a:Day>29</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Doopboek RK Jezuïetenstatie, Deel: 306, Periode: 1670-1757</a2a:Collection>
              <a2a:Book>Doop- en trouwboek paters Jezuïeten Afschrift doop- en trouwboek van de Paters Jezuïeten te Leiden, 1670-1757. Ca. 1930.</a2a:Book>
              <a2a:RegistryNumber>306</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/77e7c3ab-be42-f0f8-800f-e5be54d6c5bc.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0857ea5-3c86-6d4a-fba4-bf678e3c1113</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/77e7c3ab-be42-f0f8-800f-e5be54d6c5bc.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2012-07-24</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0857ea5-3c86-6d4a-fba4-bf678e3c1113</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0857ea5-3c86-6d4a-fba4-bf678e3c1113}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>Toevoeging onderzoeker: Gerardus van Campen. Namens Gertruda van Kempen en Paulus Rootmans.
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/306"&gt;Inventarisnummer 306 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0859dcf-c329-73de-33db-4f3649e88264</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:579346d4-76f5-8712-59f2-d74dd6ec316e">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jacoba Letta</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Zinteur</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:501ca2b3-5e43-1d87-3836-8d4d03886925">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Dievertje Susanna</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Spaan</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
            <a2a:BirthDate>
              <a2a:Year>1811</a2a:Year>
              <a2a:Month>8</a2a:Month>
              <a2a:Day>28</a2a:Day>
            </a2a:BirthDate>
          </a2a:Person>
          <a2a:Person pid="Person:c43bd40b-cf5e-255c-0ed4-c94e85f78165">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Matthys</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Spaan</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1811</a2a:Year>
              <a2a:Month>8</a2a:Month>
              <a2a:Day>28</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:579346d4-76f5-8712-59f2-d74dd6ec316e</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:501ca2b3-5e43-1d87-3836-8d4d03886925</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:c43bd40b-cf5e-255c-0ed4-c94e85f78165</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1811-09-04</a2a:From>
              <a2a:To>1811-09-04</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1811</a2a:Year>
              <a2a:Month>9</a2a:Month>
              <a2a:Day>4</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Pieterskerk, Deel: 231, Periode: 1796-1811</a2a:Collection>
              <a2a:Book>Dopen Pieterskerk 1796 - 1811.</a2a:Book>
              <a2a:RegistryNumber>231</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/3faac4e8-dc2f-d131-b9e0-0a461c987984.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0859dcf-c329-73de-33db-4f3649e88264</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/3faac4e8-dc2f-d131-b9e0-0a461c987984.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2013-08-17</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0859dcf-c329-73de-33db-4f3649e88264</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0859dcf-c329-73de-33db-4f3649e88264}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/231"&gt;Inventarisnummer 231 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b085b7d2-9aae-da06-b341-e18b6b8ca50e</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:6f62a8a1-ee37-cf45-f71b-18de288e67c5">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Agniet</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Meijers</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:d0f254ea-b170-d1e7-4bf1-76ac3349add9">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Sara</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Willems</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:591e9170-8c49-97a0-5263-5fd26c6b1df6">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Willem</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Meijers</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:ad27e873-2d1c-225c-e269-4ffdaed97b13">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Daniel</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Meijers</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1621</a2a:Year>
              <a2a:Month>10</a2a:Month>
              <a2a:Day>17</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:6f62a8a1-ee37-cf45-f71b-18de288e67c5</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:d0f254ea-b170-d1e7-4bf1-76ac3349add9</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:591e9170-8c49-97a0-5263-5fd26c6b1df6</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:ad27e873-2d1c-225c-e269-4ffdaed97b13</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1621-10-17</a2a:From>
              <a2a:To>1621-10-17</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1621</a2a:Year>
              <a2a:Month>10</a2a:Month>
              <a2a:Day>17</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 232, Periode: 1621-1628</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 1621 - 17 augustus 1628.</a2a:Book>
              <a2a:RegistryNumber>232</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/12bbeb22-7f7e-a059-789a-bd5684e801ee.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b085b7d2-9aae-da06-b341-e18b6b8ca50e</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/12bbeb22-7f7e-a059-789a-bd5684e801ee.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b085b7d2-9aae-da06-b341-e18b6b8ca50e</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b085b7d2-9aae-da06-b341-e18b6b8ca50e}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/232"&gt;Inventarisnummer 232 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b085ec4f-ddd3-4b2c-03b4-87d806279e68</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:650f1aa8-8d35-5fb4-9ea0-d1c3e1b34962">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Cornelis Janze</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Teijsterman</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:4ac44056-92bb-a74f-ca45-b21a5a781f6c">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jan Willemsz</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Teijsterman</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1687</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>1</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Nieuwkoop en Noorden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:650f1aa8-8d35-5fb4-9ea0-d1c3e1b34962</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:4ac44056-92bb-a74f-ca45-b21a5a781f6c</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Nieuwkoop</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1687-01-01</a2a:From>
              <a2a:To>1687-01-01</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1687</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>1</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>162.1.07</a2a:Archive>
              <a2a:Collection>Deel: 162.1.07-4, Periode: 1662-1814</a2a:Collection>
              <a2a:Book>Doopboeken, 1662 - 1814.</a2a:Book>
              <a2a:Folio>33</a2a:Folio>
              <a2a:RegistryNumber>162.1.07-4</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceLastChangeDate>2017-01-09</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b085ec4f-ddd3-4b2c-03b4-87d806279e68</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b085ec4f-ddd3-4b2c-03b4-87d806279e68}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>* Aktenaam: Doopinschrijving Cornelis Janze Teijsterman, 1687, Nieuwkoop en Noorden
* beginjaar: 1687
* eindjaar: 1687
* Registratiedatum: 13-06-1687
* Religie: Remonstrants
* Gemeente: Nieuwkoop en Noorden
* Toegangsnummer: 162.1.07
* Inventarisnummer: 4

&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/162.1.07/inventarisnr/4"&gt;Inventarisnummer 162.1.07-4 van archiefnummer 162.1.07 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0868273-ffeb-1023-1780-bbfd35e0b440</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:47023c2b-96da-f180-b279-6419ad51b487">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Herman</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Pieters</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:207a816b-491f-0342-d200-c72663c2df12">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Trijntgen</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Arents</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:d8858135-51f2-5860-02b2-d68057d65f18">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Arent</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:4f7491a6-3b79-75a0-bc91-261195a390d1">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Pieter</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Hercules</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1641</a2a:Year>
              <a2a:Month>2</a2a:Month>
              <a2a:Day>17</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:47023c2b-96da-f180-b279-6419ad51b487</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:207a816b-491f-0342-d200-c72663c2df12</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:d8858135-51f2-5860-02b2-d68057d65f18</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:4f7491a6-3b79-75a0-bc91-261195a390d1</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1641-02-17</a2a:From>
              <a2a:To>1641-02-17</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1641</a2a:Year>
              <a2a:Month>2</a2a:Month>
              <a2a:Day>17</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 234, Periode: 1636-1644</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 1636 - 6 december 1644.</a2a:Book>
              <a2a:RegistryNumber>234</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/5a8d6d4a-f052-3c5d-e95d-33648d00e0ed.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0868273-ffeb-1023-1780-bbfd35e0b440</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/5a8d6d4a-f052-3c5d-e95d-33648d00e0ed.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0868273-ffeb-1023-1780-bbfd35e0b440</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0868273-ffeb-1023-1780-bbfd35e0b440}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/234"&gt;Inventarisnummer 234 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b086b9c4-018c-112c-2f0d-e006b08c5640</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:00e3e4ea-8d09-a88f-aa12-50ef8830ffb8">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Bartholomeus</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Anderlaan</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:034630cb-87e1-a812-91cc-f4619ec2ed6b">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Geertruijd</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Lussenburg</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:1d83176c-ab94-d068-9eda-df47d52d97d3">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Ariaentje</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Lussenburg</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:13c8adc0-4c6f-7065-0855-2730de71b09e">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Geertruijd</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Anderlaan</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:0d81d8a9-180e-f63a-9f10-990cc2fb2651">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Gerrit</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Anderlaan</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1690</a2a:Year>
              <a2a:Month>11</a2a:Month>
              <a2a:Day>26</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:00e3e4ea-8d09-a88f-aa12-50ef8830ffb8</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:034630cb-87e1-a812-91cc-f4619ec2ed6b</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:1d83176c-ab94-d068-9eda-df47d52d97d3</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:13c8adc0-4c6f-7065-0855-2730de71b09e</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:0d81d8a9-180e-f63a-9f10-990cc2fb2651</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1690-11-26</a2a:From>
              <a2a:To>1690-11-26</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1690</a2a:Year>
              <a2a:Month>11</a2a:Month>
              <a2a:Day>26</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Marekerk, Deel: 260, Periode: 1684-1700</a2a:Collection>
              <a2a:Book>Dopen Nieuwe- of Marekerk 3 december 1684 -  1700.</a2a:Book>
              <a2a:RegistryNumber>260</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/972bdaf4-c7c4-6386-3f16-e13d3647def6.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b086b9c4-018c-112c-2f0d-e006b08c5640</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/972bdaf4-c7c4-6386-3f16-e13d3647def6.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2014-05-03</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b086b9c4-018c-112c-2f0d-e006b08c5640</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b086b9c4-018c-112c-2f0d-e006b08c5640}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/260"&gt;Inventarisnummer 260 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b086e2a6-be04-c8d6-ccfd-8c735eb89079</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:fb6533b7-3f56-b0bf-a648-155600ac1f0e">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Elijas</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Voet</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:abc62587-c421-b179-39cd-c41d8aa30766">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jan</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Kijele</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:275f0654-7beb-afdd-a9f1-6a7e18652e82">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Magdaleentjen</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Voet</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:32beaf98-5e90-e330-2c30-9899033c259b">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Sara</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Kijele</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:c05215ba-27bb-a0a6-8a64-c232e938b9df">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Pieter</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:468517c4-6d6a-ed93-f196-22c1ab50f9c2">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Abram</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Joosten</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1627</a2a:Year>
              <a2a:Month>9</a2a:Month>
              <a2a:Day>7</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:fb6533b7-3f56-b0bf-a648-155600ac1f0e</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:abc62587-c421-b179-39cd-c41d8aa30766</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:275f0654-7beb-afdd-a9f1-6a7e18652e82</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:32beaf98-5e90-e330-2c30-9899033c259b</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:c05215ba-27bb-a0a6-8a64-c232e938b9df</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:468517c4-6d6a-ed93-f196-22c1ab50f9c2</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1627-09-07</a2a:From>
              <a2a:To>1627-09-07</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1627</a2a:Year>
              <a2a:Month>9</a2a:Month>
              <a2a:Day>7</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 232, Periode: 1621-1628</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 1621 - 17 augustus 1628.</a2a:Book>
              <a2a:RegistryNumber>232</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/43aa5c1c-7985-1e34-84ef-3830c8e0bd94.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b086e2a6-be04-c8d6-ccfd-8c735eb89079</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/43aa5c1c-7985-1e34-84ef-3830c8e0bd94.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b086e2a6-be04-c8d6-ccfd-8c735eb89079</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b086e2a6-be04-c8d6-ccfd-8c735eb89079}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>Tweeling met Jan
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/232"&gt;Inventarisnummer 232 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0872bb0-4d1a-754a-98d9-fb5b79b6c16c</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:a27c8314-921c-cf4b-147b-f898b303e306">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Miché</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Martin</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:3ef465d0-835e-86db-4f51-ed95b4ffbe11">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Susanne</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Ogé</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:1fdfe798-cdc8-8f2c-eb62-0186e2febea7">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Marie</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Cricqué</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:df6cda30-b031-13c5-23c5-4ac29ba35fbd">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Marie</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Baudri</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:e9617f1b-4c34-2dc8-55fb-ac976d861d55">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Pierre</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Baudri</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1661</a2a:Year>
              <a2a:Month>6</a2a:Month>
              <a2a:Day>26</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:a27c8314-921c-cf4b-147b-f898b303e306</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:3ef465d0-835e-86db-4f51-ed95b4ffbe11</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:1fdfe798-cdc8-8f2c-eb62-0186e2febea7</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:df6cda30-b031-13c5-23c5-4ac29ba35fbd</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:e9617f1b-4c34-2dc8-55fb-ac976d861d55</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1661-06-26</a2a:From>
              <a2a:To>1661-06-26</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1661</a2a:Year>
              <a2a:Month>6</a2a:Month>
              <a2a:Day>26</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen Waalse Kerk, Deel: 273, Periode: 1655-1669</a2a:Collection>
              <a2a:Book>Dopen Vrouwekerk 2 mei 1655 - 1669.</a2a:Book>
              <a2a:RegistryNumber>273</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/5f388388-97df-f05d-46cf-7ccdb4fa4fe8.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0872bb0-4d1a-754a-98d9-fb5b79b6c16c</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/5f388388-97df-f05d-46cf-7ccdb4fa4fe8.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2012-04-23</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0872bb0-4d1a-754a-98d9-fb5b79b6c16c</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0872bb0-4d1a-754a-98d9-fb5b79b6c16c}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/273"&gt;Inventarisnummer 273 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b087718e-40b3-b5fa-253b-917bfec64ebc</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:08c74894-f7f8-00fa-314f-4b93edea3381">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Joannes</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Paulus</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:942314d3-9a3b-005d-22ff-4152d5ddb683">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Elisabeth</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Kouwenburg</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:0fab1613-3d99-dfa5-ea1b-5b2e84641dd7">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Catharina</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Paulus</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:1c097e35-b227-ef48-938f-127264e3ba83">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Gertrudis Elisabeth</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Smits</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:02d28a3b-6d82-4122-80c2-d286a7106bfc">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Hendrik</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Smits</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1800</a2a:Year>
              <a2a:Month>7</a2a:Month>
              <a2a:Day>14</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:08c74894-f7f8-00fa-314f-4b93edea3381</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:942314d3-9a3b-005d-22ff-4152d5ddb683</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:0fab1613-3d99-dfa5-ea1b-5b2e84641dd7</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:1c097e35-b227-ef48-938f-127264e3ba83</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:02d28a3b-6d82-4122-80c2-d286a7106bfc</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1800-07-14</a2a:From>
              <a2a:To>1800-07-14</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1800</a2a:Year>
              <a2a:Month>7</a2a:Month>
              <a2a:Day>14</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Doopboek RK Appelmarktstatie, Deel: 289, Periode: 1799-1811</a2a:Collection>
              <a2a:Book>Dopen RK gemeente - Kerk aan de Appelmarkt 1799 - 1811.</a2a:Book>
              <a2a:RegistryNumber>289</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/dcd11c45-d885-ff9e-c16e-22777ad8606a.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b087718e-40b3-b5fa-253b-917bfec64ebc</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/dcd11c45-d885-ff9e-c16e-22777ad8606a.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2017-03-02</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b087718e-40b3-b5fa-253b-917bfec64ebc</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b087718e-40b3-b5fa-253b-917bfec64ebc}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/289"&gt;Inventarisnummer 289 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b087c1ae-7041-3573-6c83-e8280ff4911e</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:4cb66f81-0c5a-8452-f1a7-6adf89869fcb">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Joannes</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Dievoer</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:3de82f6e-ecac-26ae-fe4a-e9d840d40301">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Belitje</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Michielz.</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:d0e2e0ef-b8be-a3c3-b8dc-c703b30ee488">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Lijsbeth</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Kormans</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:f34ad76e-441d-9ed7-9f2c-67a4a171341f">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Lijsbeth</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Nieuwaart</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:223b2a05-c05b-b30f-60d6-adef136ad0c3">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Burgert</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Nieuwaart</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1709</a2a:Year>
              <a2a:Month>3</a2a:Month>
              <a2a:Day>21</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:4cb66f81-0c5a-8452-f1a7-6adf89869fcb</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:3de82f6e-ecac-26ae-fe4a-e9d840d40301</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:d0e2e0ef-b8be-a3c3-b8dc-c703b30ee488</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:f34ad76e-441d-9ed7-9f2c-67a4a171341f</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:223b2a05-c05b-b30f-60d6-adef136ad0c3</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1709-03-21</a2a:From>
              <a2a:To>1709-03-21</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1709</a2a:Year>
              <a2a:Month>3</a2a:Month>
              <a2a:Day>21</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 246, Periode: 1705-1710</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 10 oktober 1705 - 1710.</a2a:Book>
              <a2a:RegistryNumber>246</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/4c16fd95-bf51-0d47-aa3c-f0aab58f5dd4.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b087c1ae-7041-3573-6c83-e8280ff4911e</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/4c16fd95-bf51-0d47-aa3c-f0aab58f5dd4.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b087c1ae-7041-3573-6c83-e8280ff4911e</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b087c1ae-7041-3573-6c83-e8280ff4911e}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/246"&gt;Inventarisnummer 246 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b087e998-b020-1ac6-f058-5e9df6e61c9e</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:23ed415e-3f47-bb03-a97e-242184fdf01c">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Arnaud</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>le</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Ferre</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:68e9f17a-4088-511f-c565-c45edacab86f">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jeanne</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>du</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Chataille</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:65550b02-4ca1-e25b-e47f-7056aab848b1">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Nicolle</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Noille</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:225bb746-a672-7bb7-e66e-e39b496020d6">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Arnaud</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>le</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Cler</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
            <a2a:BirthDate>
              <a2a:Year>1688</a2a:Year>
              <a2a:Month>3</a2a:Month>
              <a2a:Day>27</a2a:Day>
            </a2a:BirthDate>
          </a2a:Person>
          <a2a:Person pid="Person:64f7dc37-f912-3e15-84f4-cc6f19e1f5c2">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jean</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>le</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Cler</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1688</a2a:Year>
              <a2a:Month>3</a2a:Month>
              <a2a:Day>27</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:23ed415e-3f47-bb03-a97e-242184fdf01c</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:68e9f17a-4088-511f-c565-c45edacab86f</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:65550b02-4ca1-e25b-e47f-7056aab848b1</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:225bb746-a672-7bb7-e66e-e39b496020d6</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:64f7dc37-f912-3e15-84f4-cc6f19e1f5c2</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1688-03-28</a2a:From>
              <a2a:To>1688-03-28</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1688</a2a:Year>
              <a2a:Month>3</a2a:Month>
              <a2a:Day>28</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen Waalse Kerk, Deel: 274, Periode: 1670-1700</a2a:Collection>
              <a2a:Book>Dopen Vrouwekerk 1670 - 1695.</a2a:Book>
              <a2a:RegistryNumber>274</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/4727e05f-1335-9455-632b-89765f425806.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b087e998-b020-1ac6-f058-5e9df6e61c9e</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/4727e05f-1335-9455-632b-89765f425806.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2013-06-25</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b087e998-b020-1ac6-f058-5e9df6e61c9e</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b087e998-b020-1ac6-f058-5e9df6e61c9e}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/274"&gt;Inventarisnummer 274 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0886324-cd4a-5cbe-48c4-56a55975d4fd</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:40c06bae-c06e-fe6a-3d8c-319e76d33a0d">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Catherine Elizabet</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Scaerm</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:91f12f03-5a84-00bf-9486-e3dca0eadcad">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Louis</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Auguste</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:87bb455e-45fa-1fbd-7606-d0439fbba65f">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Marie Lusia</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:a4fc501c-a9ed-6264-14d4-db3210efeae4">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Pierre</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Larde</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:7e18a166-0354-5492-6a53-ceb437abfe3e">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Marie Elisabet</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Larde</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
            <a2a:BirthDate>
              <a2a:Year>1743</a2a:Year>
              <a2a:Month>6</a2a:Month>
              <a2a:Day>24</a2a:Day>
            </a2a:BirthDate>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1743</a2a:Year>
              <a2a:Month>6</a2a:Month>
              <a2a:Day>24</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:40c06bae-c06e-fe6a-3d8c-319e76d33a0d</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:91f12f03-5a84-00bf-9486-e3dca0eadcad</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:87bb455e-45fa-1fbd-7606-d0439fbba65f</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:a4fc501c-a9ed-6264-14d4-db3210efeae4</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:7e18a166-0354-5492-6a53-ceb437abfe3e</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1743-06-26</a2a:From>
              <a2a:To>1743-06-26</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1743</a2a:Year>
              <a2a:Month>6</a2a:Month>
              <a2a:Day>26</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen Waalse Kerk, Deel: 275, Periode: 1696-1748</a2a:Collection>
              <a2a:Book>Dopen Vrouwekerk 1696 - 1 mei 1748.</a2a:Book>
              <a2a:RegistryNumber>275</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/c41642eb-6ab4-07ab-1299-711e99da25cd.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0886324-cd4a-5cbe-48c4-56a55975d4fd</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/c41642eb-6ab4-07ab-1299-711e99da25cd.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-09</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0886324-cd4a-5cbe-48c4-56a55975d4fd</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0886324-cd4a-5cbe-48c4-56a55975d4fd}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/275"&gt;Inventarisnummer 275 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08872ae-b90b-fc64-5700-f099aba7152c</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:0cf77b17-3fd3-1357-56de-eed39eb00fae">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Adam</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Bremen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:b3ff2f81-e213-d239-f27c-6680d4cc39be">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Barber</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Jans</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:378c23da-fe25-70e7-268e-5543a10e0cbe">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Nicolaes</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:7c6ea75a-f180-b741-938f-73d7a905c809">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Claes</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Tomasz</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1660</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>18</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:0cf77b17-3fd3-1357-56de-eed39eb00fae</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:b3ff2f81-e213-d239-f27c-6680d4cc39be</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:378c23da-fe25-70e7-268e-5543a10e0cbe</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:7c6ea75a-f180-b741-938f-73d7a905c809</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1660-01-18</a2a:From>
              <a2a:To>1660-01-18</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1660</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>18</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 237, Periode: 1659-1666</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 1 juli 1659 - 1666.</a2a:Book>
              <a2a:RegistryNumber>237</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/2b0dd218-0ae6-2283-38f0-807fde284804.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08872ae-b90b-fc64-5700-f099aba7152c</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/2b0dd218-0ae6-2283-38f0-807fde284804.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08872ae-b90b-fc64-5700-f099aba7152c</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08872ae-b90b-fc64-5700-f099aba7152c}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/237"&gt;Inventarisnummer 237 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0887875-8dfe-7b60-907e-df6b44254884</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:ab1ecd9d-9c2e-ebd3-a01f-7819c03295b4">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Leuntje</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Veen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:c1a6b037-a07c-d90f-65fa-ac5a86a54140">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jannetje</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Verbeek</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:4ea85e21-2cac-ce40-5acc-b856a5ae5588">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jannetje</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Ruiter</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:9f2f4cb7-98f2-5a23-236e-d2ff74bec9c4">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Klaas</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Ruiter</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1741</a2a:Year>
              <a2a:Month>8</a2a:Month>
              <a2a:Day>8</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:ab1ecd9d-9c2e-ebd3-a01f-7819c03295b4</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:c1a6b037-a07c-d90f-65fa-ac5a86a54140</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:4ea85e21-2cac-ce40-5acc-b856a5ae5588</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:9f2f4cb7-98f2-5a23-236e-d2ff74bec9c4</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1741-08-08</a2a:From>
              <a2a:To>1741-08-08</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1741</a2a:Year>
              <a2a:Month>8</a2a:Month>
              <a2a:Day>8</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 251, Periode: 1741-1754</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 2 mei 1741 - 1754.</a2a:Book>
              <a2a:RegistryNumber>251</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/1f77c1e2-779a-5105-1b46-0576326ad24d.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0887875-8dfe-7b60-907e-df6b44254884</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/1f77c1e2-779a-5105-1b46-0576326ad24d.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0887875-8dfe-7b60-907e-df6b44254884</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0887875-8dfe-7b60-907e-df6b44254884}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/251"&gt;Inventarisnummer 251 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0899d5c-12e0-89fd-2a28-2d8a9ee31ace</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:0c9aa12c-4593-4c27-6eb7-25913928f981">
            <a2a:PersonName>
              <a2a:PersonNameLastName>Willem Janss</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:72af8478-c196-0774-0f00-d71cb13712fb">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maritge</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:498f827a-82f4-4c96-95d3-7414d4d405b2">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Claes Janss</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1649</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>1</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leimuiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:0c9aa12c-4593-4c27-6eb7-25913928f981</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:72af8478-c196-0774-0f00-d71cb13712fb</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:498f827a-82f4-4c96-95d3-7414d4d405b2</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leimuiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1649-01-01</a2a:From>
              <a2a:To>1649-01-01</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1649</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>1</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>123.1.14</a2a:Archive>
              <a2a:Collection>Deel: 123.1.14-1, Periode: 1643-1673</a2a:Collection>
              <a2a:Book>Doopboeken, 1643 - 1812.</a2a:Book>
              <a2a:Folio>37</a2a:Folio>
              <a2a:RegistryNumber>123.1.14-1</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceLastChangeDate>2017-01-09</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0899d5c-12e0-89fd-2a28-2d8a9ee31ace</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0899d5c-12e0-89fd-2a28-2d8a9ee31ace}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>* Aktenaam: Doopinschrijving Maritge, 1649, Leimuiden
* beginjaar: 1649
* eindjaar: 1649
* Registratiedatum: 01-08-1649
* Religie: Nederduits-gereformeerd
* Gemeente: Leimuiden
* Toegangsnummer: 123.1.14
* Inventarisnummer: 1

&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/123.1.14/inventarisnr/1"&gt;Inventarisnummer 123.1.14-1 van archiefnummer 123.1.14 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b089b8de-44b8-5873-8dad-9969c5b6af80</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:4a33a352-ed53-9b66-e276-e0a30e744e18">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Albertus</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Hyer</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:bf4a1934-b4b4-f781-db13-2d4e436ca6bb">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Levina</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Baerkmans</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:4cd0a931-01cf-8d80-ce3f-2899a55650f9">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Beli</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Jans</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:5bae07aa-d47e-d1ac-ff1c-8bf385e20e42">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Joannes Albertus</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:93a652c5-d37f-6d19-411b-db6612870f68">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Philip</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Philipsen</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1660</a2a:Year>
              <a2a:Month>2</a2a:Month>
              <a2a:Day>17</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:4a33a352-ed53-9b66-e276-e0a30e744e18</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:bf4a1934-b4b4-f781-db13-2d4e436ca6bb</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:4cd0a931-01cf-8d80-ce3f-2899a55650f9</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:5bae07aa-d47e-d1ac-ff1c-8bf385e20e42</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:93a652c5-d37f-6d19-411b-db6612870f68</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1660-02-17</a2a:From>
              <a2a:To>1660-02-17</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1660</a2a:Year>
              <a2a:Month>2</a2a:Month>
              <a2a:Day>17</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: DTB, Deel: 290, Periode: 1642-1661</a2a:Collection>
              <a2a:Book>Dopen en Trouwen RK gemeente - Kerk aan de Bakkersteeg 1642 - 1661.</a2a:Book>
              <a2a:RegistryNumber>290</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/872d7b1d-7b1d-918a-5e93-e8f332205d47.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b089b8de-44b8-5873-8dad-9969c5b6af80</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/872d7b1d-7b1d-918a-5e93-e8f332205d47.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2014-08-19</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b089b8de-44b8-5873-8dad-9969c5b6af80</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b089b8de-44b8-5873-8dad-9969c5b6af80}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/290"&gt;Inventarisnummer 290 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b089cb22-ac35-9620-a3b9-d65364bfce53</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:94700955-c8b5-fe06-571b-08d963f3e45c">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Dirkje</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Passchier</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:82a2237a-85ba-3e83-190d-a5d5df8cc2c4">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jannetje</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Passchier</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:cf6b9a37-3ef9-49e2-f9e9-ce5f2800e0bf">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Cornelis</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Ouwersloot</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:232058af-139b-68de-2607-d4d6baa244a8">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jacob</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Ouwersloot</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
            <a2a:BirthDate>
              <a2a:Year>1797</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>1</a2a:Day>
            </a2a:BirthDate>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1797</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>1</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiderdorp</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:94700955-c8b5-fe06-571b-08d963f3e45c</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:82a2237a-85ba-3e83-190d-a5d5df8cc2c4</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:cf6b9a37-3ef9-49e2-f9e9-ce5f2800e0bf</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:232058af-139b-68de-2607-d4d6baa244a8</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiderdorp</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1797-01-08</a2a:From>
              <a2a:To>1797-01-08</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1797</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>8</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>800</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH, Deel: 1478, Periode: 1740-1811</a2a:Collection>
              <a2a:Book>Doopboek NH 1740 - 1811.</a2a:Book>
              <a2a:RegistryNumber>1478</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/c31bc6f0-fc2f-f947-d838-f26722015c30.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b089cb22-ac35-9620-a3b9-d65364bfce53</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/c31bc6f0-fc2f-f947-d838-f26722015c30.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2014-09-01</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b089cb22-ac35-9620-a3b9-d65364bfce53</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b089cb22-ac35-9620-a3b9-d65364bfce53}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/0800/inventarisnr/1478"&gt;Inventarisnummer 1478 van archiefnummer 800 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b089cf84-53a5-0cd7-82be-a561a3665edb</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:8922f051-d013-0a91-7268-22a8f98cd902">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jannetje</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Pieters</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:4f250edd-55f6-f774-bbd7-970577c26e09">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Pietertje</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Jacobs</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:300fd4c7-d185-5597-aa33-7bcbd63106cb">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Marij</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:4da8f798-ee4d-7625-e742-bd0c97603ff0">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Leendert</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Ritsert</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1652</a2a:Year>
              <a2a:Month>2</a2a:Month>
              <a2a:Day>11</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:8922f051-d013-0a91-7268-22a8f98cd902</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:4f250edd-55f6-f774-bbd7-970577c26e09</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:300fd4c7-d185-5597-aa33-7bcbd63106cb</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:4da8f798-ee4d-7625-e742-bd0c97603ff0</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1652-02-11</a2a:From>
              <a2a:To>1652-02-11</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1652</a2a:Year>
              <a2a:Month>2</a2a:Month>
              <a2a:Day>11</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 235, Periode: 1644-1652</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 11 december 1644 - 11 augustus 1652.</a2a:Book>
              <a2a:RegistryNumber>235</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/653aa3d5-2a29-1f9d-8d3b-b41e0f8ba6d6.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b089cf84-53a5-0cd7-82be-a561a3665edb</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/653aa3d5-2a29-1f9d-8d3b-b41e0f8ba6d6.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b089cf84-53a5-0cd7-82be-a561a3665edb</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b089cf84-53a5-0cd7-82be-a561a3665edb}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/235"&gt;Inventarisnummer 235 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08a237d-39d5-92ca-59e3-5742a7ab5333</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:613ace5b-7459-61ad-0e98-66aee7cd4e98">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Suzanna</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Hennik</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:60b3a8a0-ae06-94a7-a9b1-f0280367fa57">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Batje</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Hennik</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:e9055353-e9b0-57fb-1f92-92b79d76d09d">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jan</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Philippo</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:d9684759-026b-2725-8a19-0cfd74f48c8b">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jan</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Philippo</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1804</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>8</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:613ace5b-7459-61ad-0e98-66aee7cd4e98</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:60b3a8a0-ae06-94a7-a9b1-f0280367fa57</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:e9055353-e9b0-57fb-1f92-92b79d76d09d</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:d9684759-026b-2725-8a19-0cfd74f48c8b</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1804-01-08</a2a:From>
              <a2a:To>1804-01-08</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1804</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>8</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 257, Periode: 1804-1811</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 1804 - 1811.</a2a:Book>
              <a2a:RegistryNumber>257</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/8c815208-6544-517e-cea9-ed1d7bcb921a.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08a237d-39d5-92ca-59e3-5742a7ab5333</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/8c815208-6544-517e-cea9-ed1d7bcb921a.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08a237d-39d5-92ca-59e3-5742a7ab5333</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08a237d-39d5-92ca-59e3-5742a7ab5333}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/257"&gt;Inventarisnummer 257 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08abe0e-c679-b7b6-d3d2-7dbe6ec59796</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:b5735943-39d2-5177-c5d3-540136da1b99">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Christiaen</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Weitens</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:c1f05af0-a40e-6667-8f65-bcf1319b35bc">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Josijntgem</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Getere</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:4d0b8fad-6e51-0c3e-38f9-740ac167f7f3">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jannetgen</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Crawelaers</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:fd0c29b2-1ac1-5f42-75d5-d0be2af17ec8">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Elisabeth</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Weitens</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:a5a3499f-e472-312e-c6ce-75056a363d46">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Christiaen</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Weitens</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1624</a2a:Year>
              <a2a:Month>3</a2a:Month>
              <a2a:Day>27</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:b5735943-39d2-5177-c5d3-540136da1b99</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:c1f05af0-a40e-6667-8f65-bcf1319b35bc</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:4d0b8fad-6e51-0c3e-38f9-740ac167f7f3</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:fd0c29b2-1ac1-5f42-75d5-d0be2af17ec8</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:a5a3499f-e472-312e-c6ce-75056a363d46</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1624-03-27</a2a:From>
              <a2a:To>1624-03-27</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1624</a2a:Year>
              <a2a:Month>3</a2a:Month>
              <a2a:Day>27</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Pieterskerk, Deel: 221, Periode: 1621-1644</a2a:Collection>
              <a2a:Book>Dopen Pieterskerk 1621 - 3 juni 1644.</a2a:Book>
              <a2a:RegistryNumber>221</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/a448099d-a0a4-3e50-773c-aa617d33ac3e.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08abe0e-c679-b7b6-d3d2-7dbe6ec59796</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/a448099d-a0a4-3e50-773c-aa617d33ac3e.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2013-09-10</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08abe0e-c679-b7b6-d3d2-7dbe6ec59796</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08abe0e-c679-b7b6-d3d2-7dbe6ec59796}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/221"&gt;Inventarisnummer 221 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08afa40-efd0-dd80-3502-9207ac4d7628</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:4dae77df-769a-b395-72cc-5f2f03e4c05d">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Elisabeth</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Willems</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:2662174f-bf59-779e-374d-0a756ddf153c">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Willem</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Willemsz</a2a:PersonNamePatronym>
              <a2a:PersonNameLastName>Winckel</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:5d2e3816-e08f-c0b8-0118-4421c5677e94">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Lijsbeth</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Peene</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:445e40a9-bb61-f88d-6158-ba708b6ce81a">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maertie</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Willems</a2a:PersonNamePatronym>
              <a2a:PersonNameLastName>Bakelaers</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:e6c3c616-2bf5-c477-672a-acabda75b2f6">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Susanna</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Peene</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:f3ff19ef-36fa-d111-d460-d438074d0da6">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jan</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Peene</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1659</a2a:Year>
              <a2a:Month>3</a2a:Month>
              <a2a:Day>9</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:4dae77df-769a-b395-72cc-5f2f03e4c05d</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:2662174f-bf59-779e-374d-0a756ddf153c</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:5d2e3816-e08f-c0b8-0118-4421c5677e94</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:445e40a9-bb61-f88d-6158-ba708b6ce81a</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:e6c3c616-2bf5-c477-672a-acabda75b2f6</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:f3ff19ef-36fa-d111-d460-d438074d0da6</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1659-03-09</a2a:From>
              <a2a:To>1659-03-09</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1659</a2a:Year>
              <a2a:Month>3</a2a:Month>
              <a2a:Day>9</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 236, Periode: 1652-1659</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 13 augustus 1652 - 29 juni 1659.</a2a:Book>
              <a2a:RegistryNumber>236</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/0744f56e-8285-0284-56c2-a616ba84bf8c.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08afa40-efd0-dd80-3502-9207ac4d7628</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/0744f56e-8285-0284-56c2-a616ba84bf8c.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08afa40-efd0-dd80-3502-9207ac4d7628</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08afa40-efd0-dd80-3502-9207ac4d7628}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/236"&gt;Inventarisnummer 236 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08b37fd-2da2-0331-fb03-4265533250a3</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:54217156-d138-4348-42a3-ceb239a7757b">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Philip</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Bigge</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:7bdf3cdd-e021-9a9a-fee4-26d8039894e0">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Agnita</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Bigge</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:2a0608f5-0b72-3ef0-7d3a-d228af403225">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Henrich</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Stoehrl</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:02f78b94-e18d-9327-36fe-9113c7945b8a">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Johan</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Stoehrl</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1750</a2a:Year>
              <a2a:Month>3</a2a:Month>
              <a2a:Day>18</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
            <a2a:EventReligion>
              <a2a:ReligionLiteral>Ev.Luth.</a2a:ReligionLiteral>
            </a2a:EventReligion>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:54217156-d138-4348-42a3-ceb239a7757b</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:7bdf3cdd-e021-9a9a-fee4-26d8039894e0</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:2a0608f5-0b72-3ef0-7d3a-d228af403225</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:02f78b94-e18d-9327-36fe-9113c7945b8a</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1750-03-18</a2a:From>
              <a2a:To>1750-03-18</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1750</a2a:Year>
              <a2a:Month>3</a2a:Month>
              <a2a:Day>18</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen Lutherse Kerk, Deel: 280-282, Periode: 1613-1811</a2a:Collection>
              <a2a:Book>Dopen Lutherse Gemeente 1613 - 1811</a2a:Book>
              <a2a:RegistryNumber>280-282</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceLastChangeDate>2012-06-19</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08b37fd-2da2-0331-fb03-4265533250a3</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08b37fd-2da2-0331-fb03-4265533250a3}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>Huisdoop.  Hic infans ex impuro coitu est progenitus. Achternaam vader in origineel: Slohrsi. Gewijzigd door onderzoeker.
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/280-282"&gt;Inventarisnummer 280-282 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08b3b3a-b55b-2c71-3805-f4cfeb885211</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:fa260cce-4992-51a9-5db4-f1095437e44a">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Dingeman</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Hilburg</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:eebeb805-7eb8-0247-8c7e-57998cf049da">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jannetje</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Jans</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:e59c9de4-7507-27d2-24e2-3678283e5994">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Niesje</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Jans</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:0236f447-130c-12a7-c469-0252713cf82d">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jannetje</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:172078ab-f3ad-12d6-9133-daac6f94239f">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jan</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Barentse</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1739</a2a:Year>
              <a2a:Month>3</a2a:Month>
              <a2a:Day>15</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Noordwijk aan Zee</a2a:Place>
            </a2a:EventPlace>
            <a2a:EventReligion>
              <a2a:ReligionLiteral>R.K.</a2a:ReligionLiteral>
            </a2a:EventReligion>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:fa260cce-4992-51a9-5db4-f1095437e44a</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:eebeb805-7eb8-0247-8c7e-57998cf049da</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:e59c9de4-7507-27d2-24e2-3678283e5994</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:0236f447-130c-12a7-c469-0252713cf82d</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:172078ab-f3ad-12d6-9133-daac6f94239f</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Noordwijk</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1739-03-15</a2a:From>
              <a2a:To>1739-03-15</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1739</a2a:Year>
              <a2a:Month>3</a2a:Month>
              <a2a:Day>15</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>910</a2a:Archive>
              <a2a:Collection>Archiefnaam: DTB Noordwijk, Deel: 8, Periode: 1732-1811</a2a:Collection>
              <a2a:Book>Noordwijk, RK  Doop- en trouwboeken, 1732-1811. </a2a:Book>
              <a2a:Folio>116</a2a:Folio>
              <a2a:RegistryNumber>8</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/634feb76-0a27-eef8-5098-4d32b361e55d.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08b3b3a-b55b-2c71-3805-f4cfeb885211</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/634feb76-0a27-eef8-5098-4d32b361e55d.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2012-08-02</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08b3b3a-b55b-2c71-3805-f4cfeb885211</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08b3b3a-b55b-2c71-3805-f4cfeb885211}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>een van een tweeling
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/0910/inventarisnr/8"&gt;Inventarisnummer 8 van archiefnummer 910 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08b64d6-95a3-12b6-7526-6f0191c3881c</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:1c831c71-83e3-f6bd-811b-6d805de7c941">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Teunis</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Klaassen</a2a:PersonNamePatronym>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Haarlem</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:7cd9c6e9-862a-890a-a7cf-3f11307edddd">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Marijtje</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Sijbrants</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:830f74d4-5d93-c696-80d5-935d79c01f47">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Klaasje</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Hogendijk</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:bae80da1-07de-5b03-b15a-264572c594e6">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Pieter</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Dijster</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:0f3c6847-d66f-3ed3-6e15-461aa8862acc">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Kasper</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Dijster</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1742</a2a:Year>
              <a2a:Month>4</a2a:Month>
              <a2a:Day>26</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:1c831c71-83e3-f6bd-811b-6d805de7c941</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:7cd9c6e9-862a-890a-a7cf-3f11307edddd</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:830f74d4-5d93-c696-80d5-935d79c01f47</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:bae80da1-07de-5b03-b15a-264572c594e6</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:0f3c6847-d66f-3ed3-6e15-461aa8862acc</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1742-04-26</a2a:From>
              <a2a:To>1742-04-26</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1742</a2a:Year>
              <a2a:Month>4</a2a:Month>
              <a2a:Day>26</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 251, Periode: 1741-1754</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 2 mei 1741 - 1754.</a2a:Book>
              <a2a:RegistryNumber>251</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/5d7311fb-9f1e-1301-11c8-89b1ea354317.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08b64d6-95a3-12b6-7526-6f0191c3881c</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/5d7311fb-9f1e-1301-11c8-89b1ea354317.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08b64d6-95a3-12b6-7526-6f0191c3881c</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08b64d6-95a3-12b6-7526-6f0191c3881c}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/251"&gt;Inventarisnummer 251 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08b6abf-b76a-f143-f70a-15d043cf5e26</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:85ee7465-2e49-f53e-0209-b41563f1caf3">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Anthoine</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Chombaer</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:8e5d3b20-6bab-2608-1b36-8493feb3c7a4">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Mariene Anne</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Chombaer</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:c8425eac-6fff-56cd-ec30-d455939d8110">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Marie</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Lepacul</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:aa1f2c14-a54a-00e1-c125-926ce82ad7b9">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Marie</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Chombaer</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:02f82562-9d4c-0df8-5868-e3334caaf24d">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Philippes Anthoine</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Movy</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
            <a2a:BirthDate>
              <a2a:Year>1673</a2a:Year>
              <a2a:Month>5</a2a:Month>
              <a2a:Day>11</a2a:Day>
            </a2a:BirthDate>
          </a2a:Person>
          <a2a:Person pid="Person:5fb335f8-ebc3-6ecd-bb31-9f6fcf7e3831">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Philippes</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Movy</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1673</a2a:Year>
              <a2a:Month>5</a2a:Month>
              <a2a:Day>11</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:85ee7465-2e49-f53e-0209-b41563f1caf3</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:8e5d3b20-6bab-2608-1b36-8493feb3c7a4</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:c8425eac-6fff-56cd-ec30-d455939d8110</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:aa1f2c14-a54a-00e1-c125-926ce82ad7b9</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:02f82562-9d4c-0df8-5868-e3334caaf24d</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:5fb335f8-ebc3-6ecd-bb31-9f6fcf7e3831</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1673-05-14</a2a:From>
              <a2a:To>1673-05-14</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1673</a2a:Year>
              <a2a:Month>5</a2a:Month>
              <a2a:Day>14</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen Waalse Kerk, Deel: 274, Periode: 1670-1700</a2a:Collection>
              <a2a:Book>Dopen Vrouwekerk 1670 - 1695.</a2a:Book>
              <a2a:RegistryNumber>274</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/3ee2a64a-7a9c-280c-f73e-a421f19589fd.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08b6abf-b76a-f143-f70a-15d043cf5e26</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/3ee2a64a-7a9c-280c-f73e-a421f19589fd.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-09</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08b6abf-b76a-f143-f70a-15d043cf5e26</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08b6abf-b76a-f143-f70a-15d043cf5e26}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>moeder : Marie chombaer, veufve
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/274"&gt;Inventarisnummer 274 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08b6ead-d7d5-ee29-91cc-d34b058a2ff1</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:1beacf34-6c95-4d07-6ad5-933259f47027">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jannetje</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van der</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Steen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:fbaa19e1-69d0-0d1d-1f31-6475eeaa0f79">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Annetje</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Maes</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:5ecf54d8-0b9b-e351-1002-76004e5c8fba">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Willem</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van der</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Steen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:cca35c8c-3f71-6651-e081-34fbeb9895e2">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Hendrik</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van der</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Steen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1689</a2a:Year>
              <a2a:Month>2</a2a:Month>
              <a2a:Day>20</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:1beacf34-6c95-4d07-6ad5-933259f47027</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:fbaa19e1-69d0-0d1d-1f31-6475eeaa0f79</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:5ecf54d8-0b9b-e351-1002-76004e5c8fba</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:cca35c8c-3f71-6651-e081-34fbeb9895e2</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1689-02-20</a2a:From>
              <a2a:To>1689-02-20</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1689</a2a:Year>
              <a2a:Month>2</a2a:Month>
              <a2a:Day>20</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Marekerk, Deel: 260, Periode: 1684-1700</a2a:Collection>
              <a2a:Book>Dopen Nieuwe- of Marekerk 3 december 1684 -  1700.</a2a:Book>
              <a2a:RegistryNumber>260</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/0d5be2f2-9022-e7c5-1584-7a090270a9f0.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08b6ead-d7d5-ee29-91cc-d34b058a2ff1</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/0d5be2f2-9022-e7c5-1584-7a090270a9f0.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2014-05-03</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08b6ead-d7d5-ee29-91cc-d34b058a2ff1</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08b6ead-d7d5-ee29-91cc-d34b058a2ff1}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/260"&gt;Inventarisnummer 260 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08b8202-dbb7-f1c6-8324-aea4a0a32e65</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:8e83708d-a507-1c99-5fda-667e6e28c716">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Herman</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Stael</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:fd7f8798-0762-df90-3cd2-35404c415f82">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Alida</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Rijn</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:743ab084-f1fe-c150-7f32-ccba4d39b143">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Marytje</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Schenk</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:653e7bf9-09c7-26e4-af17-9af3ca811183">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Cornelis Petrus</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Oosten</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:545584f4-c456-14b0-d1a3-8a985550f7d3">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jan</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Oosten</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1726</a2a:Year>
              <a2a:Month>8</a2a:Month>
              <a2a:Day>1</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:8e83708d-a507-1c99-5fda-667e6e28c716</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:fd7f8798-0762-df90-3cd2-35404c415f82</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:743ab084-f1fe-c150-7f32-ccba4d39b143</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:653e7bf9-09c7-26e4-af17-9af3ca811183</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:545584f4-c456-14b0-d1a3-8a985550f7d3</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1726-08-01</a2a:From>
              <a2a:To>1726-08-01</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1726</a2a:Year>
              <a2a:Month>8</a2a:Month>
              <a2a:Day>1</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: DTB, Deel: 308, Periode: 1680-1810</a2a:Collection>
              <a2a:Book>Dopen en Trouwen Oud-Katholieke gemeente Doopboek, 1680, 1694 - 1810.</a2a:Book>
              <a2a:RegistryNumber>308</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/00287b2a-6802-24cd-08ad-b9f33035698b.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08b8202-dbb7-f1c6-8324-aea4a0a32e65</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/00287b2a-6802-24cd-08ad-b9f33035698b.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2013-09-04</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08b8202-dbb7-f1c6-8324-aea4a0a32e65</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08b8202-dbb7-f1c6-8324-aea4a0a32e65}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/308"&gt;Inventarisnummer 308 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08bb4c6-979c-1349-832f-9ff10dc14357</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:5e6fdbd8-4a9c-5481-db4d-86103fe9e0de">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Daniel</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Janz</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:9be1b1ab-8914-a1bc-1ad7-846cc5686f4d">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maria</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Daniels</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:7b30353d-a7f3-fca9-122c-ae7725700f86">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jannetie</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Abrahams</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:b632a1f9-04c2-c2da-cef2-84bdaf070cca">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Pieter</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:72e83596-1b9d-9ca1-c24b-4973e8b70f28">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Abraham</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Janz</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1708</a2a:Year>
              <a2a:Month>9</a2a:Month>
              <a2a:Day>13</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:5e6fdbd8-4a9c-5481-db4d-86103fe9e0de</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:9be1b1ab-8914-a1bc-1ad7-846cc5686f4d</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:7b30353d-a7f3-fca9-122c-ae7725700f86</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:b632a1f9-04c2-c2da-cef2-84bdaf070cca</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:72e83596-1b9d-9ca1-c24b-4973e8b70f28</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1708-09-13</a2a:From>
              <a2a:To>1708-09-13</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1708</a2a:Year>
              <a2a:Month>9</a2a:Month>
              <a2a:Day>13</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 246, Periode: 1705-1710</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 10 oktober 1705 - 1710.</a2a:Book>
              <a2a:RegistryNumber>246</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/ac13bdf3-5268-09e2-8258-52d5f489c221.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08bb4c6-979c-1349-832f-9ff10dc14357</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/ac13bdf3-5268-09e2-8258-52d5f489c221.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08bb4c6-979c-1349-832f-9ff10dc14357</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08bb4c6-979c-1349-832f-9ff10dc14357}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/246"&gt;Inventarisnummer 246 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08c7b27-6f45-69a1-6b14-d2b67a1695c1</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:b448c178-9247-b11e-3059-ab6a61133fde">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Lourens</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Couenbergh</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:1d195ec7-5048-7f16-39f3-cb866adbf2a8">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Lijsbeth</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Leliveld</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:975ecac2-688a-51a0-f6e1-c697ae4a0a81">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Anna</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Couenbergh</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:729a1394-0352-8706-f2cf-977e58efe0f2">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Nicolaas</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Wijtingh</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:724dc1d7-2805-eb70-4068-c8484a2b9722">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Pieter</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Wijtingh</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1714</a2a:Year>
              <a2a:Month>12</a2a:Month>
              <a2a:Day>6</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:b448c178-9247-b11e-3059-ab6a61133fde</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:1d195ec7-5048-7f16-39f3-cb866adbf2a8</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:975ecac2-688a-51a0-f6e1-c697ae4a0a81</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:729a1394-0352-8706-f2cf-977e58efe0f2</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:724dc1d7-2805-eb70-4068-c8484a2b9722</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1714-12-06</a2a:From>
              <a2a:To>1714-12-06</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1714</a2a:Year>
              <a2a:Month>12</a2a:Month>
              <a2a:Day>6</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 247, Periode: 1711-1718</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 1711 - 29 september 1718.</a2a:Book>
              <a2a:RegistryNumber>247</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/bd058f84-6519-e265-6dd7-7187cedf82d7.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08c7b27-6f45-69a1-6b14-d2b67a1695c1</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/bd058f84-6519-e265-6dd7-7187cedf82d7.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08c7b27-6f45-69a1-6b14-d2b67a1695c1</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08c7b27-6f45-69a1-6b14-d2b67a1695c1}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/247"&gt;Inventarisnummer 247 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08c9f1c-194a-f256-bea5-c5912f2f76c3</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:6339fab8-b6a8-71f3-55fb-6f54ac30e429">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jacob</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>du</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Saar</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:315ccead-8cd3-3109-5d01-b18d0b2d0d2b">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Anna</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Just</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:d1932990-f4b5-6926-b0e3-4c3eff44ebbd">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maria</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Brugge</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:0b5a0117-ec70-e598-aaac-3b5cabdb788d">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jacobus</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Just</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:a474bf7b-eee5-4905-3019-fd47a7bb8572">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Isaak</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Just</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1688</a2a:Year>
              <a2a:Month>12</a2a:Month>
              <a2a:Day>22</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:6339fab8-b6a8-71f3-55fb-6f54ac30e429</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:315ccead-8cd3-3109-5d01-b18d0b2d0d2b</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:d1932990-f4b5-6926-b0e3-4c3eff44ebbd</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:0b5a0117-ec70-e598-aaac-3b5cabdb788d</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:a474bf7b-eee5-4905-3019-fd47a7bb8572</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1688-12-22</a2a:From>
              <a2a:To>1688-12-22</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1688</a2a:Year>
              <a2a:Month>12</a2a:Month>
              <a2a:Day>22</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 242, Periode: 1688-1691</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 1688 - 15 november 1691.</a2a:Book>
              <a2a:RegistryNumber>242</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/fc002b12-3b84-bd2f-11de-ef1fc62d3d8b.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08c9f1c-194a-f256-bea5-c5912f2f76c3</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/fc002b12-3b84-bd2f-11de-ef1fc62d3d8b.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08c9f1c-194a-f256-bea5-c5912f2f76c3</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08c9f1c-194a-f256-bea5-c5912f2f76c3}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/242"&gt;Inventarisnummer 242 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08caeac-0fc6-8d09-82b9-fc2c9e6ad70c</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:551927f5-d91a-00d6-04df-10d8e2ac996f">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Adam</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Ferri</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:4f347f4f-8124-f016-d219-4785b7a2d4cd">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Elsje</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Wijnbeek</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:08446fc4-7deb-8657-93d2-385bc8e8fa13">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Magdalena</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Ferri</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:c42f50f3-9154-b281-8bb1-e2de6dcd2022">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Elias</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Kerkhoven</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:b418ecc4-3f41-f4df-6ca6-8cd43efc7183">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Gabriel</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Kerkhoven</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1777</a2a:Year>
              <a2a:Month>7</a2a:Month>
              <a2a:Day>6</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:551927f5-d91a-00d6-04df-10d8e2ac996f</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:4f347f4f-8124-f016-d219-4785b7a2d4cd</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:08446fc4-7deb-8657-93d2-385bc8e8fa13</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:c42f50f3-9154-b281-8bb1-e2de6dcd2022</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:b418ecc4-3f41-f4df-6ca6-8cd43efc7183</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1777-07-06</a2a:From>
              <a2a:To>1777-07-06</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1777</a2a:Year>
              <a2a:Month>7</a2a:Month>
              <a2a:Day>6</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 253, Periode: 1767-1780</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 2 juli 1767 - 28 mei 1780.</a2a:Book>
              <a2a:RegistryNumber>253</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/0e3cdcc7-e6b9-3ae5-bbe0-c7368e472be1.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08caeac-0fc6-8d09-82b9-fc2c9e6ad70c</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/0e3cdcc7-e6b9-3ae5-bbe0-c7368e472be1.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08caeac-0fc6-8d09-82b9-fc2c9e6ad70c</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08caeac-0fc6-8d09-82b9-fc2c9e6ad70c}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/253"&gt;Inventarisnummer 253 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08d913f-3a1d-64c0-5c2c-9ff3d3435e5f</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:18b52a0a-4827-8add-f50e-aa9b6b8587fe">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jacob</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Rosé</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:fae462fd-763c-4ced-8977-2c7419fe4215">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Lijsbeth</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Arsetijn</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:8f082db9-da11-4739-45f7-4164dd29258c">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Hester</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Arsetijn</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:22338ca2-ab0e-80bf-8094-240c5d78d252">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Johannes</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van der</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Steen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:f7b29ae1-37f9-368f-cb1c-92b756657648">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Klaas</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van der</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Steen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1701</a2a:Year>
              <a2a:Month>11</a2a:Month>
              <a2a:Day>23</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:18b52a0a-4827-8add-f50e-aa9b6b8587fe</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:fae462fd-763c-4ced-8977-2c7419fe4215</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:8f082db9-da11-4739-45f7-4164dd29258c</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:22338ca2-ab0e-80bf-8094-240c5d78d252</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:f7b29ae1-37f9-368f-cb1c-92b756657648</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1701-11-23</a2a:From>
              <a2a:To>1701-11-23</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1701</a2a:Year>
              <a2a:Month>11</a2a:Month>
              <a2a:Day>23</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Marekerk, Deel: 261, Periode: 1701-1713</a2a:Collection>
              <a2a:Book>Dopen Nieuwe- of Marekerk 1701 - 1713.</a2a:Book>
              <a2a:RegistryNumber>261</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/fa96c4e4-027f-a892-07be-a2bb9592a967.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08d913f-3a1d-64c0-5c2c-9ff3d3435e5f</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/fa96c4e4-027f-a892-07be-a2bb9592a967.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2013-07-28</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08d913f-3a1d-64c0-5c2c-9ff3d3435e5f</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08d913f-3a1d-64c0-5c2c-9ff3d3435e5f}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/261"&gt;Inventarisnummer 261 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08da47d-830b-b03e-8a7c-3fc6efcf30c0</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:1ddb9bed-8fc5-501a-6996-3d1a1250f1e1">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Pierre</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Billet</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:66f79c94-6695-809f-9702-a3473eebd505">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Pierre</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Louber</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:780822ec-de28-7db6-bce0-cab83b1e5624">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Marguerite</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Billet</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:292e4ac8-f696-0b8c-ebac-24960458cc66">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Marguerite</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Elhout</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:6dace4a9-95ad-e5ce-043b-ac51031e7832">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Esther</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Gravy</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:af587550-8e32-3f2e-7333-0999cf85059a">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Marie</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Billet</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:110fa78b-3c0f-586a-0724-4aeab02176df">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jean</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Billet</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1657</a2a:Year>
              <a2a:Month>3</a2a:Month>
              <a2a:Day>4</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:1ddb9bed-8fc5-501a-6996-3d1a1250f1e1</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:66f79c94-6695-809f-9702-a3473eebd505</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:780822ec-de28-7db6-bce0-cab83b1e5624</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:292e4ac8-f696-0b8c-ebac-24960458cc66</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:6dace4a9-95ad-e5ce-043b-ac51031e7832</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:af587550-8e32-3f2e-7333-0999cf85059a</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:110fa78b-3c0f-586a-0724-4aeab02176df</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1657-03-04</a2a:From>
              <a2a:To>1657-03-04</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1657</a2a:Year>
              <a2a:Month>3</a2a:Month>
              <a2a:Day>4</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen Waalse Kerk, Deel: 273, Periode: 1655-1669</a2a:Collection>
              <a2a:Book>Dopen Vrouwekerk 2 mei 1655 - 1669.</a2a:Book>
              <a2a:RegistryNumber>273</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/946ede05-9193-5356-1c95-10f40521d3f5.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08da47d-830b-b03e-8a7c-3fc6efcf30c0</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/946ede05-9193-5356-1c95-10f40521d3f5.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2012-04-23</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08da47d-830b-b03e-8a7c-3fc6efcf30c0</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08da47d-830b-b03e-8a7c-3fc6efcf30c0}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/273"&gt;Inventarisnummer 273 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08dec06-c55b-2d28-2ec9-d5b5fcffecaa</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:fc946a90-eaca-f35c-9973-2b392f7c4fd8">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maria</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Bolte</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:1e00f64b-e48f-3709-0990-64891a22cdac">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Sara</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Willemsz</a2a:PersonNamePatronym>
              <a2a:PersonNamePrefixLastName>van der</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Berg</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:c735de5f-e4c5-b7c4-4a9d-117ce1537dc8">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Grietje</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:526930fc-4464-e9ba-e4fe-ed2f30308772">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jan</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Hendricksz</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1699</a2a:Year>
              <a2a:Month>2</a2a:Month>
              <a2a:Day>1</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:fc946a90-eaca-f35c-9973-2b392f7c4fd8</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:1e00f64b-e48f-3709-0990-64891a22cdac</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:c735de5f-e4c5-b7c4-4a9d-117ce1537dc8</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:526930fc-4464-e9ba-e4fe-ed2f30308772</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1699-02-01</a2a:From>
              <a2a:To>1699-02-01</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1699</a2a:Year>
              <a2a:Month>2</a2a:Month>
              <a2a:Day>1</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 244, Periode: 1696-1700</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 26 april 1696 - 1700. </a2a:Book>
              <a2a:RegistryNumber>244</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/3adc286e-dde5-505b-62d7-3e7938ac8938.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08dec06-c55b-2d28-2ec9-d5b5fcffecaa</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/3adc286e-dde5-505b-62d7-3e7938ac8938.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08dec06-c55b-2d28-2ec9-d5b5fcffecaa</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08dec06-c55b-2d28-2ec9-d5b5fcffecaa}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/244"&gt;Inventarisnummer 244 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08e0683-2b1f-a274-e291-2dfd8a58a3fc</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:3b10953f-f93a-7194-60e5-af61380b0dd5">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jan</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Jansz</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:fc1bc321-f1b9-9142-d607-d55318c67cf7">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jannitje</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Jans</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:5f11ce9d-deea-9a7a-4b96-0f13246cc7fc">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Neeltge</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Maertens</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:36217d07-2630-8448-c444-c54e5c3350d9">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Goutje</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:e9bea0c6-40de-1df6-f91d-06a03931d17b">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jan</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Claesz</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1653</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>9</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:3b10953f-f93a-7194-60e5-af61380b0dd5</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:fc1bc321-f1b9-9142-d607-d55318c67cf7</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:5f11ce9d-deea-9a7a-4b96-0f13246cc7fc</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:36217d07-2630-8448-c444-c54e5c3350d9</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:e9bea0c6-40de-1df6-f91d-06a03931d17b</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1653-01-09</a2a:From>
              <a2a:To>1653-01-09</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1653</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>9</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 236, Periode: 1652-1659</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 13 augustus 1652 - 29 juni 1659.</a2a:Book>
              <a2a:RegistryNumber>236</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/7f825640-b112-2a0f-474f-0ccbaf721f34.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08e0683-2b1f-a274-e291-2dfd8a58a3fc</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/7f825640-b112-2a0f-474f-0ccbaf721f34.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08e0683-2b1f-a274-e291-2dfd8a58a3fc</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08e0683-2b1f-a274-e291-2dfd8a58a3fc}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/236"&gt;Inventarisnummer 236 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08e8171-f379-ec30-f1f9-acf2b4d4a5a2</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:f7ffe1f0-0c37-c7c5-b829-4e1989a80f2f">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jan</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Cennipé</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:9421a0c1-726f-291f-3dfc-7c555df9fa3e">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Severijn</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Bonner</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:8c17108f-b6d7-8b50-1a76-972e4d61692f">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maria Clarisse</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:32bb7aba-1891-916e-59c5-acd76e93f673">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jeanne Bernarde</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:4f3dc3c4-e943-8029-a56b-2839a4c54b9f">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jean</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>le</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Febvre</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:606ca32b-32b0-843b-4be8-272c77f831b4">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jacques</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>le</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Febvre</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1637</a2a:Year>
              <a2a:Month>5</a2a:Month>
              <a2a:Day>31</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:f7ffe1f0-0c37-c7c5-b829-4e1989a80f2f</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:9421a0c1-726f-291f-3dfc-7c555df9fa3e</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:8c17108f-b6d7-8b50-1a76-972e4d61692f</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:32bb7aba-1891-916e-59c5-acd76e93f673</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:4f3dc3c4-e943-8029-a56b-2839a4c54b9f</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:606ca32b-32b0-843b-4be8-272c77f831b4</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1637-05-31</a2a:From>
              <a2a:To>1637-05-31</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1637</a2a:Year>
              <a2a:Month>5</a2a:Month>
              <a2a:Day>31</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen Waalse Kerk, Deel: 271, Periode: 1627-1646</a2a:Collection>
              <a2a:Book>Dopen Vrouwekerk 1 augustus 1627 - 1646.</a2a:Book>
              <a2a:RegistryNumber>271</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/4b69181b-c127-70b8-6602-d197279f3733.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08e8171-f379-ec30-f1f9-acf2b4d4a5a2</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/4b69181b-c127-70b8-6602-d197279f3733.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2012-04-23</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08e8171-f379-ec30-f1f9-acf2b4d4a5a2</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08e8171-f379-ec30-f1f9-acf2b4d4a5a2}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/271"&gt;Inventarisnummer 271 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08e8ac9-00ba-cb95-8a94-df5695bccd19</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:345753c5-be20-1253-a52b-3315f75adfa3">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>J.G.</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van der</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Bel</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:a708a690-e57c-4aef-4c38-ad63569b6dfc">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maria</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van der</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Bel</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:3dd84bbd-5c59-5907-6b8c-53072689d5e9">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Cornelia Hester</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van der</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Bel</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:15e8ad1b-6a5f-de70-7a6b-e07712b0ef4a">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jan</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Schravendijk</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:874e4b55-76b5-031d-b496-c2ddbfcdd3b6">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Johannes</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Schravendijk</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1771</a2a:Year>
              <a2a:Month>12</a2a:Month>
              <a2a:Day>8</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Rijnsburg</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:345753c5-be20-1253-a52b-3315f75adfa3</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:a708a690-e57c-4aef-4c38-ad63569b6dfc</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:3dd84bbd-5c59-5907-6b8c-53072689d5e9</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:15e8ad1b-6a5f-de70-7a6b-e07712b0ef4a</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:874e4b55-76b5-031d-b496-c2ddbfcdd3b6</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Rijnsburg</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1771-12-08</a2a:From>
              <a2a:To>1771-12-08</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1771</a2a:Year>
              <a2a:Month>12</a2a:Month>
              <a2a:Day>8</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>700</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH, Deel: 1214, Periode: 1713-1787</a2a:Collection>
              <a2a:Book>Doopboeken NH 1713- 1787.</a2a:Book>
              <a2a:Folio>40</a2a:Folio>
              <a2a:RegistryNumber>1214</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/ddac36e7-8021-788f-ee6e-40065a85d50f.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08e8ac9-00ba-cb95-8a94-df5695bccd19</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/ddac36e7-8021-788f-ee6e-40065a85d50f.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2014-01-14</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08e8ac9-00ba-cb95-8a94-df5695bccd19</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08e8ac9-00ba-cb95-8a94-df5695bccd19}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>Getuige 1 is dominee. Bij de registratie is bij hem toegevoegd S.S. Min. Candid.
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/0700/inventarisnr/1214"&gt;Inventarisnummer 1214 van archiefnummer 700 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08ed384-fdd0-dd15-bade-bff7d5f871d6</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:1423c6e2-bc71-2bf1-2ac7-456d1a0dc823">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Marijtie</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van den</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Berg</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:c8d5b330-511a-59f2-567b-359bf3d1313e">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Dina</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van den</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Berg</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:2f8a37a2-3d89-519f-7000-c6727fd01bd2">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Geertruij</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Bouman</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:b754e060-e93b-93c0-c241-4768cbaacd7e">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Kasper</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Bouman</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1736</a2a:Year>
              <a2a:Month>5</a2a:Month>
              <a2a:Day>21</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:1423c6e2-bc71-2bf1-2ac7-456d1a0dc823</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:c8d5b330-511a-59f2-567b-359bf3d1313e</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:2f8a37a2-3d89-519f-7000-c6727fd01bd2</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:b754e060-e93b-93c0-c241-4768cbaacd7e</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1736-05-21</a2a:From>
              <a2a:To>1736-05-21</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1736</a2a:Year>
              <a2a:Month>5</a2a:Month>
              <a2a:Day>21</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 250, Periode: 1733-1741</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 3 mei 1733 - 30 april 1741.</a2a:Book>
              <a2a:RegistryNumber>250</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/1898354b-6eaf-9825-466b-5eaa5cdd99a4.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08ed384-fdd0-dd15-bade-bff7d5f871d6</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/1898354b-6eaf-9825-466b-5eaa5cdd99a4.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08ed384-fdd0-dd15-bade-bff7d5f871d6</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08ed384-fdd0-dd15-bade-bff7d5f871d6}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/250"&gt;Inventarisnummer 250 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08f256a-95a3-f3ad-0336-6ccf24cc48be</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:441f3acb-061e-669a-2dec-acb8548a4194">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Philippe</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Pickavé</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:644798b5-745d-c90b-0bbb-16b6727726cc">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Miché</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Carlier</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:756ff809-6c67-ba1b-8e69-dc2fc345dc46">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Francoise</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Carlier</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:88602498-9649-2240-bc88-d2a9dd554f9d">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Marie</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Six</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:2620d56a-c257-cc63-fe45-eb1e1c261dcc">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Judith</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>le</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Roij</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:b4561899-ee0a-708f-e85e-ef900ca014c9">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Francois</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>le</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Roij</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1648</a2a:Year>
              <a2a:Month>2</a2a:Month>
              <a2a:Day>23</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:441f3acb-061e-669a-2dec-acb8548a4194</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:644798b5-745d-c90b-0bbb-16b6727726cc</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:756ff809-6c67-ba1b-8e69-dc2fc345dc46</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:88602498-9649-2240-bc88-d2a9dd554f9d</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:2620d56a-c257-cc63-fe45-eb1e1c261dcc</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:b4561899-ee0a-708f-e85e-ef900ca014c9</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1648-02-23</a2a:From>
              <a2a:To>1648-02-23</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1648</a2a:Year>
              <a2a:Month>2</a2a:Month>
              <a2a:Day>23</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen Waalse Kerk, Deel: 272, Periode: 1647-1655</a2a:Collection>
              <a2a:Book>Dopen Vrouwekerk 1647 - 28 april 1655.</a2a:Book>
              <a2a:RegistryNumber>272</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/c80aded4-7c5f-5349-f554-0d287b114928.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08f256a-95a3-f3ad-0336-6ccf24cc48be</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/c80aded4-7c5f-5349-f554-0d287b114928.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2013-10-15</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08f256a-95a3-f3ad-0336-6ccf24cc48be</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08f256a-95a3-f3ad-0336-6ccf24cc48be}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/272"&gt;Inventarisnummer 272 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08f411f-c9b7-7168-f0c8-3c3a78025d63</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:37b381c1-47b4-7d7b-d3d4-03d9f8cdb570">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jannetie</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Poortman</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:95946630-30e2-55a6-f6a2-0f104a86f1a0">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Willem</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Poortman</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1676</a2a:Year>
              <a2a:Month>6</a2a:Month>
              <a2a:Day>28</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:37b381c1-47b4-7d7b-d3d4-03d9f8cdb570</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:95946630-30e2-55a6-f6a2-0f104a86f1a0</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1676-06-28</a2a:From>
              <a2a:To>1676-06-28</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1676</a2a:Year>
              <a2a:Month>6</a2a:Month>
              <a2a:Day>28</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Remonstrants Dopen (1663-1930), Deel: 284, Periode: 1663-1811</a2a:Collection>
              <a2a:Book>Dopen Remonstrantsche Gemeenten Doopboek, 1663 - 1811.</a2a:Book>
              <a2a:RegistryNumber>284</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/63ee9cbb-8dac-4ab4-327a-4d61a3dcfca8.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08f411f-c9b7-7168-f0c8-3c3a78025d63</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/63ee9cbb-8dac-4ab4-327a-4d61a3dcfca8.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2012-07-24</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08f411f-c9b7-7168-f0c8-3c3a78025d63</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08f411f-c9b7-7168-f0c8-3c3a78025d63}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/284"&gt;Inventarisnummer 284 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08fdc41-a609-5446-e357-34bdd78a7074</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:8d91a765-1b1c-e32d-0ee6-6f087171135d">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jacob</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Huyser</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:e72cbb95-bf16-d20a-5924-a5b2e340213c">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Catharina</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Sendik</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:23890ab9-b445-dc4d-bd66-fb54f80d506a">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Cornelia</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Hooftman</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:c150067c-2c9d-81b0-cab5-7af31a28c9fb">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jacobus</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Huyser</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:7f06ce95-ec7d-2174-6a4b-c83668637a2d">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jacobus</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Huyser</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1712</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>7</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
            <a2a:EventReligion>
              <a2a:ReligionLiteral>Ev.Luth.</a2a:ReligionLiteral>
            </a2a:EventReligion>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:8d91a765-1b1c-e32d-0ee6-6f087171135d</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:e72cbb95-bf16-d20a-5924-a5b2e340213c</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:23890ab9-b445-dc4d-bd66-fb54f80d506a</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:c150067c-2c9d-81b0-cab5-7af31a28c9fb</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:7f06ce95-ec7d-2174-6a4b-c83668637a2d</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1712-01-07</a2a:From>
              <a2a:To>1712-01-07</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1712</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>7</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen Lutherse Kerk, Deel: 280-282, Periode: 1613-1811</a2a:Collection>
              <a2a:Book>Dopen Lutherse Gemeente 1613 - 1811</a2a:Book>
              <a2a:RegistryNumber>280-282</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceLastChangeDate>2012-06-19</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08fdc41-a609-5446-e357-34bdd78a7074</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08fdc41-a609-5446-e357-34bdd78a7074}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/280-282"&gt;Inventarisnummer 280-282 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08fde73-a016-bea6-d8f9-82641f3e27de</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:72652493-df13-fa2e-3da9-53e4d9775173">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maria Clasina</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Seebel</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:bb9db73d-6c94-070b-856f-6a7d38ed7e46">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>David</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Holswilders</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:982205be-afea-cb93-153e-36735473d38b">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Lucretia</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Leerse</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:40991341-ed2c-b414-2536-b9ce91b915c8">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>David</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Holswilders</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:0ae32383-23d7-d258-64aa-c4bd8ebb0603">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Bastiaan</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Holswilders</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1742</a2a:Year>
              <a2a:Month>9</a2a:Month>
              <a2a:Day>2</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:72652493-df13-fa2e-3da9-53e4d9775173</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:bb9db73d-6c94-070b-856f-6a7d38ed7e46</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:982205be-afea-cb93-153e-36735473d38b</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:40991341-ed2c-b414-2536-b9ce91b915c8</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:0ae32383-23d7-d258-64aa-c4bd8ebb0603</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1742-09-02</a2a:From>
              <a2a:To>1742-09-02</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1742</a2a:Year>
              <a2a:Month>9</a2a:Month>
              <a2a:Day>2</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 251, Periode: 1741-1754</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 2 mei 1741 - 1754.</a2a:Book>
              <a2a:RegistryNumber>251</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/b6ae3ed0-25ca-6b7c-f757-6aa142e09b6d.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08fde73-a016-bea6-d8f9-82641f3e27de</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/b6ae3ed0-25ca-6b7c-f757-6aa142e09b6d.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08fde73-a016-bea6-d8f9-82641f3e27de</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08fde73-a016-bea6-d8f9-82641f3e27de}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/251"&gt;Inventarisnummer 251 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b08ff2fa-e4b1-67ab-814f-0a8630ee88d0</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:84317854-c563-aed8-c20a-1c2735157ab1">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Willem</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Egmond</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:002875cf-3a63-56bf-4161-ac4ca10a208f">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Katharina</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Paauw</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:533c3505-2f89-64d6-eeed-64eeb346ba0a">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Willem</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Egmond</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
            <a2a:BirthDate>
              <a2a:Year>1781</a2a:Year>
              <a2a:Month>4</a2a:Month>
              <a2a:Day>29</a2a:Day>
            </a2a:BirthDate>
          </a2a:Person>
          <a2a:Person pid="Person:04cf8899-3fb4-23dd-c9d4-c19b12030ba8">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Gerret</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Egmond</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1781</a2a:Year>
              <a2a:Month>4</a2a:Month>
              <a2a:Day>29</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Rijnsburg</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:84317854-c563-aed8-c20a-1c2735157ab1</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:002875cf-3a63-56bf-4161-ac4ca10a208f</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:533c3505-2f89-64d6-eeed-64eeb346ba0a</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:04cf8899-3fb4-23dd-c9d4-c19b12030ba8</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Rijnsburg</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1781-05-06</a2a:From>
              <a2a:To>1781-05-06</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1781</a2a:Year>
              <a2a:Month>5</a2a:Month>
              <a2a:Day>6</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>700</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH, Deel: 1213, Periode: 1675-1787</a2a:Collection>
              <a2a:Book>Doopboeken NH 1675 - 1787.</a2a:Book>
              <a2a:Folio>146</a2a:Folio>
              <a2a:RegistryNumber>1213</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/b33d2e7d-41c4-be9a-2f22-a44e9018e924.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08ff2fa-e4b1-67ab-814f-0a8630ee88d0</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/b33d2e7d-41c4-be9a-2f22-a44e9018e924.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2012-10-25</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b08ff2fa-e4b1-67ab-814f-0a8630ee88d0</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b08ff2fa-e4b1-67ab-814f-0a8630ee88d0}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/0700/inventarisnr/1213"&gt;Inventarisnummer 1213 van archiefnummer 700 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0900c96-f438-39a7-5e36-91080ea2f97c</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:6b840893-af1a-6d20-232b-29ad1f9c6aef">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jan</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Oosten</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:7f14cc7f-8794-c3b4-5aa1-468b37483844">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Sara</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Kerkhoven</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:d301b330-9c37-303d-025a-c3d9f0d42e89">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Anna</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Oostende</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:4d35c02a-6569-c7c6-03c0-f0a6477f6776">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Rijnier</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Broekkerke</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:088ea14c-8877-eda0-20ad-76b5cbb1e5d6">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maartje</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Broekkerke</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1756</a2a:Year>
              <a2a:Month>6</a2a:Month>
              <a2a:Day>10</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:6b840893-af1a-6d20-232b-29ad1f9c6aef</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:7f14cc7f-8794-c3b4-5aa1-468b37483844</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:d301b330-9c37-303d-025a-c3d9f0d42e89</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:4d35c02a-6569-c7c6-03c0-f0a6477f6776</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:088ea14c-8877-eda0-20ad-76b5cbb1e5d6</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1756-06-10</a2a:From>
              <a2a:To>1756-06-10</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1756</a2a:Year>
              <a2a:Month>6</a2a:Month>
              <a2a:Day>10</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 252, Periode: 1755-1767</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 1755 - 28 juni 1767.</a2a:Book>
              <a2a:RegistryNumber>252</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/e1a47770-0d37-4472-773f-852c2e13a477.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0900c96-f438-39a7-5e36-91080ea2f97c</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/e1a47770-0d37-4472-773f-852c2e13a477.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-09</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0900c96-f438-39a7-5e36-91080ea2f97c</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0900c96-f438-39a7-5e36-91080ea2f97c}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/252"&gt;Inventarisnummer 252 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0901530-1074-1cce-2653-2a33553451e1</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:e2e25c1d-3420-90fa-8314-ef6d00307ffa">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Clement</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Vos</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:25204b53-8a44-9350-9b01-499cf7407c7e">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Margarita</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>France</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:6c0c55b8-4d91-09ac-823c-af54e4b25740">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Cara</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Jans</a2a:PersonNamePatronym>
              <a2a:PersonNameLastName>Bliez</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:da49fc5f-a6d1-3a19-3886-90978fc8f822">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Johannes</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>du</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Wijn</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:34cc7cac-b89c-cdd4-6a4e-7786133feb47">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Martinus</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Franc</a2a:PersonNamePatronym>
              <a2a:PersonNamePrefixLastName>du</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Wijn</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1695</a2a:Year>
              <a2a:Month>7</a2a:Month>
              <a2a:Day>17</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:e2e25c1d-3420-90fa-8314-ef6d00307ffa</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:25204b53-8a44-9350-9b01-499cf7407c7e</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:6c0c55b8-4d91-09ac-823c-af54e4b25740</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:da49fc5f-a6d1-3a19-3886-90978fc8f822</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:34cc7cac-b89c-cdd4-6a4e-7786133feb47</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1695-07-17</a2a:From>
              <a2a:To>1695-07-17</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1695</a2a:Year>
              <a2a:Month>7</a2a:Month>
              <a2a:Day>17</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Doopboek RK Utrechtse Veer, Deel: 302, Periode: 1646-1788</a2a:Collection>
              <a2a:Book>Dopen RK gemeente - Kerk aan de Utrechtsche Veer 1646 - 1788.</a2a:Book>
              <a2a:RegistryNumber>302</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/0ff2646b-1abf-dff4-6c38-8a9da0105db4.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0901530-1074-1cce-2653-2a33553451e1</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/0ff2646b-1abf-dff4-6c38-8a9da0105db4.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2013-08-30</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0901530-1074-1cce-2653-2a33553451e1</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0901530-1074-1cce-2653-2a33553451e1}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>Volgens de inschrijving wordt het kind Franciscus genoemd.
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/302"&gt;Inventarisnummer 302 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b09037f6-4437-8d0b-9927-f4048ae2189b</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:2650c128-be7b-88c5-440a-3608604d152b">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Heindrik</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Coppijn</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:9b4b5f63-e4c0-28d9-f4ca-1acdc7b82aa3">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jannetje</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Hillegerde</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:5b7b154f-6e8e-dca7-02ab-479ba1905725">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Anthonij</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Crama</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:175f927f-e5f3-b583-6c11-a2e085bbf782">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Lijsbeth</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Crama</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:1b57ba27-e8a7-15e8-b5b1-4f6b77a03523">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maria</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Krama</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:9490e5ad-9c8e-f277-f557-e859d32274bd">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jannetje</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Coppijn</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:b9dbd847-5d7b-f995-6351-9a1bec786c54">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Matthijs</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Coppijn</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1686</a2a:Year>
              <a2a:Month>3</a2a:Month>
              <a2a:Day>28</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:2650c128-be7b-88c5-440a-3608604d152b</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:9b4b5f63-e4c0-28d9-f4ca-1acdc7b82aa3</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:5b7b154f-6e8e-dca7-02ab-479ba1905725</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:175f927f-e5f3-b583-6c11-a2e085bbf782</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:1b57ba27-e8a7-15e8-b5b1-4f6b77a03523</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:9490e5ad-9c8e-f277-f557-e859d32274bd</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:b9dbd847-5d7b-f995-6351-9a1bec786c54</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1686-03-28</a2a:From>
              <a2a:To>1686-03-28</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1686</a2a:Year>
              <a2a:Month>3</a2a:Month>
              <a2a:Day>28</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 241, Periode: 1684-1687</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 1684 - 1687.</a2a:Book>
              <a2a:RegistryNumber>241</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/8d3a0688-59e0-ba35-9ed3-f67f0fd002ed.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b09037f6-4437-8d0b-9927-f4048ae2189b</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/8d3a0688-59e0-ba35-9ed3-f67f0fd002ed.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b09037f6-4437-8d0b-9927-f4048ae2189b</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b09037f6-4437-8d0b-9927-f4048ae2189b}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/241"&gt;Inventarisnummer 241 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b090541c-1174-dcee-9df4-d122defeab12</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:c5510795-ea16-c08f-2d69-a322d629fe52">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Hendrik</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Vinkevleugel</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:0395a77d-1767-acdb-5d33-23a821dccce3">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Hester</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Tavenier</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:e9f81ee6-c1d9-5dc0-e399-859b5b122f3e">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Elizabeth</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Tavenier</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:4bb80d63-5d1f-1105-951c-a0ebd4369df6">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Cornelia</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van der</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Leek</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:0ca9eab0-fece-d493-7527-4e7ebe3b8f2c">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Hendrik</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van der</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Leek</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1732</a2a:Year>
              <a2a:Month>11</a2a:Month>
              <a2a:Day>6</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:c5510795-ea16-c08f-2d69-a322d629fe52</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:0395a77d-1767-acdb-5d33-23a821dccce3</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:e9f81ee6-c1d9-5dc0-e399-859b5b122f3e</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:4bb80d63-5d1f-1105-951c-a0ebd4369df6</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:0ca9eab0-fece-d493-7527-4e7ebe3b8f2c</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1732-11-06</a2a:From>
              <a2a:To>1732-11-06</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1732</a2a:Year>
              <a2a:Month>11</a2a:Month>
              <a2a:Day>6</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 249, Periode: 1726-1733</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 3 maart 1726 - 28 april 1733.</a2a:Book>
              <a2a:RegistryNumber>249</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/6b817a59-25cd-1508-93b6-f58e532cdc2b.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b090541c-1174-dcee-9df4-d122defeab12</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/6b817a59-25cd-1508-93b6-f58e532cdc2b.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b090541c-1174-dcee-9df4-d122defeab12</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b090541c-1174-dcee-9df4-d122defeab12}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/249"&gt;Inventarisnummer 249 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0906110-bcef-5c2c-f9e6-ec851e80bcbb</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:b8d5df18-07ff-9aed-a31c-fd04ba560ce3">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Huijbert</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Jansz</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:fc44a197-cba8-6795-cffd-8e0dee395284">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Leuntje</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Jans</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:3b82873e-6878-e058-5d9c-68a1dd92b065">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Ida</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van der</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Pot</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:7eb63fab-cab4-6526-e5e9-2017d63b4577">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Lijsbet</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Jans</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:25fc370f-e4b6-5476-2cec-c49710c16aa1">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Annetje</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Couwenberg</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:1504dc4c-4c7d-8eda-b3c1-4060c11332e5">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Lauweris</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Stevensz</a2a:PersonNamePatronym>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Couwenberg</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1661</a2a:Year>
              <a2a:Month>6</a2a:Month>
              <a2a:Day>5</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:b8d5df18-07ff-9aed-a31c-fd04ba560ce3</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:fc44a197-cba8-6795-cffd-8e0dee395284</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:3b82873e-6878-e058-5d9c-68a1dd92b065</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:7eb63fab-cab4-6526-e5e9-2017d63b4577</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:25fc370f-e4b6-5476-2cec-c49710c16aa1</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:1504dc4c-4c7d-8eda-b3c1-4060c11332e5</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1661-06-05</a2a:From>
              <a2a:To>1661-06-05</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1661</a2a:Year>
              <a2a:Month>6</a2a:Month>
              <a2a:Day>5</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Marekerk, Deel: 258, Periode: 1650-1669</a2a:Collection>
              <a2a:Book>Dopen Nieuwe- of Marekerk 17 april 1650 - 1669.</a2a:Book>
              <a2a:RegistryNumber>258</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/8416b343-fdcf-c440-fae9-ac82b25f8e9a.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0906110-bcef-5c2c-f9e6-ec851e80bcbb</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/8416b343-fdcf-c440-fae9-ac82b25f8e9a.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2013-08-13</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0906110-bcef-5c2c-f9e6-ec851e80bcbb</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0906110-bcef-5c2c-f9e6-ec851e80bcbb}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/258"&gt;Inventarisnummer 258 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b090b56b-355a-156b-6c5d-bff37d92fbe0</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:e058f986-5ac5-32ac-90c4-a68d7d303527">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Elisabeth</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Bous</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:d673640f-1bb5-f35b-9bad-c6ac2da335bc">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jan</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Myle</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:dbd62253-090c-dce5-fced-7f0e684f4798">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Catharina</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Munikeray</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:baed3699-5602-975b-57b2-b5ef215adf81">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jacoba</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:01de1528-63b9-4e0e-c805-94f142f39df1">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Frans</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Lucas</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1690</a2a:Year>
              <a2a:Month>11</a2a:Month>
              <a2a:Day>26</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:e058f986-5ac5-32ac-90c4-a68d7d303527</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:d673640f-1bb5-f35b-9bad-c6ac2da335bc</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:dbd62253-090c-dce5-fced-7f0e684f4798</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:baed3699-5602-975b-57b2-b5ef215adf81</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:01de1528-63b9-4e0e-c805-94f142f39df1</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1690-11-26</a2a:From>
              <a2a:To>1690-11-26</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1690</a2a:Year>
              <a2a:Month>11</a2a:Month>
              <a2a:Day>26</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Doopboek RK Utrechtse Veer, Deel: 302, Periode: 1646-1788</a2a:Collection>
              <a2a:Book>Dopen RK gemeente - Kerk aan de Utrechtsche Veer 1646 - 1788.</a2a:Book>
              <a2a:RegistryNumber>302</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/80a4271f-cfca-0294-f3ca-58f22b6bceb6.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b090b56b-355a-156b-6c5d-bff37d92fbe0</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/80a4271f-cfca-0294-f3ca-58f22b6bceb6.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-03-06</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b090b56b-355a-156b-6c5d-bff37d92fbe0</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b090b56b-355a-156b-6c5d-bff37d92fbe0}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/302"&gt;Inventarisnummer 302 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b090c258-7e3f-2e60-a391-0264c3a76546</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:97cc06fe-499f-e48a-d3db-0116104e4718">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jacob</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:aaacc052-3219-1363-38fa-ca19bee8a71f">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Gerrit (?) Cornelissen</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1640</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>1</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Zevenhoven</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:97cc06fe-499f-e48a-d3db-0116104e4718</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:aaacc052-3219-1363-38fa-ca19bee8a71f</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Zevenhoven</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1640-01-01</a2a:From>
              <a2a:To>1640-01-01</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1640</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>1</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>132.1.10</a2a:Archive>
              <a2a:Collection>Deel: 132.1.10-2, Periode: 1639-1737</a2a:Collection>
              <a2a:Book>Doopboeken, 1639 - 1811.</a2a:Book>
              <a2a:Folio>1</a2a:Folio>
              <a2a:RegistryNumber>132.1.10-2</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceLastChangeDate>2017-01-09</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b090c258-7e3f-2e60-a391-0264c3a76546</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b090c258-7e3f-2e60-a391-0264c3a76546}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>* Aktenaam: Doopinschrijving Jacob, 1640, Zevenhoven
* beginjaar: 1640
* eindjaar: 1640
* Registratiedatum: 04-11-1640
* Religie: Remonstrants
* Gemeente: Zevenhoven
* Toegangsnummer: 132.1.10
* Inventarisnummer: 2

&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/132.1.10/inventarisnr/2"&gt;Inventarisnummer 132.1.10-2 van archiefnummer 132.1.10 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b090e205-33f3-a08b-55a6-04e76471cef7</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:159614c8-8336-2efb-19bf-2e6c7d618d9d">
            <a2a:PersonName>
              <a2a:PersonNameLastName>Neeltje Jong en Eel</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
            <a2a:PersonRemark Key="diversen">
              <a2a:Value>* Opmerkingen: huisvrouw van Klaas Kooij, peet
</a2a:Value>
            </a2a:PersonRemark>
          </a2a:Person>
          <a2a:Person pid="Person:e733f5ec-fe13-d735-a191-a7186800cd9a">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Adriana</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Jong en Eel</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:8b998521-8edc-aa24-37d6-e0a836a51ae0">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Gerrit</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>IJdo</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
            <a2a:BirthDate>
              <a2a:Year>1803</a2a:Year>
              <a2a:Month>4</a2a:Month>
              <a2a:Day>26</a2a:Day>
            </a2a:BirthDate>
          </a2a:Person>
          <a2a:Person pid="Person:2eede639-6bf1-f07a-a884-3c3bf6099d02">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Albert</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>IJdo</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1803</a2a:Year>
              <a2a:Month>4</a2a:Month>
              <a2a:Day>26</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Nieuwkoop en Noorden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:159614c8-8336-2efb-19bf-2e6c7d618d9d</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:e733f5ec-fe13-d735-a191-a7186800cd9a</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:8b998521-8edc-aa24-37d6-e0a836a51ae0</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:2eede639-6bf1-f07a-a884-3c3bf6099d02</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Nieuwkoop</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1803-01-01</a2a:From>
              <a2a:To>1803-01-01</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1803</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>1</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>162.1.07</a2a:Archive>
              <a2a:Collection>Deel: 162.1.07-4, Periode: 1662-1814</a2a:Collection>
              <a2a:Book>Doopboeken, 1662 - 1814.</a2a:Book>
              <a2a:Folio>188</a2a:Folio>
              <a2a:RegistryNumber>162.1.07-4</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceLastChangeDate>2017-01-09</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b090e205-33f3-a08b-55a6-04e76471cef7</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b090e205-33f3-a08b-55a6-04e76471cef7}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>* Aktenaam: Doopinschrijving Gerrit IJdo, 1803, Nieuwkoop en Noorden
* beginjaar: 1803
* eindjaar: 1803
* Registratiedatum: 01-05-1803
* Religie: Remonstrants
* Predikant: ds. J. Cockuijt
* Gemeente: Nieuwkoop en Noorden
* Adres: Zuideinde Nieuwkoop
* Toegangsnummer: 162.1.07
* Inventarisnummer: 4

&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/162.1.07/inventarisnr/4"&gt;Inventarisnummer 162.1.07-4 van archiefnummer 162.1.07 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0914061-2bdc-254b-42dc-d9c2cdf51cf5</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:44d9e8ec-5665-7112-260a-2128797395c1">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Anna</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Sentuur</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:a293a6d6-0d1d-821e-3509-cddc23b20d1e">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Francijntie</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Neuteboom</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:56c305ee-d67d-ff29-9704-f247403e428b">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Anna</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Sentuur</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:a140a63f-2b0f-bb06-4a62-6c96bbd69021">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Pieter</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Sentuur</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1718</a2a:Year>
              <a2a:Month>5</a2a:Month>
              <a2a:Day>15</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:44d9e8ec-5665-7112-260a-2128797395c1</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:a293a6d6-0d1d-821e-3509-cddc23b20d1e</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:56c305ee-d67d-ff29-9704-f247403e428b</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:a140a63f-2b0f-bb06-4a62-6c96bbd69021</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1718-05-15</a2a:From>
              <a2a:To>1718-05-15</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1718</a2a:Year>
              <a2a:Month>5</a2a:Month>
              <a2a:Day>15</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 247, Periode: 1711-1718</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 1711 - 29 september 1718.</a2a:Book>
              <a2a:RegistryNumber>247</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/5ec762b3-ecc1-44ff-525c-4f066af50820.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0914061-2bdc-254b-42dc-d9c2cdf51cf5</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/5ec762b3-ecc1-44ff-525c-4f066af50820.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0914061-2bdc-254b-42dc-d9c2cdf51cf5</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0914061-2bdc-254b-42dc-d9c2cdf51cf5}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/247"&gt;Inventarisnummer 247 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b092dd63-9b9c-57a6-3d40-63a53c41c6af</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:7ad3cfb7-5cd2-a84c-a8bb-cfff054d77d0">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jacob</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Brakel</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:c2831c9b-3fbe-d5e4-2a65-068e898d6309">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Willemijnje</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Hal</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:cc163698-3d4a-b532-183f-ccfc1c077cd5">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Marijtje</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Andriesen</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:418593f9-b6cf-f7fc-d5e1-00b9d75c66a0">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jacobus</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Staeveren</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:4829e19a-469d-5d03-659e-47ef3f3ab5a1">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Abraham</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Staeveren</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1701</a2a:Year>
              <a2a:Month>3</a2a:Month>
              <a2a:Day>18</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:7ad3cfb7-5cd2-a84c-a8bb-cfff054d77d0</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:c2831c9b-3fbe-d5e4-2a65-068e898d6309</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:cc163698-3d4a-b532-183f-ccfc1c077cd5</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:418593f9-b6cf-f7fc-d5e1-00b9d75c66a0</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:4829e19a-469d-5d03-659e-47ef3f3ab5a1</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1701-03-18</a2a:From>
              <a2a:To>1701-03-18</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1701</a2a:Year>
              <a2a:Month>3</a2a:Month>
              <a2a:Day>18</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: DTB, Deel: 295, Periode: 1670-1802</a2a:Collection>
              <a2a:Book>Dopen en Trouwen RK gemeente - Kerk aan de St-Jorissteeg 1670 - 1802</a2a:Book>
              <a2a:RegistryNumber>295</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/197dd924-9cb3-6e6c-66ce-ee2faf03ea32.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b092dd63-9b9c-57a6-3d40-63a53c41c6af</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/197dd924-9cb3-6e6c-66ce-ee2faf03ea32.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2014-08-20</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b092dd63-9b9c-57a6-3d40-63a53c41c6af</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b092dd63-9b9c-57a6-3d40-63a53c41c6af}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/295"&gt;Inventarisnummer 295 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0938069-399b-eee0-6d95-96ee383c4978</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:d883a830-f435-17df-1772-2ecdb1a6420e">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Andries</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Scieppenboor</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:7ef32df9-8ad7-d81d-d703-6b77d5c99128">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Catrina</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Scieppenboor</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:a8337892-0db0-f7e0-b844-fb18f5fd5e4a">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maritie</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Scieppenboor</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:45291597-cfdf-229d-fe8f-bad1860c7a24">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Gerrit</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Velde</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:e99f11f0-6c97-2339-cd4e-317970b922f9">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Arnoud</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Velde</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1697</a2a:Year>
              <a2a:Month>8</a2a:Month>
              <a2a:Day>18</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:d883a830-f435-17df-1772-2ecdb1a6420e</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:7ef32df9-8ad7-d81d-d703-6b77d5c99128</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:a8337892-0db0-f7e0-b844-fb18f5fd5e4a</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:45291597-cfdf-229d-fe8f-bad1860c7a24</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:e99f11f0-6c97-2339-cd4e-317970b922f9</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1697-08-18</a2a:From>
              <a2a:To>1697-08-18</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1697</a2a:Year>
              <a2a:Month>8</a2a:Month>
              <a2a:Day>18</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 244, Periode: 1696-1700</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 26 april 1696 - 1700. </a2a:Book>
              <a2a:RegistryNumber>244</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/ef65ed8e-860c-3e24-82f7-7ac52fbbef43.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0938069-399b-eee0-6d95-96ee383c4978</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/ef65ed8e-860c-3e24-82f7-7ac52fbbef43.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0938069-399b-eee0-6d95-96ee383c4978</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0938069-399b-eee0-6d95-96ee383c4978}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/244"&gt;Inventarisnummer 244 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b09393e1-2088-9c6e-d235-874480bc441f</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:c31f3d85-2f72-cdcc-44f8-1efdb0a4f12a">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Frans</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Fransen</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:751a1782-5b95-e365-8c69-b7907086b0eb">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Pieter</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Taendel</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:be76f7a4-2e2c-e5d3-a9a1-b6d04cd567a0">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Elisabet</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Everharts</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:603fce91-5660-5297-d7d6-7c241a968aeb">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Anna</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Pieters</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:355049c7-90da-efe4-9007-fe9d2fbcaa2d">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Proijntgen</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Fransen</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:16d3bee2-ad5f-f090-661f-487c88f0fe12">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Elisabet</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:578fd743-d5bb-4e4b-94af-afa2510a3fef">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Pieter</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Mauris</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1654</a2a:Year>
              <a2a:Month>4</a2a:Month>
              <a2a:Day>6</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:c31f3d85-2f72-cdcc-44f8-1efdb0a4f12a</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:751a1782-5b95-e365-8c69-b7907086b0eb</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:be76f7a4-2e2c-e5d3-a9a1-b6d04cd567a0</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:603fce91-5660-5297-d7d6-7c241a968aeb</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:355049c7-90da-efe4-9007-fe9d2fbcaa2d</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:16d3bee2-ad5f-f090-661f-487c88f0fe12</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:578fd743-d5bb-4e4b-94af-afa2510a3fef</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1654-04-06</a2a:From>
              <a2a:To>1654-04-06</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1654</a2a:Year>
              <a2a:Month>4</a2a:Month>
              <a2a:Day>6</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 236, Periode: 1652-1659</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 13 augustus 1652 - 29 juni 1659.</a2a:Book>
              <a2a:RegistryNumber>236</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/04b3aa7d-f9e5-a51f-5008-f5eb459fb9ea.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b09393e1-2088-9c6e-d235-874480bc441f</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/04b3aa7d-f9e5-a51f-5008-f5eb459fb9ea.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b09393e1-2088-9c6e-d235-874480bc441f</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b09393e1-2088-9c6e-d235-874480bc441f}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/236"&gt;Inventarisnummer 236 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b093cf23-72a7-6efc-63ef-2357468984e3</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:43f01ead-72d9-e0b5-98e7-2e0ebbce25d2">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Heijndrick</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Baljou</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:503f3925-daf3-a4c0-41c1-7f1aaa626118">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jannitje</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Sersijn</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:2630d8a9-9da8-8008-02ff-41db2e9341dc">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jannitje</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Kiecken</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:6b76d454-dec0-7725-996f-6dc38271b2c3">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jan</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Kiecken</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1657</a2a:Year>
              <a2a:Month>10</a2a:Month>
              <a2a:Day>14</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:43f01ead-72d9-e0b5-98e7-2e0ebbce25d2</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:503f3925-daf3-a4c0-41c1-7f1aaa626118</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:2630d8a9-9da8-8008-02ff-41db2e9341dc</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:6b76d454-dec0-7725-996f-6dc38271b2c3</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1657-10-14</a2a:From>
              <a2a:To>1657-10-14</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1657</a2a:Year>
              <a2a:Month>10</a2a:Month>
              <a2a:Day>14</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 236, Periode: 1652-1659</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 13 augustus 1652 - 29 juni 1659.</a2a:Book>
              <a2a:RegistryNumber>236</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/4136a2a2-c89b-98d9-fa5d-2a8ef23a3c07.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b093cf23-72a7-6efc-63ef-2357468984e3</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/4136a2a2-c89b-98d9-fa5d-2a8ef23a3c07.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b093cf23-72a7-6efc-63ef-2357468984e3</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b093cf23-72a7-6efc-63ef-2357468984e3}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/236"&gt;Inventarisnummer 236 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b093df6e-e41e-ca22-d523-45883ae5e0c6</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:c37496c3-376e-553b-2fa8-4d176f1cd78b">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jannitje</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Floris</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:a845995d-1d9a-6ae5-4f72-864218c5679f">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Ariaantje</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Claas</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:9932a106-2a3e-2dd5-6477-af4d127f84e6">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jacobus</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:91a49a46-d208-7810-c078-160c80b89f66">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Floris</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Janse</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1712</a2a:Year>
              <a2a:Month>2</a2a:Month>
              <a2a:Day>25</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Zoeterwoude</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:c37496c3-376e-553b-2fa8-4d176f1cd78b</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:a845995d-1d9a-6ae5-4f72-864218c5679f</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:9932a106-2a3e-2dd5-6477-af4d127f84e6</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:91a49a46-d208-7810-c078-160c80b89f66</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Zoeterwoude</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1712-02-25</a2a:From>
              <a2a:To>1712-02-25</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1712</a2a:Year>
              <a2a:Month>2</a2a:Month>
              <a2a:Day>25</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>500B</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen, trouwen en begraven RK, Deel: 1033, Periode: 1658-1812</a2a:Collection>
              <a2a:Book>Doopboek, trouwboek en begraafboek RK 1658-1812</a2a:Book>
              <a2a:Folio>66</a2a:Folio>
              <a2a:RegistryNumber>1033</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/31448921-48bb-36b2-eb5d-116b0568672e.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b093df6e-e41e-ca22-d523-45883ae5e0c6</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/31448921-48bb-36b2-eb5d-116b0568672e.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2013-01-03</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b093df6e-e41e-ca22-d523-45883ae5e0c6</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b093df6e-e41e-ca22-d523-45883ae5e0c6}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>Op Mining
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/0500b/inventarisnr/1033"&gt;Inventarisnummer 1033 van archiefnummer 500b in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b093e6d1-1d64-5565-4158-4c7890b07d11</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:220b368a-b0fa-f1a8-65f7-6de6a12ee825">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Agnietje</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Broekerhof</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:36583d57-fc9a-5ef9-6d36-9ed9065b7741">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Joanna</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Merk</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:bc9c9bbe-418f-baf8-2c44-66806c713364">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Margaritje</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Windheuvel</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:5b10b9d7-e20b-e347-277f-3c418f60a63b">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Willem</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Windheuvel</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1707</a2a:Year>
              <a2a:Month>6</a2a:Month>
              <a2a:Day>7</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:220b368a-b0fa-f1a8-65f7-6de6a12ee825</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:36583d57-fc9a-5ef9-6d36-9ed9065b7741</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:bc9c9bbe-418f-baf8-2c44-66806c713364</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:5b10b9d7-e20b-e347-277f-3c418f60a63b</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1707-06-07</a2a:From>
              <a2a:To>1707-06-07</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1707</a2a:Year>
              <a2a:Month>6</a2a:Month>
              <a2a:Day>7</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 246, Periode: 1705-1710</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 10 oktober 1705 - 1710.</a2a:Book>
              <a2a:RegistryNumber>246</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/a746fe02-09c6-17bd-5674-3bd6567d9878.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b093e6d1-1d64-5565-4158-4c7890b07d11</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/a746fe02-09c6-17bd-5674-3bd6567d9878.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b093e6d1-1d64-5565-4158-4c7890b07d11</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b093e6d1-1d64-5565-4158-4c7890b07d11}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/246"&gt;Inventarisnummer 246 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0943dc4-cedf-efba-7497-68fb45834c7a</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:7c573b0a-b81d-2eef-a17f-9d5e0400416f">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jan</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Geer</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:717a261f-602e-ec9c-f4f1-12823844c076">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Rachel</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Boont</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:4fd3dadc-e977-2eea-6cf7-fe29f7eb6d01">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Sijtie</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Brassers</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:4834a846-9ce2-105b-0e20-fed1da1ca11e">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jannetie</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Geer</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:37f33ce8-d88b-0dab-c7d4-c6696c22a950">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Claas</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Geer</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1697</a2a:Year>
              <a2a:Month>11</a2a:Month>
              <a2a:Day>17</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:7c573b0a-b81d-2eef-a17f-9d5e0400416f</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:717a261f-602e-ec9c-f4f1-12823844c076</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:4fd3dadc-e977-2eea-6cf7-fe29f7eb6d01</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:4834a846-9ce2-105b-0e20-fed1da1ca11e</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:37f33ce8-d88b-0dab-c7d4-c6696c22a950</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1697-11-17</a2a:From>
              <a2a:To>1697-11-17</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1697</a2a:Year>
              <a2a:Month>11</a2a:Month>
              <a2a:Day>17</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Pieterskerk, Deel: 225, Periode: 1689-1698</a2a:Collection>
              <a2a:Book>Dopen Pieterskerk 3 oktober 1689 - 1698.</a2a:Book>
              <a2a:RegistryNumber>225</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/b1a51233-53b8-d66e-f789-979723c39f70.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0943dc4-cedf-efba-7497-68fb45834c7a</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/b1a51233-53b8-d66e-f789-979723c39f70.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2013-10-12</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0943dc4-cedf-efba-7497-68fb45834c7a</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0943dc4-cedf-efba-7497-68fb45834c7a}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>doopdatum 's Sondags avonds
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/225"&gt;Inventarisnummer 225 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b09442ed-7db3-2352-acb3-b7dafae212c5</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:99a740dd-e115-f819-c256-bce189acfbd2">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maria</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Picard</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:77447c49-f17c-0073-4f8c-3baa8878f496">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Paul</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Franchimond</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:1c397171-d952-bc99-a37b-45490613259c">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Elisabeth Francine</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Franchimond</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
            <a2a:BirthDate>
              <a2a:Year>1787</a2a:Year>
              <a2a:Month>12</a2a:Month>
              <a2a:Day>21</a2a:Day>
            </a2a:BirthDate>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1787</a2a:Year>
              <a2a:Month>12</a2a:Month>
              <a2a:Day>21</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:99a740dd-e115-f819-c256-bce189acfbd2</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:77447c49-f17c-0073-4f8c-3baa8878f496</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:1c397171-d952-bc99-a37b-45490613259c</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1787-12-23</a2a:From>
              <a2a:To>1787-12-23</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1787</a2a:Year>
              <a2a:Month>12</a2a:Month>
              <a2a:Day>23</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen Waalse Kerk, Deel: 276, Periode: 1748-1811</a2a:Collection>
              <a2a:Book>Dopen Vrouwekerk 8 mei 1748 - 1811.</a2a:Book>
              <a2a:RegistryNumber>276</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/2178950e-4563-c09d-498a-afc564e8c571.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b09442ed-7db3-2352-acb3-b7dafae212c5</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/2178950e-4563-c09d-498a-afc564e8c571.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-09</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b09442ed-7db3-2352-acb3-b7dafae212c5</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b09442ed-7db3-2352-acb3-b7dafae212c5}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>Getuigen: les parens (de ouders)
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/276"&gt;Inventarisnummer 276 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b09465d3-1ff5-7d94-a6fc-ef0d0307f42d</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:d9a00e7b-b608-67f0-3720-19a92d9684ad">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Huybert</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Melgilien</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:b264f0e6-1832-34b5-8686-d288f4659e5c">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Martien</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Gerrits</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:61cd03b1-5710-d6c8-47d2-2c3a8b2cf270">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Aefjen</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Jans</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:21342c77-5d32-fa8a-571d-1416fea53c9e">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Lysebeth</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Jans</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:154b54fb-53e2-134a-3e43-2c8f5dd220a4">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Gerrit</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Jansen</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:395016ce-2e49-c065-cce7-b846125dd77b">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jan</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1635</a2a:Year>
              <a2a:Month>2</a2a:Month>
              <a2a:Day>25</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:d9a00e7b-b608-67f0-3720-19a92d9684ad</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:b264f0e6-1832-34b5-8686-d288f4659e5c</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:61cd03b1-5710-d6c8-47d2-2c3a8b2cf270</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:21342c77-5d32-fa8a-571d-1416fea53c9e</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:154b54fb-53e2-134a-3e43-2c8f5dd220a4</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:395016ce-2e49-c065-cce7-b846125dd77b</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1635-02-25</a2a:From>
              <a2a:To>1635-02-25</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1635</a2a:Year>
              <a2a:Month>2</a2a:Month>
              <a2a:Day>25</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 233, Periode: 1628-1635</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 20 augustus 1628 - 1635.</a2a:Book>
              <a2a:RegistryNumber>233</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/2c1062b5-0385-8d33-5c46-aa66d2c2e129.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b09465d3-1ff5-7d94-a6fc-ef0d0307f42d</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/2c1062b5-0385-8d33-5c46-aa66d2c2e129.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2017-01-16</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b09465d3-1ff5-7d94-a6fc-ef0d0307f42d</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b09465d3-1ff5-7d94-a6fc-ef0d0307f42d}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/233"&gt;Inventarisnummer 233 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b094f488-1b5f-6835-f279-a5ffa6eaf3c0</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:eb59265c-44ac-c600-e874-9e0a33626479">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Neeltje</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Jacobs</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:51f5a6cf-7b82-4273-096c-5bcb7e76906d">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maertje</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Graef</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:8b13a173-1dcf-a6a1-358f-29db81b087e0">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Pieter</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Pietersz</a2a:PersonNamePatronym>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Graef</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1674</a2a:Year>
              <a2a:Month>3</a2a:Month>
              <a2a:Day>4</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Noordwijk</a2a:Place>
            </a2a:EventPlace>
            <a2a:EventReligion>
              <a2a:ReligionLiteral>Remonstr.</a2a:ReligionLiteral>
            </a2a:EventReligion>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:eb59265c-44ac-c600-e874-9e0a33626479</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:51f5a6cf-7b82-4273-096c-5bcb7e76906d</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:8b13a173-1dcf-a6a1-358f-29db81b087e0</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Noordwijk</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1674-03-04</a2a:From>
              <a2a:To>1674-03-04</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1674</a2a:Year>
              <a2a:Month>3</a2a:Month>
              <a2a:Day>4</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>910</a2a:Archive>
              <a2a:Collection>Archiefnaam: DTB Noordwijk, Deel: 6, Periode: 1667-1811</a2a:Collection>
              <a2a:Book>Noordwijk, Remonstrantse Gemeente, Doopboek, 1667-1811 december 15.  </a2a:Book>
              <a2a:Folio>3vs</a2a:Folio>
              <a2a:RegistryNumber>6</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceLastChangeDate>2016-06-09</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b094f488-1b5f-6835-f279-a5ffa6eaf3c0</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b094f488-1b5f-6835-f279-a5ffa6eaf3c0}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>kraem-dochtertje
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/0910/inventarisnr/6"&gt;Inventarisnummer 6 van archiefnummer 910 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0951faa-a919-9445-ba3d-65d0891bf280</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:27d4d274-e042-33bd-c08c-b6f89338c527">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Antje</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Outshoorn</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:d19c754a-13d7-de24-45f9-32cf89d7e003">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Abram</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Zwaan</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:7d958786-f9d6-9432-3aa8-9528eb0b9700">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Cornelis</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Zwaan</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1753</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>31</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Rijnsburg</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:27d4d274-e042-33bd-c08c-b6f89338c527</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:d19c754a-13d7-de24-45f9-32cf89d7e003</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:7d958786-f9d6-9432-3aa8-9528eb0b9700</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Rijnsburg</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1753-01-31</a2a:From>
              <a2a:To>1753-01-31</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1753</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>31</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>700</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH, Deel: 1213, Periode: 1675-1787</a2a:Collection>
              <a2a:Book>Doopboeken NH 1675 - 1787.</a2a:Book>
              <a2a:Folio>88v</a2a:Folio>
              <a2a:RegistryNumber>1213</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/967d7b11-9f06-8212-d2cd-6ba304e89b74.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0951faa-a919-9445-ba3d-65d0891bf280</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/967d7b11-9f06-8212-d2cd-6ba304e89b74.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2012-10-25</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0951faa-a919-9445-ba3d-65d0891bf280</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0951faa-a919-9445-ba3d-65d0891bf280}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/0700/inventarisnr/1213"&gt;Inventarisnummer 1213 van archiefnummer 700 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b09532c5-ff99-c159-0887-d1dabca6decb</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:e6dcf084-b2be-59df-00f1-0359dcbd29e6">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Dammas</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Guldewagen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:1fb4aab5-e872-7a15-9dec-25fb6de4ff18">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Elizabeth Anna</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Crommelin</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:2714f525-234e-ebbc-f71d-cb376bab743d">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Anna Christina</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Bye</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:6b2a55af-63b8-287a-52cc-857c361b1e8c">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Anthony Dammas</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Castelein</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:941093f3-10f8-f08a-56d2-d5bd6d7916f2">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Cornelis</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Castelein</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1747</a2a:Year>
              <a2a:Month>3</a2a:Month>
              <a2a:Day>19</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:e6dcf084-b2be-59df-00f1-0359dcbd29e6</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:1fb4aab5-e872-7a15-9dec-25fb6de4ff18</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:2714f525-234e-ebbc-f71d-cb376bab743d</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:6b2a55af-63b8-287a-52cc-857c361b1e8c</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:941093f3-10f8-f08a-56d2-d5bd6d7916f2</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1747-03-19</a2a:From>
              <a2a:To>1747-03-19</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1747</a2a:Year>
              <a2a:Month>3</a2a:Month>
              <a2a:Day>19</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 251, Periode: 1741-1754</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 2 mei 1741 - 1754.</a2a:Book>
              <a2a:RegistryNumber>251</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/c9598668-90d2-4fb4-1929-8caa4907e929.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b09532c5-ff99-c159-0887-d1dabca6decb</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/c9598668-90d2-4fb4-1929-8caa4907e929.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b09532c5-ff99-c159-0887-d1dabca6decb</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b09532c5-ff99-c159-0887-d1dabca6decb}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>ouders De Hr. en Mr., Raad deezer Stad en Vrouwe, get. Den Weled.Gestr.Hr. en Mr., secretaris der stadt Haarlem en de Welgebore Vrouwe, huijsvr. van den Weled.gestr.Hr. en Mr.Nicolaas de Bije, Raad en Oud-Burgermeester deezer stad als representerende de Welgeboore Vrouwe Magdalena Crommelin huijsvr. van den Weled.Gestr.Heer Dammas Guldewaagen
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/251"&gt;Inventarisnummer 251 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b095365b-4519-0b4a-bb24-d649408c37c6</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:841b0ec3-f039-814d-83d4-658a7aadc754">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Anneke</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:66d2694e-bae5-04a0-0346-bebb818db66f">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jan</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Ramier</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:c69c97fb-58d5-10ff-26aa-1633a49c4e14">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Annetje</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Dirks</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:aed6289b-3c45-9677-3517-ea81d4e5bb77">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Barbertje</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Jakobs</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:336fa861-b0e6-d772-57d5-f5016f3c37b4">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Cosijn</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Jansz</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1651</a2a:Year>
              <a2a:Month>4</a2a:Month>
              <a2a:Day>30</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:841b0ec3-f039-814d-83d4-658a7aadc754</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:66d2694e-bae5-04a0-0346-bebb818db66f</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:c69c97fb-58d5-10ff-26aa-1633a49c4e14</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:aed6289b-3c45-9677-3517-ea81d4e5bb77</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:336fa861-b0e6-d772-57d5-f5016f3c37b4</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1651-04-30</a2a:From>
              <a2a:To>1651-04-30</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1651</a2a:Year>
              <a2a:Month>4</a2a:Month>
              <a2a:Day>30</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 235, Periode: 1644-1652</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 11 december 1644 - 11 augustus 1652.</a2a:Book>
              <a2a:RegistryNumber>235</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/0ecd92a7-d061-4fc7-0cb4-7e01c5265b33.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b095365b-4519-0b4a-bb24-d649408c37c6</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/0ecd92a7-d061-4fc7-0cb4-7e01c5265b33.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2017-01-31</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b095365b-4519-0b4a-bb24-d649408c37c6</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b095365b-4519-0b4a-bb24-d649408c37c6}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/235"&gt;Inventarisnummer 235 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0956069-90d9-5015-50fc-24f7ade593c2</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:33b96095-ec44-a3c1-85c6-f1962982f3b5">
            <a2a:PersonName>
              <a2a:PersonNameLastName>Trijntie Claas</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:5ec078cb-5954-ffe9-e607-1694d45c726e">
            <a2a:PersonName>
              <a2a:PersonNameLastName>Cornelis Gerise</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:9a374e95-985a-bf7a-8a16-61afb786006a">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Martjen Hermens</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:b00cf4fa-b02c-3cca-f610-87b2152ce959">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Claar Tewisse</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:e847c804-05ce-e6e1-3b1c-ca3c7f27ac11">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Tewes Gerritse</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1690</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>1</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Zevenhoven</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:33b96095-ec44-a3c1-85c6-f1962982f3b5</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:5ec078cb-5954-ffe9-e607-1694d45c726e</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:9a374e95-985a-bf7a-8a16-61afb786006a</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:b00cf4fa-b02c-3cca-f610-87b2152ce959</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:e847c804-05ce-e6e1-3b1c-ca3c7f27ac11</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Zevenhoven</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1690-01-01</a2a:From>
              <a2a:To>1690-01-01</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1690</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>1</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>132.1.10</a2a:Archive>
              <a2a:Collection>Deel: 132.1.10-4, Periode: 1682-1807</a2a:Collection>
              <a2a:Book>"Doop- trouw- en doodboek", doopinschrijvingen, 11 maart 1682 - 1807 (fol. 5-153) met daaraan vooraf (fol. 1-4) een inschrijving van een abnormale geborene, 21 maart 1765, enkele inschrijvingen van gedoopten in Den Hoef, 1729 - 1743 en in 1753 vervaardigd</a2a:Book>
              <a2a:Folio>19</a2a:Folio>
              <a2a:RegistryNumber>132.1.10-4</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceLastChangeDate>2017-01-09</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0956069-90d9-5015-50fc-24f7ade593c2</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0956069-90d9-5015-50fc-24f7ade593c2}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>* Aktenaam: Doopinschrijving Claar Tewisse, 1690, Zevenhoven
* beginjaar: 1690
* eindjaar: 1690
* Registratiedatum: tussen 01-01-1690 en 22-02-1690
* Religie: Rooms-katholiek
* Gemeente: Zevenhoven
* Toegangsnummer: 132.1.10
* Inventarisnummer: 4

&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/132.1.10/inventarisnr/4"&gt;Inventarisnummer 132.1.10-4 van archiefnummer 132.1.10 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b095a95d-eb63-42af-8424-1449cde7894b</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:97288d7c-c1bc-0231-a2be-91324570b9ec">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Willem</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Leeuwen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:2108485a-de4b-e4c6-ba96-8b8758527d66">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maartje</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Dirks</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:29d004f4-6cac-58ce-b120-24d1bd28e2e6">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Offeltje</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Schuttelaer</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:bcde60a8-ede5-c8ac-14bb-f1a1ec3c3940">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Marijtje</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Leeuwen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:e08bcac5-1290-fd7b-7ebe-a7cd92946893">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jacob</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Leeuwen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1689</a2a:Year>
              <a2a:Month>5</a2a:Month>
              <a2a:Day>15</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:97288d7c-c1bc-0231-a2be-91324570b9ec</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:2108485a-de4b-e4c6-ba96-8b8758527d66</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:29d004f4-6cac-58ce-b120-24d1bd28e2e6</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:bcde60a8-ede5-c8ac-14bb-f1a1ec3c3940</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:e08bcac5-1290-fd7b-7ebe-a7cd92946893</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1689-05-15</a2a:From>
              <a2a:To>1689-05-15</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1689</a2a:Year>
              <a2a:Month>5</a2a:Month>
              <a2a:Day>15</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 242, Periode: 1688-1691</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 1688 - 15 november 1691.</a2a:Book>
              <a2a:RegistryNumber>242</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/ee093441-4c59-6f28-b576-b41494d87355.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b095a95d-eb63-42af-8424-1449cde7894b</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/ee093441-4c59-6f28-b576-b41494d87355.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b095a95d-eb63-42af-8424-1449cde7894b</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b095a95d-eb63-42af-8424-1449cde7894b}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/242"&gt;Inventarisnummer 242 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b095ff99-3703-92a4-e399-a9df4d17bd42</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:c6ae7f58-2d5b-99ee-f8e5-d7391f39e23d">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Ysak</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>la</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Kreel</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:b67cbf60-9651-831a-4c90-053f65fd23ef">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Johanna</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Spek</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:c40a8ad0-33d0-0bc1-6ccf-f61fe9696754">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Elisabet</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Laa</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:3cd0fb52-225d-d489-385a-08c94483e456">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Elisabet</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>la</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Kreel</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:65c5dafd-accb-8e15-b229-92692bff51f1">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Sevrijn</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>la</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Kreel</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1717</a2a:Year>
              <a2a:Month>7</a2a:Month>
              <a2a:Day>6</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:c6ae7f58-2d5b-99ee-f8e5-d7391f39e23d</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:b67cbf60-9651-831a-4c90-053f65fd23ef</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:c40a8ad0-33d0-0bc1-6ccf-f61fe9696754</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:3cd0fb52-225d-d489-385a-08c94483e456</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:65c5dafd-accb-8e15-b229-92692bff51f1</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1717-07-06</a2a:From>
              <a2a:To>1717-07-06</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1717</a2a:Year>
              <a2a:Month>7</a2a:Month>
              <a2a:Day>6</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 247, Periode: 1711-1718</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 1711 - 29 september 1718.</a2a:Book>
              <a2a:RegistryNumber>247</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/37c1f2ef-f0d8-2244-30c0-826de71b8605.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b095ff99-3703-92a4-e399-a9df4d17bd42</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/37c1f2ef-f0d8-2244-30c0-826de71b8605.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b095ff99-3703-92a4-e399-a9df4d17bd42</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b095ff99-3703-92a4-e399-a9df4d17bd42}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/247"&gt;Inventarisnummer 247 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b096188a-1a7b-0edf-f155-8ce1bd75782b</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:822e09fd-2814-fa3e-c2bd-a4c0df18d3a7">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Christiaan</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Hoek</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:897f150f-5d0c-f007-2807-0f0ebbe0e376">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Catrijn</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Wallen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:7aad022c-7438-51b6-bc34-9d9df8542192">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maria</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Ridder</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:1edec812-069a-5711-06e0-1f0e96ac7c77">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jacobus</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Ridder</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:5c028c29-11a1-9e72-0d4c-b7de24d1b836">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Gerrit</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Ridder</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1705</a2a:Year>
              <a2a:Month>3</a2a:Month>
              <a2a:Day>1</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:822e09fd-2814-fa3e-c2bd-a4c0df18d3a7</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:897f150f-5d0c-f007-2807-0f0ebbe0e376</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:7aad022c-7438-51b6-bc34-9d9df8542192</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:1edec812-069a-5711-06e0-1f0e96ac7c77</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:5c028c29-11a1-9e72-0d4c-b7de24d1b836</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1705-03-01</a2a:From>
              <a2a:To>1705-03-01</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1705</a2a:Year>
              <a2a:Month>3</a2a:Month>
              <a2a:Day>1</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Marekerk, Deel: 261, Periode: 1701-1713</a2a:Collection>
              <a2a:Book>Dopen Nieuwe- of Marekerk 1701 - 1713.</a2a:Book>
              <a2a:RegistryNumber>261</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/a9988c5d-b8f8-0bc7-217c-49421ac0cccb.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b096188a-1a7b-0edf-f155-8ce1bd75782b</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/a9988c5d-b8f8-0bc7-217c-49421ac0cccb.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2013-07-30</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b096188a-1a7b-0edf-f155-8ce1bd75782b</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b096188a-1a7b-0edf-f155-8ce1bd75782b}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/261"&gt;Inventarisnummer 261 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0962758-815b-d3e4-a55e-e183f78c3a27</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:32e8143b-3327-0507-c9ad-9ca25e3c400f">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Mathijs</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Outen</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:98d0bb5c-78ff-1bdd-7ee4-c3381c4ea652">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Elsien</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:ca4e6655-d423-6c3e-dc62-bc9f213d071b">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Clara</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Neelen</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:638f205f-b64b-fc64-8c19-cf6e0e7ef2d6">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Susanna</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Queecker</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:7e59b1db-36ad-f239-8f7f-c30cdd99ce52">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Pasquier</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Queecker</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1662</a2a:Year>
              <a2a:Month>11</a2a:Month>
              <a2a:Day>12</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:32e8143b-3327-0507-c9ad-9ca25e3c400f</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:98d0bb5c-78ff-1bdd-7ee4-c3381c4ea652</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:ca4e6655-d423-6c3e-dc62-bc9f213d071b</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:638f205f-b64b-fc64-8c19-cf6e0e7ef2d6</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:7e59b1db-36ad-f239-8f7f-c30cdd99ce52</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1662-11-12</a2a:From>
              <a2a:To>1662-11-12</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1662</a2a:Year>
              <a2a:Month>11</a2a:Month>
              <a2a:Day>12</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Doopboek RK Utrechtse Veer, Deel: 302, Periode: 1646-1788</a2a:Collection>
              <a2a:Book>Dopen RK gemeente - Kerk aan de Utrechtsche Veer 1646 - 1788.</a2a:Book>
              <a2a:RegistryNumber>302</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/9d4387f5-8768-f458-6e76-499fbd9ce14b.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0962758-815b-d3e4-a55e-e183f78c3a27</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/9d4387f5-8768-f458-6e76-499fbd9ce14b.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2013-08-10</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0962758-815b-d3e4-a55e-e183f78c3a27</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0962758-815b-d3e4-a55e-e183f78c3a27}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/302"&gt;Inventarisnummer 302 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b096933e-4668-872c-8bbb-90365ed2c754</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:0f772e12-4879-a289-d004-d8d655644382">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Catarijn</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Wilde</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:762d8b40-3b29-d452-025d-f9927d481752">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jan</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>de</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Wilde</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:cdecbc81-b597-117a-9da2-4246c356aed3">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Aletta</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Fack</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:1d808e33-70fa-62ce-e090-796cae1314ba">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Lisebet</a2a:PersonNameFirstName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:7a72e511-e83c-20cf-060d-679a683aa59e">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Marcus</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Janss</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1702</a2a:Year>
              <a2a:Month>4</a2a:Month>
              <a2a:Day>4</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:0f772e12-4879-a289-d004-d8d655644382</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:762d8b40-3b29-d452-025d-f9927d481752</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:cdecbc81-b597-117a-9da2-4246c356aed3</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:1d808e33-70fa-62ce-e090-796cae1314ba</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:7a72e511-e83c-20cf-060d-679a683aa59e</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1702-04-04</a2a:From>
              <a2a:To>1702-04-04</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1702</a2a:Year>
              <a2a:Month>4</a2a:Month>
              <a2a:Day>4</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 245, Periode: 1701-1705</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 1701 - 30 september 1705.</a2a:Book>
              <a2a:RegistryNumber>245</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/1e78ef98-69a4-e3c6-9a69-092a7d4536d5.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b096933e-4668-872c-8bbb-90365ed2c754</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/1e78ef98-69a4-e3c6-9a69-092a7d4536d5.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b096933e-4668-872c-8bbb-90365ed2c754</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b096933e-4668-872c-8bbb-90365ed2c754}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/245"&gt;Inventarisnummer 245 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b096d54f-41e3-e82f-d0fe-60b902db60a1</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:d32cd26b-d8d7-34d6-bf42-dabc755f5a96">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Hugo</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Trojen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:6e6bd401-62b8-1c6c-1095-858cd9d68209">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jacobus</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Sinteunisbergen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:e2895975-ce35-b1fc-9be5-b4dba97f34f0">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Cornelia</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Trojen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:b43c5c16-094d-9f32-8d2a-e113e9698763">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Apollonia</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Sinteunisbergen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:5dc94310-6a54-1a76-98cb-a5bb473f5540">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Cornelia</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van der</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Bouchorst</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:366e5008-c154-f630-af60-4503d55790d9">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jacobus</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Troijen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:463214f6-60f7-308c-9d42-f6f2d2b3aea8">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Cornelis</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Troijen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1685</a2a:Year>
              <a2a:Month>2</a2a:Month>
              <a2a:Day>14</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:d32cd26b-d8d7-34d6-bf42-dabc755f5a96</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:6e6bd401-62b8-1c6c-1095-858cd9d68209</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:e2895975-ce35-b1fc-9be5-b4dba97f34f0</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:b43c5c16-094d-9f32-8d2a-e113e9698763</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:5dc94310-6a54-1a76-98cb-a5bb473f5540</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:366e5008-c154-f630-af60-4503d55790d9</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:463214f6-60f7-308c-9d42-f6f2d2b3aea8</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1685-02-14</a2a:From>
              <a2a:To>1685-02-14</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1685</a2a:Year>
              <a2a:Month>2</a2a:Month>
              <a2a:Day>14</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Pieterskerk, Deel: 224, Periode: 1682-1689</a2a:Collection>
              <a2a:Book>Dopen Pieterskerk 1682 - 30 september 1689.</a2a:Book>
              <a2a:RegistryNumber>224</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/71b1ef2c-be51-cd32-23d7-f4a359c918bc.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b096d54f-41e3-e82f-d0fe-60b902db60a1</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/71b1ef2c-be51-cd32-23d7-f4a359c918bc.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2013-09-20</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b096d54f-41e3-e82f-d0fe-60b902db60a1</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b096d54f-41e3-e82f-d0fe-60b902db60a1}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/224"&gt;Inventarisnummer 224 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b096ef10-0b43-1b9a-552a-91d18201a71e</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:cd638323-5eb0-ffb0-8c24-2dfb904e2c69">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Johannes</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Stikkelorum</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:ae72bf8c-7653-4ff8-1950-ba46182668f1">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Catharina</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Siddron</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:43b31538-c8bf-769b-e189-60e322e9b391">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Anna</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Siddron</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:fec6a770-6913-c436-8291-dfd83692b3a3">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Pieter</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Timmermans</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:803e73a7-39cf-0cdb-28d2-0a2a71acdc99">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Gerrit</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Timmermans</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1786</a2a:Year>
              <a2a:Month>8</a2a:Month>
              <a2a:Day>16</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:cd638323-5eb0-ffb0-8c24-2dfb904e2c69</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:ae72bf8c-7653-4ff8-1950-ba46182668f1</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:43b31538-c8bf-769b-e189-60e322e9b391</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:fec6a770-6913-c436-8291-dfd83692b3a3</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:803e73a7-39cf-0cdb-28d2-0a2a71acdc99</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1786-08-16</a2a:From>
              <a2a:To>1786-08-16</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1786</a2a:Year>
              <a2a:Month>8</a2a:Month>
              <a2a:Day>16</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Pieterskerk, Deel: 230, Periode: 1770-1795</a2a:Collection>
              <a2a:Book>Dopen Pieterskerk 1770 - 1795</a2a:Book>
              <a2a:RegistryNumber>230</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/97dd4ef7-6ecb-0d56-0029-754e82115211.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b096ef10-0b43-1b9a-552a-91d18201a71e</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/97dd4ef7-6ecb-0d56-0029-754e82115211.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2013-06-22</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b096ef10-0b43-1b9a-552a-91d18201a71e</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b096ef10-0b43-1b9a-552a-91d18201a71e}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>2e getuige: naam veranderd van Siddorp in Siddron
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/230"&gt;Inventarisnummer 230 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0974442-046e-34dd-17d8-6c0d70e07a67</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:2d518537-40a0-aaa9-7852-3fa482bd3b9a">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Teunis</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Leenderts</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:251657fa-e86f-527a-1b8b-8f6c520df6a4">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Aeltje</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Cornelis</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:28d47677-1931-ce42-3118-7c098244ad88">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maritge</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Cornelis</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:b904719d-8626-fdfa-5cbd-58ec9c72aeeb">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Susanna</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Thibauts</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:56128c7d-47a1-1266-9645-99c9f03fa437">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Abram</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Thibauts</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1630</a2a:Year>
              <a2a:Month>7</a2a:Month>
              <a2a:Day>14</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:2d518537-40a0-aaa9-7852-3fa482bd3b9a</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:251657fa-e86f-527a-1b8b-8f6c520df6a4</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:28d47677-1931-ce42-3118-7c098244ad88</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:b904719d-8626-fdfa-5cbd-58ec9c72aeeb</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:56128c7d-47a1-1266-9645-99c9f03fa437</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1630-07-14</a2a:From>
              <a2a:To>1630-07-14</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1630</a2a:Year>
              <a2a:Month>7</a2a:Month>
              <a2a:Day>14</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 233, Periode: 1628-1635</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 20 augustus 1628 - 1635.</a2a:Book>
              <a2a:RegistryNumber>233</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/b20491b1-2d1d-28f4-fee7-6add9758dbf6.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0974442-046e-34dd-17d8-6c0d70e07a67</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/b20491b1-2d1d-28f4-fee7-6add9758dbf6.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0974442-046e-34dd-17d8-6c0d70e07a67</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0974442-046e-34dd-17d8-6c0d70e07a67}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/233"&gt;Inventarisnummer 233 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b09766c4-e880-4908-2392-c2d05993f487</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:83dde8d1-db52-a519-9b9b-cb2ffe884b9b">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jacobus</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Zommeling</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:b70558b6-3866-aeb9-1b0d-22e22541efaf">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jannetje</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Sloos</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:795c9e61-2e40-e151-dcf6-fcab8303ba79">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Ariaentje</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Machielse</a2a:PersonNamePatronym>
              <a2a:PersonNameLastName>Koemans</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:b11e55ff-50c8-1ea7-25d5-b0e81b37f763">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Geertruij</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Bollebakker</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:e53e0769-74c4-3c8d-8e0c-fa31ee84296b">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Kornelis</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Bollebakker</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1785</a2a:Year>
              <a2a:Month>8</a2a:Month>
              <a2a:Day>28</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:83dde8d1-db52-a519-9b9b-cb2ffe884b9b</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:b70558b6-3866-aeb9-1b0d-22e22541efaf</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:795c9e61-2e40-e151-dcf6-fcab8303ba79</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:b11e55ff-50c8-1ea7-25d5-b0e81b37f763</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:e53e0769-74c4-3c8d-8e0c-fa31ee84296b</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1785-08-28</a2a:From>
              <a2a:To>1785-08-28</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1785</a2a:Year>
              <a2a:Month>8</a2a:Month>
              <a2a:Day>28</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 254, Periode: 1780-1789</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 1 juni 1780 - 27 september 1789.</a2a:Book>
              <a2a:RegistryNumber>254</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/8f65820e-a9a4-9a66-951b-2c18c7d0781b.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b09766c4-e880-4908-2392-c2d05993f487</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/8f65820e-a9a4-9a66-951b-2c18c7d0781b.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b09766c4-e880-4908-2392-c2d05993f487</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b09766c4-e880-4908-2392-c2d05993f487}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/254"&gt;Inventarisnummer 254 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b09767f3-5177-dddf-3617-2713ab034d90</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:00ca9d90-cf02-e802-d72a-003f68809890">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Cornelis</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Briemen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:2257bf39-6b5b-59d3-5550-259ae9dc615b">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Geertruijd</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Gerritsdr</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:bcc40d4a-5903-0baa-6e9e-10871155d4ec">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Judith</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Govertsdr</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:bbb9f535-4063-5124-1f42-30450d623104">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Walburgh</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Gerritsdr</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:66e90ea3-39f8-6f65-297a-f792f931f739">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Gillis</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Pelser</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:38e16689-0424-df34-3d98-e72f4f6bf6b1">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maria</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Pelser</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1671</a2a:Year>
              <a2a:Month>5</a2a:Month>
              <a2a:Day>24</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:00ca9d90-cf02-e802-d72a-003f68809890</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:2257bf39-6b5b-59d3-5550-259ae9dc615b</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:bcc40d4a-5903-0baa-6e9e-10871155d4ec</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:bbb9f535-4063-5124-1f42-30450d623104</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:66e90ea3-39f8-6f65-297a-f792f931f739</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:38e16689-0424-df34-3d98-e72f4f6bf6b1</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1671-05-24</a2a:From>
              <a2a:To>1671-05-24</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1671</a2a:Year>
              <a2a:Month>5</a2a:Month>
              <a2a:Day>24</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Loodskerk, Deel: 265, Periode: 1663-1695</a2a:Collection>
              <a2a:Book>Dopen Loots- of Oosterkerk 26 augustus 1663 - 1695.</a2a:Book>
              <a2a:RegistryNumber>265</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/0dd3a64e-d884-86e1-1832-3ca0efb9f5e8.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b09767f3-5177-dddf-3617-2713ab034d90</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/0dd3a64e-d884-86e1-1832-3ca0efb9f5e8.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-09-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b09767f3-5177-dddf-3617-2713ab034d90</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b09767f3-5177-dddf-3617-2713ab034d90}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/265"&gt;Inventarisnummer 265 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b097e3d2-ff5b-1184-6ceb-da7a593004c4</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:d011b8cf-1ac2-62f9-cf41-f5d502834b0d">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jakob</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Hemerik</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:350754d3-0814-03e1-e687-ee5541b99438">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Amelia</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Clijnenberg</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:b99f2dd5-dae3-739c-0c2c-de9c863d2e2b">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Sara</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Backerus</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:5c0a6d70-749e-0de8-a84a-55b5777bb30e">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Amelia</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Heemerik</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:da7bacdf-e4b2-6357-6aa4-6dcd1438e26f">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Adriaan</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Heemerik</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1727</a2a:Year>
              <a2a:Month>10</a2a:Month>
              <a2a:Day>30</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:d011b8cf-1ac2-62f9-cf41-f5d502834b0d</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:350754d3-0814-03e1-e687-ee5541b99438</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:b99f2dd5-dae3-739c-0c2c-de9c863d2e2b</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:5c0a6d70-749e-0de8-a84a-55b5777bb30e</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:da7bacdf-e4b2-6357-6aa4-6dcd1438e26f</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1727-10-30</a2a:From>
              <a2a:To>1727-10-30</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1727</a2a:Year>
              <a2a:Month>10</a2a:Month>
              <a2a:Day>30</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 249, Periode: 1726-1733</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 3 maart 1726 - 28 april 1733.</a2a:Book>
              <a2a:RegistryNumber>249</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/395c1fe3-c71d-da0f-739d-f075d8adb5bb.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b097e3d2-ff5b-1184-6ceb-da7a593004c4</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/395c1fe3-c71d-da0f-739d-f075d8adb5bb.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b097e3d2-ff5b-1184-6ceb-da7a593004c4</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b097e3d2-ff5b-1184-6ceb-da7a593004c4}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/249"&gt;Inventarisnummer 249 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b0980dea-ae64-d939-1c4a-ac0bf2680346</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:cebec3c6-1c69-9c05-e40c-a72cce9aa4d5">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jakob</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Lette</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:fc4a9ce1-4ac7-d08e-b5d8-1d87a3d915ec">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Willemtje</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Gerrits</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:bfbbf8e0-08c8-9abf-609a-eef91edbd0a2">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Anna</a2a:PersonNameFirstName>
              <a2a:PersonNamePatronym>Jochums</a2a:PersonNamePatronym>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:639366e6-7064-6432-52d2-5fc98e4dcb9a">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Abraham</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Lette</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:bc3c67f8-7d83-af34-57aa-7e6946a46a96">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Abraham</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Lette</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1684</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>18</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:cebec3c6-1c69-9c05-e40c-a72cce9aa4d5</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:fc4a9ce1-4ac7-d08e-b5d8-1d87a3d915ec</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:bfbbf8e0-08c8-9abf-609a-eef91edbd0a2</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:639366e6-7064-6432-52d2-5fc98e4dcb9a</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:bc3c67f8-7d83-af34-57aa-7e6946a46a96</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1684-01-18</a2a:From>
              <a2a:To>1684-01-18</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1684</a2a:Year>
              <a2a:Month>1</a2a:Month>
              <a2a:Day>18</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 241, Periode: 1684-1687</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 1684 - 1687.</a2a:Book>
              <a2a:RegistryNumber>241</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/6b4a8462-cf01-f2f6-496c-af4758efb8e2.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0980dea-ae64-d939-1c4a-ac0bf2680346</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/6b4a8462-cf01-f2f6-496c-af4758efb8e2.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b0980dea-ae64-d939-1c4a-ac0bf2680346</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b0980dea-ae64-d939-1c4a-ac0bf2680346}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/241"&gt;Inventarisnummer 241 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b098118f-b0ee-2469-c3e9-68b7600110ea</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:82eb6b15-e003-eb9f-6175-51b753f15203">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Neeltje</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Deetere</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:fb492e10-acd6-0ad2-5b5e-586ebecb01ea">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maria</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Viele</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:8f956f6a-d191-47b9-0126-51899818d81f">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Jacobus</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Viele</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1780</a2a:Year>
              <a2a:Month>5</a2a:Month>
              <a2a:Day>14</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:82eb6b15-e003-eb9f-6175-51b753f15203</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:fb492e10-acd6-0ad2-5b5e-586ebecb01ea</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:8f956f6a-d191-47b9-0126-51899818d81f</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1780-05-14</a2a:From>
              <a2a:To>1780-05-14</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1780</a2a:Year>
              <a2a:Month>5</a2a:Month>
              <a2a:Day>14</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Hooglandsche Kerk, Deel: 253, Periode: 1767-1780</a2a:Collection>
              <a2a:Book>Dopen Hooglandsche Kerk 2 juli 1767 - 28 mei 1780.</a2a:Book>
              <a2a:RegistryNumber>253</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/de17e258-716d-0ac3-af43-596be5e78529.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b098118f-b0ee-2469-c3e9-68b7600110ea</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/de17e258-716d-0ac3-af43-596be5e78529.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2016-06-07</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b098118f-b0ee-2469-c3e9-68b7600110ea</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b098118f-b0ee-2469-c3e9-68b7600110ea}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/253"&gt;Inventarisnummer 253 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <record xmlns:a2a="http://Mindbus.nl/A2A">
      <header>
        <identifier>b09828f3-7348-5663-e05b-6a5ac6f9f9b0</identifier>
        <datestamp>2017-11-30T22:43:36Z</datestamp>
      </header>
      <metadata xmlns:a2a="http://Mindbus.nl/A2A">
        <a2a:A2A xmlns:a2a="http://Mindbus.nl/A2A" Version="1.7">
          <a2a:Person pid="Person:1d3fea7a-69fb-0e49-0206-1aa7350bf194">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Joost</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Santen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:daf86ce2-232e-2b8b-4ed4-8fa41a043099">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Maria</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Nieupoort</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:877873ff-d12b-f620-bcc0-e0529d37a380">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Cathrina</a2a:PersonNameFirstName>
              <a2a:PersonNameLastName>Nieupoort</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:acf90136-4ca7-0a1e-532e-93293556e76a">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Aalbrecht</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Santen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Person pid="Person:db9b2400-10aa-2dd4-24ff-ef9263c58648">
            <a2a:PersonName>
              <a2a:PersonNameFirstName>Adriaan</a2a:PersonNameFirstName>
              <a2a:PersonNamePrefixLastName>van</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Santen</a2a:PersonNameLastName>
            </a2a:PersonName>
            <a2a:Gender>Onbekend</a2a:Gender>
          </a2a:Person>
          <a2a:Event eid="Event1">
            <a2a:EventType>Doop</a2a:EventType>
            <a2a:EventDate>
              <a2a:Year>1682</a2a:Year>
              <a2a:Month>4</a2a:Month>
              <a2a:Day>8</a2a:Day>
            </a2a:EventDate>
            <a2a:EventPlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:EventPlace>
          </a2a:Event>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:1d3fea7a-69fb-0e49-0206-1aa7350bf194</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:daf86ce2-232e-2b8b-4ed4-8fa41a043099</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Getuige</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:877873ff-d12b-f620-bcc0-e0529d37a380</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Moeder</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:acf90136-4ca7-0a1e-532e-93293556e76a</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Kind</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:RelationEP>
            <a2a:PersonKeyRef>Person:db9b2400-10aa-2dd4-24ff-ef9263c58648</a2a:PersonKeyRef>
            <a2a:EventKeyRef>Event1</a2a:EventKeyRef>
            <a2a:RelationType>Vader</a2a:RelationType>
          </a2a:RelationEP>
          <a2a:Source>
            <a2a:SourcePlace>
              <a2a:Place>Leiden</a2a:Place>
            </a2a:SourcePlace>
            <a2a:SourceIndexDate>
              <a2a:From>1682-04-08</a2a:From>
              <a2a:To>1682-04-08</a2a:To>
            </a2a:SourceIndexDate>
            <a2a:SourceDate>
              <a2a:Year>1682</a2a:Year>
              <a2a:Month>4</a2a:Month>
              <a2a:Day>8</a2a:Day>
            </a2a:SourceDate>
            <a2a:SourceType>DTB Dopen</a2a:SourceType>
            <a2a:SourceReference>
              <a2a:Place>Leiden</a2a:Place>
              <a2a:InstitutionName>Erfgoed Leiden</a2a:InstitutionName>
              <a2a:Archive>1004</a2a:Archive>
              <a2a:Collection>Archiefnaam: Dopen NH Pieterskerk, Deel: 224, Periode: 1682-1689</a2a:Collection>
              <a2a:Book>Dopen Pieterskerk 1682 - 30 september 1689.</a2a:Book>
              <a2a:RegistryNumber>224</a2a:RegistryNumber>
            </a2a:SourceReference>
            <a2a:SourceAvailableScans>
              <a2a:Scan>
                <a2a:OrderSequenceNumber>1</a2a:OrderSequenceNumber>
                <a2a:Uri>https://images.memorix.nl/lei/thumb/640x480/8b92eb4f-330e-7b5a-a22b-f923a5c42339.jpg</a2a:Uri>
                <a2a:UriViewer>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b09828f3-7348-5663-e05b-6a5ac6f9f9b0</a2a:UriViewer>
                <a2a:UriPreview>https://images.memorix.nl/lei/thumb/250x250/8b92eb4f-330e-7b5a-a22b-f923a5c42339.jpg</a2a:UriPreview>
              </a2a:Scan>
            </a2a:SourceAvailableScans>
            <a2a:SourceLastChangeDate>2013-09-13</a2a:SourceLastChangeDate>
            <a2a:SourceDigitalOriginal>https://www.erfgoedleiden.nl/collecties/personen/zoek-op-personen/deeds/b09828f3-7348-5663-e05b-6a5ac6f9f9b0</a2a:SourceDigitalOriginal>
            <a2a:RecordGUID>{b09828f3-7348-5663-e05b-6a5ac6f9f9b0}</a2a:RecordGUID>
            <a2a:SourceRemark Key="Opmerking">
              <a2a:Value>
&lt;br/&gt;&lt;a href="/collecties/archieven/archievenoverzicht/inventaris/index/eadid/1004/inventarisnr/224"&gt;Inventarisnummer 224 van archiefnummer 1004 in Archieven&lt;/a&gt;</a2a:Value>
            </a2a:SourceRemark>
          </a2a:Source>
        </a2a:A2A>
      </metadata>
    </record>
    <resumptionToken completeListSize="2156832" cursor="0">eyJwYWdlIjoyLCJtZXRhZGF0YVByZWZpeCI6ImEyYSJ9</resumptionToken>
  </ListRecords>
</OAI-PMH>
```
</details>



# Command line
```
java -jar Parser-Core-${version}-jar-with-dependencies.jar --type [oai, url, file] --method [sax, dom4j, dom, stax, xom, xslt] --input [input] --out [out] --format [xml or json]



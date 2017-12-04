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
<details><summary>CLICK ME</summary>
<p>
```xml
<?xml version="1.0" encoding="UTF-8"?>
<OAI-PMH xmlns="http://www.openarchives.org/OAI/2.0/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.openarchives.org/OAI/2.0/ http://www.openarchives.org/OAI/2.0/OAI-PMH.xsd">
  <responseDate>2017-12-04T10:50:18Z</responseDate>
  <request verb="GetRecord" metadataPrefix="a2a" identifier="b08191b0-8e6a-cf11-b7e8-b270aef553e2">http://webservices-a2a.picturae.pro/20a181d4-c896-489f-9d16-20a3b7306b15/</request>
  <GetRecord xmlns:a2a="http://Mindbus.nl/A2A">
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
  </GetRecord>
</OAI-PMH>
```
</p>
</details>
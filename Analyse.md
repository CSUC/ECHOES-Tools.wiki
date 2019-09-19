This module analyzes the content of a source via OAI-PMH, URL or FILE through different methodologies for processing XML: SAX, DOM4J, DOM or XSLT

## Maven Dependencies
```xml
<dependency>
   <groupId>org.csuc</groupId>
   <artifactId>analyse</artifactId>
   <version>${VERSION}</version>
</dependency>
```
## Module settings

### Type
Define kind of input type to analyze:
* OAI: an OAI-PMH set
* URL: specific adress
* File: an uploaded file

### Method
Define the methodology for processing XML files
* SAX: Simple API for XML
* DOM: Document Object Model
* XSLT: Extensible Stylesheet Language Transformations

### Format
Define result format file
* XML
* JSON

### Methods usage examples

```java
Parser factory = FactoryParser.createFactory(Type(Method()));
factory.execute(URL);
factory.execute(fileOrFolder);

factory.XML(OutputStream)
factory.JSON(OutputStream)
```
```java
Parser factory = FactoryParser.createFactory(new ParserURL(new Dom4j()));
factory.execute(new URL("https://webservices.picturae.com/a2a/20a181d4-c896-489f-9d16-20a3b7306b15?verb=ListRecords&metadataPrefix=a2a");
factory.XML(System.out);
```

## Examples
### Example 1
Using an A2A file as input and generating XML result file.

<details>
 <summary>Input</summary>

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
              <a2a:PersonNamePrefixLastName>varesultn</a2a:PersonNamePrefixLastName>
              <a2a:PersonNameLastName>Geer</a2a:PersonNameLastName>
            </a2a:PersonName>https://webservices.picturae.com/a2a/6dd9fae8-767e-4c47-9c08-b931e2511472?verb=ListRecords&metadataPrefix=a2a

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
            <a2a:EventDate>https://webservices.picturae.com/a2a/6dd9fae8-767e-4c47-9c08-b931e2511472?verb=ListRecords&metadataPrefix=a2a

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
</details>

<details>
 <summary>Result</summary>

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<result>
    <node_result>
        <node name="Day" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/a2a:Day"/>
        <node name="SourceReference" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference"/>
        <node name="PersonNameLastName" count="348" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/a2a:PersonNameLastName"/>
        <node name="ListRecords" count="1" path="/*[name()='OAI-PMH']/*[name()='ListRecords']"/>
        <node name="Month" count="9" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2https://webservices.picturae.com/a2a/6dd9fae8-767e-4c47-9c08-b931e2511472?verb=ListRecords&metadataPrefix=a2a
a:A2A/a2a:Person/a2a:BirthDate/a2a:Month"/>
        <node name="Folio" count="14" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Folio"/>
        <node name="PersonNamePatronym" count="101" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/a2a:PersonNamePatronym"/>
        <node name="EventDate" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate"/>
        <node name="Day" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/a2a:Day"/>
        <node name="@metadataPrefix" count="1" path="/*[name()='OAI-PMH']/*[name()='request']/@metadataPrefix"/>
        <node name="Scan" count="90" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan"/>
        <node name="BirthDate" count="9" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate"/>
        <node name="@eid" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/@eid"/>
        <node name="SourcePlace" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourcePlace"/>
        <node name="Value" count="1" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonRemark/a2a:Value"/>
        <node name="PersonNameFirstName" count="466" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/a2a:PersonNameFirstName"/>
        <node name="Archive" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Archive"/>
        <node name="Value" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceRemark/a2a:Value"/>
        <node name="Place" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventPlace/a2a:Place"/>
        <node name="A2A" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A"/>
        <node name="header" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='header']"/>
        <node name="@verb" count="1" path="/*[name()='OAI-PMH']/*[name()='request']/@verb"/>
        <node name="SourceRemark" count="100" path="/*[name()='OAI-PMH']/*[nOutputOutputame()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceRemark"/>
        <node name="UriPreview" count="90" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:UriPreview"/>
        <node name="PersonNamePrefixLastName" count="123" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/a2a:PersonNamePrefixLastName"/>
        <node name="ReligionLiteral" count="4" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventReligion/a2a:ReligionLiteral"/>
        <node name="EventPlace" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventPlace"/>
        <node name="Year" count="9" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/a2a:Year"/>
        <node name="responseDate" count="1" path="/*[name()='OAI-PMH']/*[name()='responseDate']"/>
        <node name="Year" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/a2a:Year"/>
        <node name="PersonName" count="473" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName"/>
        <node name="Month" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/a2a:Month"/>
        <node name="Book" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Book"/>
        <node name="Source" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source"/>
        <node name="Place" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Place"/>
        <node name="OrderSequenceNumber" count="90" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:OrderSequenceNumber"/>
        <node name="EventType" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventType"/>
        <node name="Day" count="9" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/a2a:Day"/>
        <node name="To" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceIndexDate/a2a:To"/>
        <node name="@Version" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/@Version"/>
        <node name="InstitutionName" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:InstitutionName"/>
        <node name="metadata" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']"/>
        <node name="Collection" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Collection"/>
        <node name="SourceLastChangeDate" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceLastChangeDate"/>
        <node name="@completeListSize" count="1" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='resumptionToken']/@completeListSize"/>
        <node name="resumptionToken" count="1" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='resumptionToken']"/>
        <node name="RegistryNumber" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:RegistryNumber"/>
        <node name="Uri" count="90" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:Uri"/>
        <node name="@pid" count="473" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/@pid"/>
        <node name="EventReligion" count="4" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventReligion"/>
        <node name="datestamp" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='header']/*[name()='datestamp']"/>
        <node name="SourceAvailableScans" count="90" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans"/>
        <node name="@Key" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceRemark/@Key"/>
        <node name="Person" count="473" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person"/>
        <node name="RecordGUID" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:RecordGUID"/>
        <node name="SourceDate" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate"/>
        <node name="Month" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/a2a:Month"/>
        <node name="RelationEP" count="473" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP"/>
        <node name="SourceDigitalOriginal" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDigitalOriginal"/>
        <node name="PersonRemark" count="1" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonRemark"/>
        <node name="@cursor" count="1" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='resumptionToken']/@cursor"/>
        <node name="PersonKeyRef" count="473" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/a2a:PersonKeyRef"/>
        <node name="SourceIndexDate" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceIndexDate"/>
        <node name="@Key" count="1" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonRemark/@Key"/>
        <node name="RelationType" count="473" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/a2a:RelationType"/>
        <node name="UriViewer" count="90" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[nahttps://webservices.picturae.com/a2a/6dd9fae8-767e-4c47-9c08-b931e2511472?verb=ListRecords&metadataPrefix=a2a
me()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:UriViewer"/>
        <node name="request" count="1" path="/*[name()='OAI-PMH']/*[name()='request']"/>
        <node name="Gender" count="473" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Gender"/>
        <node name="Event" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event"/>
        <node name="From" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceIndexDate/a2a:From"/>
        <node name="Year" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/a2a:Year"/>
        <node name="Place" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourcePlace/a2a:Place"/>
        <node name="record" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']"/>
        <node name="identifier" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='header']/*[name()='identifier']"/>
        <node name="SourceType" count="100" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceType"/>
        <node name="EventKeyRef" count="473" path="/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/a2a:EventKeyRef"/>
    </node_result>
    <namespace_result>
        <namespaces uri="http://Mindbus.nl/A2A" prefix="a2a"/>
        <namespaces uri="http://www.openarchives.org/OAI/2.0/" prefix="ns1"/>
    </namespace_result>
</result>
```
</details>

### Example 2
Using an OAI set as input and generating JSON result file.

<details>
 <summary>Input</summary>
https://webservices.picturae.com/a2a/6dd9fae8-767e-4c47-9c08-b931e2511472?verb=ListRecords&metadataPrefix=a2a
</details>

<details>
 <summary>Result</summary>

```xml
{
  "node_result" : {
    "node" : [ {
      "name" : "a2a:OrderSequenceNumber",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:OrderSequenceNumber/text()"
    }, {
      "name" : "resumptionToken",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='resumptionToken']/text()"
    }, {
      "name" : "a2a:SourceReference",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/text()"
    }, {
      "name" : "metadata",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/text()"
    }, {
      "name" : "a2a:To",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceIndexDate/a2a:To/text()"
    }, {
      "name" : "a2a:Source",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourcePlace/a2a:Place/text()"
    }, {
      "name" : "a2a:InstitutionName",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:InstitutionName/text()"
    }, {
      "name" : "a2a:EventType",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventType/text()"
    }, {
      "name" : "a2a:Residence",
      "count" : 56836,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Residence/text()"
    }, {
      "name" : "a2a:UriViewer",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:UriViewer/text()"
    }, {
      "name" : "a2a:PersonNamePrefixLastName",
      "count" : 23677,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/a2a:PersonNamePrefixLastName/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Place/text()"
    }, {
      "name" : "a2a:A2A",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/text()"
    }, {
      "name" : "@metadataPrefix",
      "count" : 1,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/@metadataPrefix"
    }, {
      "name" : "@eid",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/@eid"
    }, {
      "name" : "a2a:SourceDigitalOriginal",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDigitalOriginal/text()"
    }, {
      "name" : "a2a:PersonNameFirstName",
      "count" : 67920,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/a2a:PersonNameFirstName/text()"
    }, {
      "name" : "a2a:Year",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/a2a:Year/text()"
    }, {
      "name" : "a2a:EventDate",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/text()"
    }, {
      "name" : "a2a:RelationType",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/a2a:RelationType/text()"
    }, {
      "name" : "a2a:Scan",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/text()"
    }, {
      "name" : "a2a:SourcePlace",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourcePlace/text()"
    }, {
      "name" : "a2a:Folio",
      "count" : 12,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Folio/text()"
    }, {
      "name" : "a2a:PersonName",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/text()"
    }, {
      "name" : "identifier",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='header']/*[name()='identifier']/text()"
    }, {
      "name" : "a2a:Year",
      "count" : 67839,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/a2a:Year/text()"
    }, {
      "name" : "a2a:SourceAvailableScans",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/text()"
    }, {
      "name" : "@verb",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/@verb"
    }, {
      "name" : "a2a:RegistryNumber",
      "count" : 1,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:RegistryNumber/text()"
    }, {
      "name" : "a2a:Year",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/a2a:Year/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 56836,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Residence/a2a:Place/text()"
    }, {
      "name" : "a2a:PersonKeyRef",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/a2a:PersonKeyRef/text()"
    }, {
      "name" : "a2a:Value",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceRemark/a2a:Value/text()"
    }, {
      "name" : "a2a:RecordGUID",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:RecordGUID/text()"
    }, {
      "name" : "a2a:Month",
      "count" : 60397,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/a2a:Month/text()"
    }, {
      "name" : "datestamp",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='header']/*[name()='datestamp']/text()"
    }, {
      "name" : "@Version",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/@Version"
    }, {
      "name" : "a2a:SourceRemark",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceRemark/text()"
    }, {
      "name" : "request",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/text()"
    }, {
      "name" : "a2a:Uri",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:Uri/text()"
    }, {
      "name" : "a2a:SourceLastChangeDate",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceLastChangeDate/text()"
    }, {
      "name" : "a2a:Person",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 67889,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthPlace/a2a:Place/text()"
    }, {
      "name" : "a2a:Archive",
      "count" : 1,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Archive/text()"
    }, {
      "name" : "@completeListSize",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='resumptionToken']/@completeListSize"
    }, {
      "name" : "a2a:Event",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/text()"
    }, {
      "name" : "a2a:BirthPlace",
      "count" : 67889,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthPlace/text()"
    }, {
      "name" : "a2a:PersonRemark",
      "count" : 56849,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonRemark/text()"
    }, {
      "name" : "a2a:Month",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/a2a:Month/text()"
    }, {
      "name" : "@pid",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/@pid"
    }, {
      "name" : "record",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/text()"
    }, {
      "name" : "header",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='header']/text()"
    }, {
      "name" : "a2a:PersonNameLastName",
      "count" : 67923,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/a2a:PersonNameLastName/text()"
    }, {
      "name" : "@Key",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceRemark/@Key"
    }, {
      "name" : "a2a:Profession",
      "count" : 20268,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Profession/text()"
    }, {
      "name" : "a2a:SourceIndexDate",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceIndexDate/text()"
    }, {
      "name" : "a2a:UriPreview",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:UriPreview/text()"
    }, {
      "name" : "a2a:Collection",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Collection/text()"
    }, {
      "name" : "responseDate",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='responseDate']/text()"
    }, {{
  "node_result" : {
    "node" : [ {
      "name" : "a2a:OrderSequenceNumber",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:OrderSequenceNumber/text()"
    }, {
      "name" : "resumptionToken",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='resumptionToken']/text()"
    }, {
      "name" : "a2a:SourceReference",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/text()"
    }, {
      "name" : "metadata",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/text()"
    }, {
      "name" : "a2a:To",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceIndexDate/a2a:To/text()"
    }, {
      "name" : "a2a:Source",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourcePlace/a2a:Place/text()"
    }, {
      "name" : "a2a:InstitutionName",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:InstitutionName/text()"
    }, {
      "name" : "a2a:EventType",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventType/text()"
    }, {
      "name" : "a2a:Residence",
      "count" : 56836,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Residence/text()"
    }, {
      "name" : "a2a:UriViewer",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:UriViewer/text()"
    }, {
      "name" : "a2a:PersonNamePrefixLastName",
      "count" : 23677,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/a2a:PersonNamePrefixLastName/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Place/text()"
    }, {
      "name" : "a2a:A2A",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/text()"
    }, {
      "name" : "@metadataPrefix",
      "count" : 1,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/@metadataPrefix"
    }, {
      "name" : "@eid",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/@eid"
    }, {
      "name" : "a2a:SourceDigitalOriginal",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDigitalOriginal/text()"
    }, {
      "name" : "a2a:PersonNameFirstName",
      "count" : 67920,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/a2a:PersonNameFirstName/text()"
    }, {
      "name" : "a2a:Year",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/a2a:Year/text()"
    }, {
      "name" : "a2a:EventDate",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/text()"
    }, {
      "name" : "a2a:RelationType",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/a2a:RelationType/text()"
    }, {
      "name" : "a2a:Scan",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/text()"
    }, {
      "name" : "a2a:SourcePlace",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourcePlace/text()"
    }, {
      "name" : "a2a:Folio",
      "count" : 12,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Folio/text()"
    }, {
      "name" : "a2a:PersonName",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/text()"
    }, {
      "name" : "identifier",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='header']/*[name()='identifier']/text()"
    }, {
      "name" : "a2a:Year",
      "count" : 67839,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/a2a:Year/text()"
    }, {
      "name" : "a2a:SourceAvailableScans",
      "count" : 11385,{
  "node_result" : {
    "node" : [ {
      "name" : "a2a:OrderSequenceNumber",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:OrderSequenceNumber/text()"
    }, {
      "name" : "resumptionToken",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='resumptionToken']/text()"
    }, {
      "name" : "a2a:SourceReference",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/text()"
    }, {
      "name" : "metadata",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/text()"
    }, {
      "name" : "a2a:To",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceIndexDate/a2a:To/text()"
    }, {
      "name" : "a2a:Source",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourcePlace/a2a:Place/text()"
    }, {
      "name" : "a2a:InstitutionName",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:InstitutionName/text()"
    }, {
      "name" : "a2a:EventType",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventType/text()"
    }, {
      "name" : "a2a:Residence",
      "count" : 56836,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Residence/text()"
    }, {
      "name" : "a2a:UriViewer",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:UriViewer/text()"
    }, {
      "name" : "a2a:PersonNamePrefixLastName",
      "count" : 23677,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/a2a:PersonNamePrefixLastName/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Place/text()"
    }, {
      "name" : "a2a:A2A",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/text()"
    }, {
      "name" : "@metadataPrefix",
      "count" : 1,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/@metadataPrefix"
    }, {
      "name" : "@eid",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/@eid"
    }, {
      "name" : "a2a:SourceDigitalOriginal",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDigitalOriginal/text()"
    }, {
      "name" : "a2a:PersonNameFirstName",
      "count" : 67920,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/a2a:PersonNameFirstName/text()"
    }, {
      "name" : "a2a:Year",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/a2a:Year/text()"
    }, {
      "name" : "a2a:EventDate",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/text()"
    }, {
      "name" : "a2a:RelationType",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/a2a:RelationType/text()"
    }, {
      "name" : "a2a:Scan",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/text()"
    }, {
      "name" : "a2a:SourcePlace",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourcePlace/text()"
    }, {
      "name" : "a2a:Folio",
      "count" : 12,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Folio/text()"
    }, {
      "name" : "a2a:PersonName",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/text()"
    }, {
      "name" : "identifier",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='header']/*[name()='identifier']/text()"
    }, {
      "name" : "a2a:Year",
      "count" : 67839,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/a2a:Year/text()"
    }, {
      "name" : "a2a:SourceAvailableScans",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/text()"
    }, {
      "name" : "@verb",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/@verb"
    }, {
      "name" : "a2a:RegistryNumber",
      "count" : 1,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:RegistryNumber/text()"
    }, {
      "name" : "a2a:Year",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/a2a:Year/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 56836,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Residence/a2a:Place/text()"
    }, {
      "name" : "a2a:PersonKeyRef",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/a2a:PersonKeyRef/text()"
    }, {
      "name" : "a2a:Value",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceRemark/a2a:Value/text()"
    }, {
      "name" : "a2a:RecordGUID",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:RecordGUID/text()"
    }, {
      "name" : "a2a:Month",
      "count" : 60397,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/a2a:Month/text()"
    }, {
      "name" : "datestamp",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='header']/*[name()='datestamp']/text()"
    }, {
      "name" : "@Version",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/@Version"
    }, {
      "name" : "a2a:SourceRemark",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceRemark/text()"
    }, {
      "name" : "request",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/text()"
    }, {
      "name" : "a2a:Uri",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:Uri/text()"
    }, {
      "name" : "a2a:SourceLastChangeDate",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceLastChangeDate/text()"
    }, {
      "name" : "a2a:Person",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 67889,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthPlace/a2a:Place/text()"
    }, {
      "name" : "a2a:Archive",
      "count" : 1,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Archive/text()"
    }, {
      "name" : "@completeListSize",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='resumptionToken']/@completeListSize"
    }, {
      "name" : "a2a:Event",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/text()"
    }, {
      "name" : "a2a:BirthPlace",
      "count" : 67889,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthPlace/text()"
    }, {
      "name" : "a2a:PersonRemark",
      "count" : 56849,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonRemark/text()"
    }, {
      "name" : "a2a:Month",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/a2a:Month/text()"
    }, {
      "name" : "@pid",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/@pid"
    }, {
      "name" : "record",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/text()"
    }, {
      "name" : "header",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='header']/text()"
    }, {
      "name" : "a2a:PersonNameLastName",
      "count" : 67923,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/a2a:PersonNameLastName/text()"
    }, {
      "name" : "@Key",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceRemark/@Key"
    }, {
      "name" : "a2a:Profession",
      "count" : 20268,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Profession/text()"
    }, {
      "name" : "a2a:SourceIndexDate",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceIndexDate/text()"
    }, {
      "name" : "a2a:UriPreview",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:UriPreview/text()"
    }, {
      "name" : "a2a:Collection",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Collection/text()"
    }, {
      "name" : "responseDate",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='responseDate']/text()"
    }, {
      "name" : "a2a:Day",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/a2a:Day/text()"
    }, {
      "name" : "a2a:Day",
      "count" : 60147,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/a2a:Day/text()"
    }, {
      "name" : "a2a:EventKeyRef",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/a2a:EventKeyRef/text()"
    }, {
      "name" : "a2a:SourceType",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceType/text()"
    }, {
      "name" : "ListRecords",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/text()"
    }, {
      "name" : "@cursor",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='resumptionToken']/@cursor"
    }, {
      "name" : "a2a:From",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceIndexDate/a2a:From/text()"
    }, {
      "name" : "a2a:Book",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Book/text()"
    }, {
      "name" : "a2a:Month",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/a2a:Month/text()"
    }, {
      "name" : "a2a:Gender",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Gender/text()"
    }, {{
  "node_result" : {
    "node" : [ {
      "name" : "a2a:OrderSequenceNumber",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:OrderSequenceNumber/text()"
    }, {
      "name" : "resumptionToken",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='resumptionToken']/text()"
    }, {
      "name" : "a2a:SourceReference",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/text()"
    }, {
      "name" : "metadata",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/text()"
    }, {
      "name" : "a2a:To",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceIndexDate/a2a:To/text()"
    }, {
      "name" : "a2a:Source",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourcePlace/a2a:Place/text()"
    }, {
      "name" : "a2a:InstitutionName",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:InstitutionName/text()"
    }, {
      "name" : "a2a:EventType",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventType/text()"
    }, {
      "name" : "a2a:Residence",
      "count" : 56836,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Residence/text()"
    }, {
      "name" : "a2a:UriViewer",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:UriViewer/text()"
    }, {
      "name" : "a2a:PersonNamePrefixLastName",
      "count" : 23677,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/a2a:PersonNamePrefixLastName/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Place/text()"
    }, {
      "name" : "a2a:A2A",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/text()"
    }, {
      "name" : "@metadataPrefix",
      "count" : 1,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/@metadataPrefix"
    }, {
      "name" : "@eid",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/@eid"
    }, {
      "name" : "a2a:SourceDigitalOriginal",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDigitalOriginal/text()"
    }, {
      "name" : "a2a:PersonNameFirstName",
      "count" : 67920,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/a2a:PersonNameFirstName/text()"
    }, {
      "name" : "a2a:Year",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/a2a:Year/text()"
    }, {
      "name" : "a2a:EventDate",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/text()"
    }, {
      "name" : "a2a:RelationType",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/a2a:RelationType/text()"
    }, {
      "name" : "a2a:Scan",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/text()"
    }, {
      "name" : "a2a:SourcePlace",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourcePlace/text()"
    }, {
      "name" : "a2a:Folio",
      "count" : 12,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Folio/text()"
    }, {
      "name" : "a2a:PersonName",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/text()"
    }, {
      "name" : "identifier",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='header']/*[name()='identifier']/text()"
    }, {
      "name" : "a2a:Year",
      "count" : 67839,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/a2a:Year/text()"
    }, {
      "name" : "a2a:SourceAvailableScans",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/text()"
    }, {
      "name" : "@verb",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/@verb"
    }, {
      "name" : "a2a:RegistryNumber",
      "count" : 1,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:RegistryNumber/text()"
    }, {
      "name" : "a2a:Year",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/a2a:Year/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 56836,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Residence/a2a:Place/text()"
    }, {
      "name" : "a2a:PersonKeyRef",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/a2a:PersonKeyRef/text()"
    }, {
      "name" : "a2a:Value",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceRemark/a2a:Value/text()"
    }, {
      "name" : "a2a:RecordGUID",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:RecordGUID/text()"
    }, {
      "name" : "a2a:Month",
      "count" : 60397,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/a2a:Month/text()"
    }, {
      "name" : "datestamp",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='header']/*[name()='datestamp']/text()"
    }, {
      "name" : "@Version",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/@Version"
    }, {
      "name" : "a2a:SourceRemark",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceRemark/text()"
    }, {
      "name" : "request",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/text()"
    }, {
      "name" : "a2a:Uri",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:Uri/text()"
    }, {
      "name" : "a2a:SourceLastChangeDate",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceLastChangeDate/text()"
    }, {
      "name" : "a2a:Person",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 67889,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthPlace/a2a:Place/text()"
    }, {
      "name" : "a2a:Archive",
      "count" : 1,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Archive/text()"
    }, {
      "name" : "@completeListSize",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='resumptionToken']/@completeListSize"
    }, {
      "name" : "a2a:Event",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/text()"
    }, {
      "name" : "a2a:BirthPlace",
      "count" : 67889,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthPlace/text()"
    }, {
      "name" : "a2a:PersonRemark",
      "count" : 56849,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonRemark/text()"
    }, {
      "name" : "a2a:Month",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/a2a:Month/text()"
    }, {
      "name" : "@pid",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/@pid"
    }, {
      "name" : "record",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/text()"
    }, {
      "name" : "header",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='header']/text()"
    }, {
      "name" : "a2a:PersonNameLastName",
      "count" : 67923,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/a2a:PersonNameLastName/text()"
    }, {
      "name" : "@Key",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceRemark/@Key"
    }, {
      "name" : "a2a:Profession",
      "count" : 20268,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Profession/text()"
    }, {
      "name" : "a2a:SourceIndexDate",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceIndexDate/text()"
    }, {
      "name" : "a2a:UriPreview",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:UriPreview/text()"
    }, {
      "name" : "a2a:Collection",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Collection/text()"
    }, {
      "name" : "responseDate",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='responseDate']/text()"
    }, {
      "name" : "a2a:Day",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/a2a:Day/text()"
    }, {
      "name" : "a2a:Day",
      "count" : 60147,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/a2a:Day/text()"
    }, {
      "name" : "a2a:EventKeyRef",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/a2a:EventKeyRef/text()"
    }, {
      "name" : "a2a:SourceType",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceType/text()"
    }, {
      "name" : "ListRecords",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/text()"
    }, {
      "name" : "@cursor",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='resumptionToken']/@cursor"
    }, {
      "name" : "a2a:From",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceIndexDate/a2a:From/text()"
    }, {
      "name" : "a2a:Book",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Book/text()"
    }, {
      "name" : "a2a:Month",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/a2a:Month/text()"
    }, {
      "name" : "a2a:Gender",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Gender/text()"
    }, {
      "name" : "a2a:BirthDate",
      "count" : 67842,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/text()"
    }, {
      "name" : "@Key",
      "count" : 56849,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonRemark/@Key"
    }, {
      "name" : "@resumptionToken",
      "count" : 113,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/@resumptionToken"
    }, {
      "name" : "a2a:Value",
      "count" : 56849,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonRemark/a2a:Value/text()"
    }, {
      "name" : "a2a:Day",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/a2a:Day/text()"
    }, {
      "name" : "a2a:SourceDate",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/text()"
    }, {
      "name" : "a2a:RelationEP",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/text()"
    } ]
  },
  "namespace_result" : {
    "namespaces" : [ {
      "node_result" : "http://Mindbus.nl/A2A",
      "prefix" : "a2a"
    }, {
      "node_result" : "http://www.openarchives.org/OAI/2.0/",
      "prefix" : "ns1"
    } ]
  }
}{
  "node_result" : {
    "node" : [ {
      "name" : "a2a:OrderSequenceNumber",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:OrderSequenceNumber/text()"
    }, {
      "name" : "resumptionToken",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='resumptionToken']/text()"
    }, {
      "name" : "a2a:SourceReference",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/text()"
    }, {
      "name" : "metadata",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/text()"
    }, {
      "name" : "a2a:To",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceIndexDate/a2a:To/text()"
    }, {
      "name" : "a2a:Source",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourcePlace/a2a:Place/text()"
    }, {
      "name" : "a2a:InstitutionName",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:InstitutionName/text()"
    }, {
      "name" : "a2a:EventType",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventType/text()"
    }, {
      "name" : "a2a:Residence",
      "count" : 56836,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Residence/text()"
    }, {
      "name" : "a2a:UriViewer",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:UriViewer/text()"
    }, {
      "name" : "a2a:PersonNamePrefixLastName",
      "count" : 23677,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/a2a:PersonNamePrefixLastName/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Place/text()"
    }, {
      "name" : "a2a:A2A",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/text()"
    }, {
      "name" : "@metadataPrefix",
      "count" : 1,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/@metadataPrefix"
    }, {
      "name" : "@eid",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/@eid"
    }, {
      "name" : "a2a:SourceDigitalOriginal",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDigitalOriginal/text()"
    }, {
      "name" : "a2a:PersonNameFirstName",
      "count" : 67920,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/a2a:PersonNameFirstName/text()"
    }, {
      "name" : "a2a:Year",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/a2a:Year/text()"
    }, {
      "name" : "a2a:EventDate",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/text()"
    }, {
      "name" : "a2a:RelationType",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/a2a:RelationType/text()"
    }, {
      "name" : "a2a:Scan",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/text()"
    }, {
      "name" : "a2a:SourcePlace",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourcePlace/text()"
    }, {
      "name" : "a2a:Folio",
      "count" : 12,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Folio/text()"
    }, {
      "name" : "a2a:PersonName",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/text()"
    }, {
      "name" : "identifier",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='header']/*[name()='identifier']/text()"
    }, {
      "name" : "a2a:Year",
      "count" : 67839,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/a2a:Year/text()"
    }, {
      "name" : "a2a:SourceAvailableScans",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/text()"
    }, {
      "name" : "@verb",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/@verb"
    }, {
      "name" : "a2a:RegistryNumber",
      "count" : 1,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:RegistryNumber/text()"
    }, {
      "name" : "a2a:Year",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/a2a:Year/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 56836,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Residence/a2a:Place/text()"
    }, {
      "name" : "a2a:PersonKeyRef",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/a2a:PersonKeyRef/text()"
    }, {
      "name" : "a2a:Value",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceRemark/a2a:Value/text()"
    }, {
      "name" : "a2a:RecordGUID",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:RecordGUID/text()"
    }, {
      "name" : "a2a:Month",
      "count" : 60397,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/a2a:Month/text()"
    }, {
      "name" : "datestamp",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='header']/*[name()='datestamp']/text()"
    }, {
      "name" : "@Version",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/@Version"
    }, {
      "name" : "a2a:SourceRemark",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceRemark/text()"
    }, {
      "name" : "request",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/text()"
    }, {
      "name" : "a2a:Uri",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:Uri/text()"
    }, {
      "name" : "a2a:SourceLastChangeDate",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceLastChangeDate/text()"
    }, {
      "name" : "a2a:Person",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 67889,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthPlace/a2a:Place/text()"
    }, {
      "name" : "a2a:Archive",
      "count" : 1,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Archive/text()"
    }, {
      "name" : "@completeListSize",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='resumptionToken']/@completeListSize"
    }, {
      "name" : "a2a:Event",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/text()"
    }, {
      "name" : "a2a:BirthPlace",
      "count" : 67889,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthPlace/text()"
    }, {
      "name" : "a2a:PersonRemark",
      "count" : 56849,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonRemark/text()"
    }, {
      "name" : "a2a:Month",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/a2a:Month/text()"
    }, {
      "name" : "@pid",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/@pid"
    }, {
      "name" : "record",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/text()"
    }, {
      "name" : "header",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='header']/text()"
    }, {
      "name" : "a2a:PersonNameLastName",
      "count" : 67923,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/a2a:PersonNameLastName/text()"
    }, {
      "name" : "@Key",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceRemark/@Key"
    }, {
      "name" : "a2a:Profession",
      "count" : 20268,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Profession/text()"
    }, {
      "name" : "a2a:SourceIndexDate",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceIndexDate/text()"
    }, {
      "name" : "a2a:UriPreview",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:UriPreview/text()"
    }, {
      "name" : "a2a:Collection",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Collection/text()"
    }, {
      "name" : "responseDate",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='responseDate']/text()"
    }, {
      "name" : "a2a:Day",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/a2a:Day/text()"
    }, {
      "name" : "a2a:Day",
      "count" : 60147,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/a2a:Day/text()"
    }, {
      "name" : "a2a:EventKeyRef",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/a2a:EventKeyRef/text()"
    }, {
      "name" : "a2a:SourceType",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceType/text()"
    }, {
      "name" : "ListRecords",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/text()"
    }, {
      "name" : "@cursor",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='resumptionToken']/@cursor"
    }, {
      "name" : "a2a:From",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceIndexDate/a2a:From/text()"
    }, {
      "name" : "a2a:Book",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Book/text()"
    }, {
      "name" : "a2a:Month",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/a2a:Month/text()"
    }, {
      "name" : "a2a:Gender",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Gender/text()"
    }, {
      "name" : "a2a:BirthDate",
      "count" : 67842,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/text()"
    }, {
      "name" : "@Key",
      "count" : 56849,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonRemark/@Key"{
  "node_result" : {
    "node" : [ {
      "name" : "a2a:OrderSequenceNumber",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:OrderSequenceNumber/text()"
    }, {
      "name" : "resumptionToken",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='resumptionToken']/text()"
    }, {
      "name" : "a2a:SourceReference",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/text()"
    }, {
      "name" : "metadata",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/text()"
    }, {
      "name" : "a2a:To",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceIndexDate/a2a:To/text()"
    }, {
      "name" : "a2a:Source",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourcePlace/a2a:Place/text()"
    }, {
      "name" : "a2a:InstitutionName",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:InstitutionName/text()"
    }, {
      "name" : "a2a:EventType",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventType/text()"
    }, {
      "name" : "a2a:Residence",
      "count" : 56836,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Residence/text()"
    }, {
      "name" : "a2a:UriViewer",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:UriViewer/text()"
    }, {
      "name" : "a2a:PersonNamePrefixLastName",
      "count" : 23677,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/a2a:PersonNamePrefixLastName/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Place/text()"
    }, {
      "name" : "a2a:A2A",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/text()"
    }, {
      "name" : "@metadataPrefix",
      "count" : 1,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/@metadataPrefix"
    }, {
      "name" : "@eid",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/@eid"
    }, {
      "name" : "a2a:SourceDigitalOriginal",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDigitalOriginal/text()"
    }, {
      "name" : "a2a:PersonNameFirstName",
      "count" : 67920,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/a2a:PersonNameFirstName/text()"
    }, {
      "name" : "a2a:Year",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/a2a:Year/text()"
    }, {
      "name" : "a2a:EventDate",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/text()"
    }, {
      "name" : "a2a:RelationType",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/a2a:RelationType/text()"
    }, {
      "name" : "a2a:Scan",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/text()"
    }, {
      "name" : "a2a:SourcePlace",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourcePlace/text()"
    }, {
      "name" : "a2a:Folio",
      "count" : 12,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Folio/text()"
    }, {
      "name" : "a2a:PersonName",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/text()"
    }, {
      "name" : "identifier",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='header']/*[name()='identifier']/text()"
    }, {
      "name" : "a2a:Year",
      "count" : 67839,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/a2a:Year/text()"
    }, {
      "name" : "a2a:SourceAvailableScans",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/text()"
    }, {
      "name" : "@verb",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/@verb"
    }, {
      "name" : "a2a:RegistryNumber",
      "count" : 1,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:RegistryNumber/text()"
    }, {
      "name" : "a2a:Year",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/a2a:Year/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 56836,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Residence/a2a:Place/text()"
    }, {
      "name" : "a2a:PersonKeyRef",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/a2a:PersonKeyRef/text()"
    }, {
      "name" : "a2a:Value",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceRemark/a2a:Value/text()"
    }, {
      "name" : "a2a:RecordGUID",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:RecordGUID/text()"
    }, {
      "name" : "a2a:Month",
      "count" : 60397,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/a2a:Month/text()"
    }, {
      "name" : "datestamp",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='header']/*[name()='datestamp']/text()"
    }, {
      "name" : "@Version",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/@Version"
    }, {
      "name" : "a2a:SourceRemark",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceRemark/text()"
    }, {
      "name" : "request",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/text()"
    }, {
      "name" : "a2a:Uri",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:Uri/text()"
    }, {
      "name" : "a2a:SourceLastChangeDate",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceLastChangeDate/text()"
    }, {
      "name" : "a2a:Person",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 67889,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthPlace/a2a:Place/text()"
    }, {
      "name" : "a2a:Archive",
      "count" : 1,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Archive/text()"
    }, {
      "name" : "@completeListSize",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='resumptionToken']/@completeListSize"
    }, {
      "name" : "a2a:Event",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/text()"
    }, {
      "name" : "a2a:BirthPlace",
      "count" : 67889,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthPlace/text()"
    }, {
      "name" : "a2a:PersonRemark",
      "count" : 56849,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonRemark/text()"
    }, {
      "name" : "a2a:Month",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/a2a:Month/text()"
    }, {
      "name" : "@pid",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/@pid"
    }, {
      "name" : "record",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/text()"
    }, {
      "name" : "header",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='header']/text()"
    }, {
      "name" : "a2a:PersonNameLastName",
      "count" : 67923,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/a2a:PersonNameLastName/text()"
    }, {
      "name" : "@Key",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceRemark/@Key"
    }, {
      "name" : "a2a:Profession",
      "count" : 20268,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Profession/text()"
    }, {
      "name" : "a2a:SourceIndexDate",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceIndexDate/text()"
    }, {
      "name" : "a2a:UriPreview",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:UriPreview/text()"
    }, {
      "name" : "a2a:Collection",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Collection/text()"
    }, {
      "name" : "responseDate",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='responseDate']/text()"
    }, {
      "name" : "a2a:Day",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/a2a:Day/text()"
    }, {
      "name" : "a2a:Day",
      "count" : 60147,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/a2a:Day/text()"
    }, {
      "name" : "a2a:EventKeyRef",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/a2a:EventKeyRef/text()"
    }, {
      "name" : "a2a:SourceType",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceType/text()"
    }, {
      "name" : "ListRecords",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/text()"
    }, {
      "name" : "@cursor",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='resumptionToken']/@cursor"
    }, {
      "name" : "a2a:From",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceIndexDate/a2a:From/text()"
    }, {
      "name" : "a2a:Book",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Book/text()"
    }, {
      "name" : "a2a:Month",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/a2a:Month/text()"
    }, {
      "name" : "a2a:Gender",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Gender/text()"
    }, {
      "name" : "a2a:BirthDate",
      "count" : 67842,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/text()"
    }, {
      "name" : "@Key",
      "count" : 56849,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonRemark/@Key"
    }, {
      "name" : "@resumptionToken",
      "count" : 113,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/@resumptionToken"
    }, {
      "name" : "a2a:Value",
      "count" : 56849,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonRemark/a2a:Value/text()"
    }, {
      "name" : "a2a:Day",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/a2a:Day/text()"
    }, {
      "name" : "a2a:SourceDate",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/text()"
    }, {
      "name" : "a2a:RelationEP",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/text()"
    } ]
  },
  "namespace_result" : {
    "namespaces" : [ {
      "node_result" : "http://Mindbus.nl/A2A",
      "prefix" : "a2a"
    }, {
      "node_result" : "http://www.openarchives.org/OAI/2.0/",
      "prefix" : "ns1"
    } ]
  }
}{
  "node_result" : {
    "node" : [ {
      "name" : "a2a:OrderSequenceNumber",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:OrderSequenceNumber/text()"
    }, {
      "name" : "resumptionToken",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='resumptionToken']/text()"
    }, {
      "name" : "a2a:SourceReference",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/text()"
    }, {
      "name" : "metadata",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/text()"
    }, {
      "name" : "a2a:To",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceIndexDate/a2a:To/text()"
    }, {
      "name" : "a2a:Source",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourcePlace/a2a:Place/text()"
    }, {
      "name" : "a2a:InstitutionName",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:InstitutionName/text()"
    }, {
      "name" : "a2a:EventType",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventType/text()"
    }, {
      "name" : "a2a:Residence",
      "count" : 56836,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Residence/text()"
    }, {
      "name" : "a2a:UriViewer",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:UriViewer/text()"
    }, {
      "name" : "a2a:PersonNamePrefixLastName",
      "count" : 23677,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/a2a:PersonNamePrefixLastName/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Place/text()"
    }, {
      "name" : "a2a:A2A",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/text()"
    }, {
      "name" : "@metadataPrefix",
      "count" : 1,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/@metadataPrefix"
    }, {
      "name" : "@eid",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/@eid"
    }, {
      "name" : "a2a:SourceDigitalOriginal",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDigitalOriginal/text()"
    }, {
      "name" : "a2a:PersonNameFirstName",
      "count" : 67920,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/a2a:PersonNameFirstName/text()"
    }, {
      "name" : "a2a:Year",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/a2a:Year/text()"
    }, {
      "name" : "a2a:EventDate",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/text()"
    }, {
      "name" : "a2a:RelationType",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/a2a:RelationType/text()"
    }, {
      "name" : "a2a:Scan",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/text()"
    }, {
      "name" : "a2a:SourcePlace",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourcePlace/text()"
    }, {
      "name" : "a2a:Folio",
      "count" : 12,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Folio/text()"
    }, {
      "name" : "a2a:PersonName",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/text()"
    }, {
      "name" : "identifier",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='header']/*[name()='identifier']/text()"
    }, {
      "name" : "a2a:Year",
      "count" : 67839,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/a2a:Year/text()"
    }, {
      "name" : "a2a:SourceAvailableScans",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/text()"
    }, {
      "name" : "@verb",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/@verb"
    }, {
      "name" : "a2a:RegistryNumber",
      "count" : 1,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:RegistryNumber/text()"
    }, {
      "name" : "a2a:Year",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/a2a:Year/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 56836,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Residence/a2a:Place/text()"
    }, {
      "name" : "a2a:PersonKeyRef",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/a2a:PersonKeyRef/text()"
    }, {
      "name" : "a2a:Value",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceRemark/a2a:Value/text()"
    }, {
      "name" : "a2a:RecordGUID",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:RecordGUID/text()"
    }, {
      "name" : "a2a:Month",
      "count" : 60397,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/a2a:Month/text()"
    }, {
      "name" : "datestamp",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='header']/*[name()='datestamp']/text()"
    }, {
      "name" : "@Version",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/@Version"
    }, {
      "name" : "a2a:SourceRemark",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceRemark/text()"
    }, {
      "name" : "request",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/text()"
    }, {
      "name" : "a2a:Uri",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:Uri/text()"
    }, {
      "name" : "a2a:SourceLastChangeDate",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceLastChangeDate/text()"
    }, {
      "name" : "a2a:Person",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 67889,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthPlace/a2a:Place/text()"
    }, {
      "name" : "a2a:Archive",
      "count" : 1,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Archive/text()"
    }, {
      "name" : "@completeListSize",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='resumptionToken']/@completeListSize"
    }, {
      "name" : "a2a:Event",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/text()"
    }, {
      "name" : "a2a:BirthPlace",
      "count" : 67889,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthPlace/text()"
    }, {
      "name" : "a2a:PersonRemark",
      "count" : 56849,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonRemark/text()"
    }, {
      "name" : "a2a:Month",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/a2a:Month/text()"
    }, {
      "name" : "@pid",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/@pid"
    }, {
      "name" : "record",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/text()"
    }, {
      "name" : "header",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='header']/text()"
    }, {
      "name" : "a2a:PersonNameLastName",
      "count" : 67923,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/a2a:PersonNameLastName/text()"
    }, {
      "name" : "@Key",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceRemark/@Key"
    }, {
      "name" : "a2a:Profession",
      "count" : 20268,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Profession/text()"
    }, {
      "name" : "a2a:SourceIndexDate",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceIndexDate/text()"
    }, {
      "name" : "a2a:UriPreview",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:UriPreview/text()"
    }, {
      "name" : "a2a:Collection",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Collection/text()"
    }, {
      "name" : "responseDate",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='responseDate']/text()"
    }, {
      "name" : "a2a:Day",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/a2a:Day/text()"
    }, {
      "name" : "a2a:Day",
      "count" : 60147,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/a2a:Day/text()"
    }, {
      "name" : "a2a:EventKeyRef",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/a2a:EventKeyRef/text()"
    }, {
      "name" : "a2a:SourceType",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceType/text()"
    }, {
      "name" : "ListRecords",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/text()"
    }, {
      "name" : "@cursor",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='resumptionToken']/@cursor"
    }, {
      "name" : "a2a:From",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceIndexDate/a2a:From/text()"
    }, {
      "name" : "a2a:Book",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Book/text()"
    }, {
      "name" : "a2a:Month",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/a2a:Month/text()"
    }, {
      "name" : "a2a:Gender",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Gender/text()"
    }, {
      "name" : "a2a:BirthDate",
      "count" : 67842,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/text()"
    }, {
      "name" : "@Key",
      "count" : 56849,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonRemark/@Key"
    }, {
      "name" : "@resumptionToken",
      "count" : 113,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/@resumptionToken"
    }, {
      "name" : "a2a:Value",
      "count" : 56849,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonRemark/a2a:Value/text()"
    }, {
      "name" : "a2a:Day",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/a2a:Day/text()"
    }, {
      "name" : "a2a:SourceDate",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/text()"
    }, {
      "name" : "a2a:RelationEP",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/text()"
    } ]
  },
  "namespace_result" : {
    "namespaces" : [ {
      "node_result" : "http://Mindbus.nl/A2A",
      "prefix" : "a2a"
    }, {
      "node_result" : "http://www.openarchives.org/OAI/2.0/",
      "prefix" : "ns1"
    } ]
  }
}
    }, {
      "name" : "@resumptionToken",
      "count" : 113,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/@resumptionToken"
    }, {
      "name" : "a2a:Value",
      "count" : 56849,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonRemark/a2a:Value/text()"
    }, {
      "name" : "a2a:Day",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/a2a:Day/text()"
    }, {
      "name" : "a2a:SourceDate",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/text()"
    }, {
      "name" : "a2a:RelationEP",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/text()"
    } ]
  },
  "namespace_result" : {
    "namespaces" : [ {
      "node_result" : "http://Mindbus.nl/A2A",
      "prefix" : "a2a"
    }, {
      "node_result" : "http://www.openarchives.org/OAI/2.0/",
      "prefix" : "ns1"
    } ]
  }
}
      "name" : "a2a:BirthDate",
      "count" : 67842,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/text()"
    }, {
      "name" : "@Key",
      "count" : 56849,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonRemark/@Key"
    }, {
      "name" : "@resumptionToken",
      "count" : 113,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/@resumptionToken"
    }, {
      "name" : "a2a:Value",
      "count" : 56849,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonRemark/a2a:Value/text()"
    }, {
      "name" : "a2a:Day",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/a2a:Day/text()"
    }, {
      "name" : "a2a:SourceDate",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/text()"
    }, {
      "name" : "a2a:RelationEP",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/text()"
    } ]
  },
  "namespace_result" : {
    "namespaces" : [ {
      "node_result" : "http://Mindbus.nl/A2A",
      "prefix" : "a2a"
    }, {
      "node_result" : "http://www.openarchives.org/OAI/2.0/",
      "prefix" : "ns1"
    } ]
  }
}
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/text()"
    }, {
      "name" : "@verb",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/@verb"
    }, {
      "name" : "a2a:RegistryNumber",
      "count" : 1,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:RegistryNumber/text()"
    }, {
      "name" : "a2a:Year",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/a2a:Year/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 56836,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Residence/a2a:Place/text()"
    }, {
      "name" : "a2a:PersonKeyRef",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/a2a:PersonKeyRef/text()"
    }, {
      "name" : "a2a:Value",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceRemark/a2a:Value/text()"
    }, {
      "name" : "a2a:RecordGUID",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:RecordGUID/text()"
    }, {
      "name" : "a2a:Month",
      "count" : 60397,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/a2a:Month/text()"
    }, {
      "name" : "datestamp",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='header']/*[name()='datestamp']/text()"
    }, {
      "name" : "@Version",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/@Version"
    }, {
      "name" : "a2a:SourceRemark",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceRemark/text()"
    }, {
      "name" : "request",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/text()"
    }, {
      "name" : "a2a:Uri",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:Uri/text()"
    }, {
      "name" : "a2a:SourceLastChangeDate",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceLastChangeDate/text()"
    }, {
      "name" : "a2a:Person",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/text()"
    }, {
      "name" : "a2a:Place",
      "count" : 67889,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthPlace/a2a:Place/text()"
    }, {
      "name" : "a2a:Archive",
      "count" : 1,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Archive/text()"
    }, {
      "name" : "@completeListSize",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='resumptionToken']/@completeListSize"
    }, {
      "name" : "a2a:Event",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/text()"
    }, {
      "name" : "a2a:BirthPlace",
      "count" : 67889,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthPlace/text()"
    }, {
      "name" : "a2a:PersonRemark",
      "count" : 56849,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonRemark/text()"
    }, {
      "name" : "a2a:Month",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/a2a:Month/text()"
    }, {
      "name" : "@pid",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/@pid"
    }, {
      "name" : "record",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/text()"
    }, {
      "name" : "header",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='header']/text()"
    }, {
      "name" : "a2a:PersonNameLastName",
      "count" : 67923,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonName/a2a:PersonNameLastName/text()"
    }, {
      "name" : "@Key",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceRemark/@Key"
    }, {
      "name" : "a2a:Profession",
      "count" : 20268,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Profession/text()"
    }, {
      "name" : "a2a:SourceIndexDate",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceIndexDate/text()"
    }, {
      "name" : "a2a:UriPreview",
      "count" : 11385,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceAvailableScans/a2a:Scan/a2a:UriPreview/text()"
    }, {
      "name" : "a2a:Collection",
      "count" : 11386,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Collection/text()"
    }, {
      "name" : "responseDate",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='responseDate']/text()"
    }, {
      "name" : "a2a:Day",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/a2a:Day/text()"
    }, {
      "name" : "a2a:Day",
      "count" : 60147,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/a2a:Day/text()"
    }, {
      "name" : "a2a:EventKeyRef",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/a2a:EventKeyRef/text()"
    }, {
      "name" : "a2a:SourceType",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceType/text()"
    }, {
      "name" : "ListRecords",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/text()"
    }, {
      "name" : "@cursor",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='resumptionToken']/@cursor"
    }, {
      "name" : "a2a:From",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceIndexDate/a2a:From/text()"
    }, {
      "name" : "a2a:Book",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Book/text()"
    }, {
      "name" : "a2a:Month",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/a2a:Month/text()"
    }, {
      "name" : "a2a:Gender",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Gender/text()"
    }, {
      "name" : "a2a:BirthDate",
      "count" : 67842,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/text()"
    }, {
      "name" : "@Key",
      "count" : 56849,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonRemark/@Key"
    }, {
      "name" : "@resumptionToken",
      "count" : 113,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/@resumptionToken"
    }, {
      "name" : "a2a:Value",
      "count" : 56849,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonRemark/a2a:Value/text()"
    }, {
      "name" : "a2a:Day",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/a2a:Day/text()"
    }, {
      "name" : "a2a:SourceDate",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/text()"
    }, {
      "name" : "a2a:RelationEP",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/text()"
    } ]
  },
  "namespace_result" : {
    "namespaces" : [ {
      "node_result" : "http://Mindbus.nl/A2A",
      "prefix" : "a2a"
    }, {
      "node_result" : "http://www.openarchives.org/OAI/2.0/",
      "prefix" : "ns1"
    } ]
  }
}
      "name" : "a2a:Day",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Event/a2a:EventDate/a2a:Day/text()"
    }, {
      "name" : "a2a:Day",
      "count" : 60147,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/a2a:Day/text()"
    }, {
      "name" : "a2a:EventKeyRef",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/a2a:EventKeyRef/text()"
    }, {
      "name" : "a2a:SourceType",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceType/text()"
    }, {
      "name" : "ListRecords",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/text()"
    }, {
      "name" : "@cursor",
      "count" : 114,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='resumptionToken']/@cursor"
    }, {
      "name" : "a2a:From",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceIndexDate/a2a:From/text()"
    }, {
      "name" : "a2a:Book",
      "count" : 11400,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceReference/a2a:Book/text()"
    }, {
      "name" : "a2a:Month",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/a2a:Month/text()"
    }, {
      "name" : "a2a:Gender",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:Gender/text()"
    }, {
      "name" : "a2a:BirthDate",
      "count" : 67842,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:BirthDate/text()"
    }, {
      "name" : "@Key",
      "count" : 56849,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonRemark/@Key"
    }, {
      "name" : "@resumptionToken",
      "count" : 113,
      "path" : "/*[name()='OAI-PMH']/*[name()='request']/@resumptionToken"
    }, {
      "name" : "a2a:Value",
      "count" : 56849,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Person/a2a:PersonRemark/a2a:Value/text()"
    }, {
      "name" : "a2a:Day",
      "count" : 9,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/a2a:Day/text()"
    }, {
      "name" : "a2a:SourceDate",
      "count" : 11,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:Source/a2a:SourceDate/text()"
    }, {
      "name" : "a2a:RelationEP",
      "count" : 67925,
      "path" : "/*[name()='OAI-PMH']/*[name()='ListRecords']/*[name()='record']/*[name()='metadata']/a2a:A2A/a2a:RelationEP/text()"
    } ]
  },
  "namespace_result" : {
    "namespaces" : [ {
      "node_result" : "http://Mindbus.nl/A2A",
      "prefix" : "a2a"
    }, {
      "node_result" : "http://www.openarchives.org/OAI/2.0/",
      "prefix" : "ns1"
    } ]
  }
}
```
</details>

## Usage

### Command line
```
Usage: 
 --hdfs                                   : hdfs (default: false)
 --hdfs-home VAL                          : hdfs-home (default: /user/hdfs/echoes)
 --hdfs-uri VAL                           : hdfs-uri (default: hdfs://localhost:54310)
 --hdfs-user VAL                          : hdfs-user (default: hdfs)
 -f (--format) [xml | json]               : format out (default: xml)
 -i (--input) VAL                         : file, oai or url input
 -m (--method) [sax | dom4j | dom | xslt] : choice method
 -o (--out) PATH                          : out
 -t (--type) [oai | url | file]           : choice type
```

### GUI
![Screen1](https://github.com/CSUC/ECHOES-Tools/blob/master/background-information/analyse1.png)
Screen1: Jobs list

![Screen2](https://github.com/CSUC/ECHOES-Tools/blob/master/background-information/analyse2.png)
Screen2: New job form

![Screen3](https://github.com/CSUC/ECHOES-Tools/blob/master/background-information/analyse3.png)
Screen: Result page

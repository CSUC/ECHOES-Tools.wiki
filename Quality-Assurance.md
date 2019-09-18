This module allow to review input data quality thow tree steps process.

![Quality](https://github.com/CSUC/ECHOES-Tools/blob/master/background-information/QualityAssurace.png)

1. Schema
   * Review EDM schema
   * Uses jibx [(**corelib-edm-definitions** external)](http://www.europeana.eu/schemas/edm/EDM.xsd) to validate objects
   * Only valid inputs can continue to step 2.
2. Sematinc
   * Structural validation 
   * Uses [Schematron](http://schematron.com/)
   * Only valid inputs can continue to step 3.
3. Content
   * Review metadata fields values according to a configurable specification. Result can be:
      * OK: valid record
      * Error: invalid record
      * Warning: partial valid record
      * Info: valid items  

## Maven Dependencies
```xml
<dependency>
   <groupId>org.csuc</groupId>
   <artifactId>quality</artifactId>
   <version>${VERSION}</version>
</dependency>
```

## Module settings

Need to define a RDFXML file containing EDM records from Transformation module.

## Examples
### Example 1

<details>
 <summary>Input</summary>

```xml
EDM transformed job to RDFXML file.
```
</details>
<details>
 <summary>Results</summary>

```xml
If any error is found an excel file will be generated. 
Else the job will be available to download.
```
</details>

## Command line



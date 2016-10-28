## The envelope pattern is a data modeling pattern 

In the Envelope Pattern, core content and headers are kept separate. For the Data Hub Framework in particular, the purposes and subsets of data are generally:

*Staging DB Documents*
* Headers:  metadata about how data sources were ingested to Staging. 
  * Ingest timestamp
  * Data source
  * Batch job or external manifest identifier associated with the batch
  * Data type
  * validation or data quality issues detected
  * URI of a binary document if this (XML/JSON) document is associated with a binary
* Content: the raw content ingested, typically unchanged other than to convert text formats to XML, JSON or RDF
* Triples: any semantic triples extracted to support joins, SPARQL queries or OWL-based reasoning

*Final DB Documents* (Harmonized Documents)
* Headers
  * Sometimes, headers includes key fields that are in a standard format to be indexed, faceted or exposed as SQL Views
  * Data in a standard format (e.g. if dates in the Content section are not in XML form, but they must be indexed as compliant XML dates)
  * Derived data not in the content (e.g. if an household of people does not materialize the person count in the household it may go in the headers section)
  * Original data - if the content section is reformatted to be useful and standardized, the original data values may be tracked in Headers
  * Prior or secondary data - in an MDM system, alternate names or values that are not part of the "master" or "golden" record may be tracked here

* Triples - this is the place to project RDF-like semantic triples so the triple data can be queried via SPARQL, subject to OWL ontologies, or used as Linked Open Data. This amounts to adding a "semantic layer" on top of the core documents that expose certain data through this mechanism. 

Example:

```
<envelope xmlns="http://marklogic.com/data-hub/envelope">
  <headers>
    <first-name xmlns="">harvey</first-name>
    <last-name xmlns="">williams</last-name>
    <zip>54301</zip>
    <ssn xmlns="">222-33-4444</ssn>
  </headers>
  <triples>
  </triples>
  <content>
    <identity xmlns="http://marklogic.com/ps/ident">
      <modifiedDate>2013-09-24T14:03:30.469642-04:00</modifiedDate>
      <versionNumber>1</versionNumber>
      <name>
        <givenName>harvey</givenName>
        <familyName>williams</familyName>
        <fullName>harvy williams</fullName>
      </name>
      <addr>
        <addr-state>WI</addr-state>
        <addr-city>GREEN BAY</addr-city>
        <addr-postalCode>54301</addr-postalCode>
        <addr-streetAddressLine>1277 MARSHALL STREET</addr-streetAddressLine>
      </addr>
    </identity>
  </content>
</envelope>
```
 
In this example, first name, last name, zip and SSN have been standardized in a system where content records may vary in their representation of this data. There are no triples. The content section contains a joined master record from multiple source records, where the Address has been directly materialized into the overall record to allow easy search and XSLT transform, and serving data via REST.
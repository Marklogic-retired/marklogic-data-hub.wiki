We use plugin modules within Flows to transform certain parts of the envelope.

# The Plugin Types

## Content Plugin
A content plugin is responsible for transforming input data into a normalized or canonical format to store in the final document(s).

### Module format
A content plugin must be defined as an xquery module with the following format:

```xquery
xquery version "1.0-ml";

module namespace plugin = "http://marklogic.com/hub-in-a-box/plugins/content";

declare option xdmp:mapping "false";

(:~
 : Create Content Plugin
 :
 : @param id       - the identifier returned by the collector
 : @param content  - your final content
 : @param headers  - a sequence of header elements
 : @param triples  - a sequence of triples
 : @param $options - a map containing options. Options are sent from Java
 :
 : @return - your transformed content as an element
 :)
declare function plugin:create-content(
  $id as xs:string,
  $content as element()?,
  $headers as element()*,
  $triples as element()*,
  $options as map:map) as element()?
{
  (: return your content here :)
  ()
};
```

## Headers Plugin
A headers plugin is responsible for extracting header items from the content. This is useful for normalizing common fields (hire-date, last-updated, etc). MarkLogic can be configured to index these items for better querying of data.

### Module format
A headers plugin must be defined as an xquery module with the following format:

```xquery
xquery version "1.0-ml";

module namespace plugin = "http://marklogic.com/hub-in-a-box/plugins/headers";

declare option xdmp:mapping "false";

(:~
 : Create Content Plugin
 :
 : @param id       - the identifier returned by the collector
 : @param content  - your final content
 : @param headers  - a sequence of header elements
 : @param triples  - a sequence of triples
 : @param $options - a map containing options. Options are sent from Java
 :
 : @return - zero or more header elements
 :)
declare function plugin:create-headers(
  $id as xs:string,
  $content as element()?,
  $headers as element()*,
  $triples as element()*,
  $options as map:map) as element()*
{
  (: return your headers here :)
  ()
};
```

## Triples Plugin
A triples plugin is responsible for extracting semantic triples from the source content.

### Module format
A triples plugin must be defined as an xquery module with the following format:

```xquery
xquery version "1.0-ml";

module namespace plugin = "http://marklogic.com/hub-in-a-box/plugins/triples";

declare option xdmp:mapping "false";

(:~
 : Create Triples Plugin
 :
 : @param id       - the identifier returned by the collector
 : @param content  - your final content
 : @param headers  - a sequence of header elements
 : @param triples  - a sequence of triples
 : @param $options - a map containing options. Options are sent from Java
 :
 : @return - zero or more triple elements
 :)
declare function plugin:create-triples(
  $id as xs:string,
  $content as element()?,
  $headers as element()*,
  $triples as element()*,
  $options as map:map) as element(sem:triple)*
{
  (: return your triples here :)
  ()
};
```
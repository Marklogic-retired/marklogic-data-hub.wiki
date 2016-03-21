The content plugin tells the system which data to store in the content section of the envelope. It is the first plugin to be executed when a flow is run.

A content plugin can be written in Javascript or XQuery.

### Javascript Content Plugin
```javascript
/*
 * Create Content Plugin
 *
 * @param id       - the identifier returned by the collector
 * @param content  - your final content
 * @param headers  - an array of header objects
 * @param triples  - an array of triples
 * @param options  - an object containing options. Options are sent from Java
 *
 * @return - your content
 */
function createContent(id, content, headers, triples, options) {
  // this example retrieves the staging document and returns the original content
  return cts.doc(id).xpath('/*:envelope/*:content/node()');
}

module.exports = {
  createContent: createContent
};
```

### XQuery Content Plugin
```xquery
xquery version "1.0-ml";

module namespace plugin = "http://marklogic.com/data-hub/plugins/content";

declare namespace envelope = "http://marklogic.com/data-hub/envelope";

declare option xdmp:mapping "false";

(:~
 : Create Content Plugin
 :
 : @param id       - the identifier returned by the collector
 : @param content  - your final content
 : @param headers  - a sequence of header nodes
 : @param triples  - a sequence of triples
 : @param $options - a map containing options. Options are sent from Java
 :
 : @return - your transformed content
 :)
declare function plugin:create-content(
  $id as xs:string,
  $content as node()?,
  $headers as node()*,
  $triples as sem:triple*,
  $options as map:map) as node()?
{
  (: this example retrieves the staging document and returns the original content :)
  fn:doc($id)/envelope:envelope/envelope:content/node()
};
```
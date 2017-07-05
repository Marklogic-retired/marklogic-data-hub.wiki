We use plugin modules within Flows to transform certain parts of the envelope.

# The Plugin Types

## Collector Plugin
A collector plugin is responsible for returning a list of items to work on. This plugin is only run for Harmonize Flows. Harmonize flows run on a batch of items. The ids returned from this plugin are the things that get worked on. **This plugin runs in query mode.**

#### Module Format
A collector plugin must be defined as an xquery module with the following format:

```xquery
xquery version "1.0-ml";

module namespace plugin = "http://marklogic.com/data-hub/plugins";

declare option xdmp:mapping "false";

(:~
 : Collect IDs plugin
 :
 : @param $options - a map containing options. Options are sent from Java
 :
 : @return - a sequence of ids or uris
 :)
declare function plugin:collect(
  $options as map:map) as xs:string*
{
  cts:uris((), (), cts:true-query())
};
```

or an javascript plugin with this format: 
```javascript
/*
 * Collect IDs plugin
 *
 * @param options - a map containing options. Options are sent from Java
 *
 * @return - an array of ids or uris
 */
function collect(options) {
  return cts.uris(null, null, cts.trueQuery());
}

module.exports = {
  collect: collect
};

```
## Content Plugin
A content plugin is responsible for transforming input data into a normalized or canonical format to store in the final document(s). **This plugin runs in query mode.**

#### Module format
A content plugin must be defined as an xquery module with the following format:

```xquery
xquery version "1.0-ml";

module namespace plugin = "http://marklogic.com/data-hub/plugins";

declare namespace envelope = "http://marklogic.com/data-hub/envelope";

declare option xdmp:mapping "false";

(:~
 : Create Content Plugin
 :
 : @param $id          - the identifier returned by the collector
 : @param $options     - a map containing options. Options are sent from Java
 :
 : @return - your transformed content
 :)
declare function plugin:create-content(
  $id as xs:string,
  $options as map:map) as node()?
{
  let $doc := fn:doc($id)
  return
    if ($doc/envelope:envelope) then
      $doc/envelope:envelope/envelope:content/node()
    else if ($doc/content) then
      $doc/content
    else
      $doc
};
```

or an javascript plugin with this format: 
```javascript
/*
 * Create Content Plugin
 *
 * @param id         - the identifier returned by the collector
 * @param options    - an object containing options. Options are sent from Java
 *
 * @return - your content
 */
function createContent(id, options) {
  var doc = cts.doc(id);
  var root = doc.root;

  // for xml we need to use xpath
  if (root && xdmp.nodeKind(root) === 'element') {
    return root.xpath('/*:envelope/*:content/node()');
  }
  // for json we need to return the content
  else if (root && root.content) {
    return root.content;
  }
  // for everything else
  else {
    return doc;
  }
}

module.exports = {
  createContent: createContent
};
```
## Headers Plugin
A headers plugin is responsible for extracting header items from the content. This is useful for normalizing common fields (hire-date, last-updated, etc). MarkLogic can be configured to index these items for better querying of data. **This plugin runs in query mode.**

#### Module format
A headers plugin must be defined as an xquery module with the following format:

```xquery
xquery version "1.0-ml";

module namespace plugin = "http://marklogic.com/data-hub/plugins";

declare namespace envelope = "http://marklogic.com/data-hub/envelope";

declare option xdmp:mapping "false";

(:~
 : Create Headers Plugin
 :
 : @param $id      - the identifier returned by the collector
 : @param $content - the output of your content plugin
 : @param $options - a map containing options. Options are sent from Java
 :
 : @return - zero or more header nodes
 :)
declare function plugin:create-headers(
  $id as xs:string,
  $content as node()?,
  $options as map:map) as node()*
{
  ()
};
```

or an javascript plugin with this format: 
```javascript
/*
 * Create Headers Plugin
 *
 * @param id       - the identifier returned by the collector
 * @param content  - the output of your content plugin
 * @param options  - an object containing options. Options are sent from Java
 *
 * @return - an array of header objects
 */
function createHeaders(id, content, options) {
  return [];
}

module.exports = {
  createHeaders: createHeaders
};
```

## Triples Plugin
A triples plugin is responsible for extracting semantic triples from the source content. **This plugin runs in query mode.**

#### Module format
A triples plugin must be defined as an xquery module with the following format:

```xquery
xquery version "1.0-ml";

module namespace plugin = "http://marklogic.com/data-hub/plugins";

declare namespace envelope = "http://marklogic.com/data-hub/envelope";

declare option xdmp:mapping "false";

(:~
 : Create Triples Plugin
 :
 : @param $id      - the identifier returned by the collector
 : @param $content - the output of your content plugin
 : @param $headers - the output of your headers plugin
 : @param $options - a map containing options. Options are sent from Java
 :
 : @return - zero or more triples
 :)
declare function plugin:create-triples(
  $id as xs:string,
  $content as node()?,
  $headers as node()*,
  $options as map:map) as sem:triple*
{
  ()
};
```

or an javascript plugin with this format: 
```javascript
/*
 * Create Triples Plugin
 *
 * @param id       - the identifier returned by the collector
 * @param content  - the output of your content plugin
 * @param headers  - the output of your heaaders plugin
 * @param options  - an object containing options. Options are sent from Java
 *
 * @return - an array of triples
 */
function createTriples(id, content, headers, options) {
  return [];
}

module.exports = {
  createTriples: createTriples
};
```

## Writer Plugin
A writer plugin is responsible for writing the final envelope to the database. **This plugin runs in update mode.**

#### Module format
A writer plugin must be defined as an xquery module with the following format:

```xquery
xquery version "1.0-ml";

module namespace plugin = "http://marklogic.com/data-hub/plugins";

declare option xdmp:mapping "false";

(:~
 : Writer Plugin
 :
 : @param $id       - the identifier returned by the collector
 : @param $envelope - the final envelope
 : @param $options  - a map containing options. Options are sent from Java
 :
 : @return - nothing
 :)
declare function plugin:write(
  $id as xs:string,
  $envelope as node(),
  $options as map:map) as empty-sequence()
{
  xdmp:document-insert($id, $envelope)
};
```

or an javascript plugin with this format: 
```javascript
/*~
 * Writer Plugin
 *
 * @param id       - the identifier returned by the collector
 * @param envelope - the final envelope
 * @param options  - an object options. Options are sent from Java
 *
 * @return - nothing
 */
function write(id, envelope, options) {
  xdmp.documentInsert(id, envelope);
}

module.exports = {
  write: write
};
```
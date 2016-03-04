# Design notes Jan 21

Paxton and I had some discussions about planning and also design. Here are some key ideas :
## Flow types
We would like to have three flow options of increasing complexity:
* [Supersimple](#supersimple)
* [Custom](#custom)
* [Off the rails](#off-the-rails)

### Supersimple
Supersimple would use a feature where the very presence of a plugin in a directory would imply a flow. Directory structure would be something link (names TBD):
  See the dir tree here: [Dir Tree](https://github.com/marklogic/data-hub-in-a-box/wiki/Plugin-Directory-Structure)

With super-simple, developer-users can put at most 1 plugin in each directory. The plugins will be run in the order specified. There is no need for an explicit flow. 

The egress configuration items will not be run by the flow, but will be the final step as data is extracted from the system. Order does not matter for those, and there can be multiple plugins per directory.

This is our ideal. If we can get 80% of the configuration to be supportable as supersimple (“drop and go”) we have a great tool.

### Custom
Here one would add an optional "custom-flow" directory with a single flow specification that overrides the simple flow. 

Example: You could conceivably run RDF extraction first to get triples from the Staged data, then use that RDF to assist with the content-transform, then persist the content, then do a query to derive some precomputed aggregates and build a header using those aggregates, do another RDF extract, then persist it again.
 
```
|-- Entities
    |-- Employee #this is an entity. All directories at this level are entities
        |-- input #holds input flows
            |-- employee-in 
                |-- content
                |-- headers
                |-- triples
                |-- validations
                |-- writer
            |-- entity-info
                |-- schemas
                |-- indexes            # to populate range indexes, fields etc. May help drive a join library
            |-- REST
                |-- search-options     # how to use search:search on the various raw/staged records
                |-- egress-transforms  # in rare? case when you need to serve raw data via REST
                |-- rest-extensions    # likely also rare
        |-- conform  #holds conformance flows
            |-- employee-canonicalize 
                |-- flow.xml
                |-- collector
                |-- content
                |-- headers
                |-- triples
                |-- validations
                |-- writer   #handles security and persistence
            |-- entity-info
                |-- schemas            # target schema for conformed data
                |-- indexes            # to populate range indexes, fields etc. May help drive a join library
            |-- REST
                |-- search-options     # typical, named <options> nodes describing how to search and facet
                |-- egress-transforms  # for use with /v1/document REST API (unclear how to hide/expose the envelope here) 
                |-- rest-extensions    # .xqy or .sjs per the docs for extensions. Mostly egress. Perhaps raw insert also.
          
```

### Off the rails
One could override everything, including the envelope construction itself. Standard plugins may not work properly, as the default envelope structure is different.

Two features will support this, one we have already considered and one new feature

1) Any plugin can be custom code (.js, .xqy, .xslt). This allows the “content-transform” plugin to do something completely arbitrary, such as execute other plugins in code (using a run-plugin() and lookup-plugin() function that is available).

2) An implicit envelope-building plugin, that constructs the standard envelope container that all other plugins insert into, and the ability to override this by adding some code in a “offrails-custom-envelope-override” directory (the “offrails-“ prefix perhaps suggesting to our dear users that this is not a choice to be taken lightly. Or perhaps that's too cutesy.)
    <envelope>
       <header> </header>
       <triples> <triples>
       <content> </content>
       <raw> </raw>
    </envelope>

This combination will allow the population of arbitrary content with an arbitrary content-transform, and remove the constraint that the transformed content goes into the typical envelope structure. This arbitrary code can call plugins if needed, or not.

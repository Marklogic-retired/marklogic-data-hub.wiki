Refer also to this same plugin directory structure as described in [[Three Flow Types Note]]. Reproduced here for convenience:

```
|-- Entities
    |-- employee #this is an entity. All directories at this level are entities
        |-- input #holds input flows
            |-- inputflow1  #inputflow1 is the name of a flow. all dirs at this level are flows
                |-- content
                |-- headers
                |-- triples
                |-- validations
                |-- writer

        |-- conform  #holds conformance flows
            |-- flow1 #flow1 is a conformance flow. all dirs at this level are flows
                |-- custom-flow
                |-- collector
                |-- content
                |-- headers
                |-- triples
                |-- validations
                |-- writer  #handles security and persistence
                |-- egress  #tbd
                    |-- document-transforms
                    |-- search-options
                    |-- REST-extensions
            |-- flow2   # another conform flow to create this kind of entity
                |-- ...
        |-- search-options     # typical, named <options> nodes describing how to search and facet
        |-- egress-transforms  # for use with /v1/document REST API (unclear how to hide/expose the envelope here) 
        |-- rest-extensions    # .xqy or .sjs per the docs for extensions. Mostly egress. Perhaps raw insert also.
        |-- schemas
        |-- indexes            # to populate range indexes, fields etc. May help drive a join library

```


The idea is that there will be one such directory structure per Entity Type which can contain all the input and conformance Flows needed to create these entities. Also, information about what the Entity looks like (schemas) how to index them, how to query them (egress REST services).

Ideally, we can read the indexes data and store some info in ML as a document that we can read to drive a run-time join library like 
```
   join:get-matching-URIs("c:customer", "inv:order", $query-1-restricting-customers, $query-2-restricting-orders) 
```
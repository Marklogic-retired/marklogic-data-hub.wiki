Refer also to this same plugin directory structure as described in [[Three Flow Types Note]]. Reproduced here for convenience:

```
|-- domains
    |-- employee #this is a domain. All directories at this level are domains
        |-- input #holds input flows
            |-- inputflow1 #inputflow1 is the name of a flow. all dirs at this level are flows
                |-- content
                |-- headers
                |-- triples
                |-- validations
                |-- writer

        |-- conform #holds conformance flows
            |-- flow1 #flow1 is the name of a flow. all dirs at this level are flows
                |-- custom-flow
                |-- collector
                |-- content
                |-- headers
                |-- triples
                |-- validations
                |-- writer #handles security and persistence
                |-- egress #tbd
                    |-- document-transforms
                    |-- search-options
                    |-- REST-extensions
            |-- flow2
                |-- ...
```


The idea is that there will be two such directory structures per Entity Type which describe two Flows each (one for Raw ingest to Staging, and one for Conformance transforms from Staging to Production).
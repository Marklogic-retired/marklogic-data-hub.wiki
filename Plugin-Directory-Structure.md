
Refer also to this same plugin directory structure as described in [[Three Flow Types Note]]. Reproduced here for convenience:

    - EmployeeFlow
      -- custom-flow
      -- s1-collector
      -- s2-content-transforms
      -- s3-rdf-extracts       // maybe we should refer to "triples" and not imply actual RDF format?
      -- s4-header-extracts
      -- s5-validations
      -- s6-secureAndPersist
      -- s7-egress
        -- document-transforms
        -- search-options
        -- REST-extensions


The idea is that there will be two such directory structures per Entity Type which describe two Flows each (one for Raw ingest to Staging, and one for Conformance transforms from Staging to Production).
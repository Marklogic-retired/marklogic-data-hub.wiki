### GET /entities

#### Description
- list all names of entities

#### Parameters
- none

#### Responses

##### 200 - OK 

```json
{
  "entities": [
     {"entityName": "example-entity-1"},
     {"entityName": "example-entity-2"},
     ...
  ]
}
```

##### 404 - Error

***

### GET /entities/{entity-name}

#### Description
- get all properties of the entity

#### Parameters
- entity-name:

#### Responses

##### 200 - OK

```json
{
  "entityName": "example-entity-1",
  "isSynched": "false",
  "inputFlows": [{},...],
  "conformFlows": [{},...],
}
```

##### 404 - Error

***

### PUT /entities/

#### Description
- create/update properties of the entity

#### Parameters

```json
{
  "entityName": "example-entity-1",
  "isSynched": "false",
  "inputFlowName": "sampleIngestFlow1",
  "conformFlowName": "sampleConform1",
  "pluginType": "Javascript",
  "dataFormat": "JSON"
}
```

#### Responses

##### 200 - OK

##### 404 - Error

***

### DELETE /entities/{entity-name}

#### Description
- delete entity entity

#### Parameters
- entity-name:

#### Responses

##### 200 - OK

##### 404 - Error

***

### GET /entities/{entity-name}/ingest_flow

#### Description
- get all ingest flow details for the entity

#### Parameters
- entity-name:

#### Responses

##### 200 - OK

```
{
  "ingestFlows" : [
    {
      "ingestFlowName": "ingestFlowNameSample1",
      "synched": "true",
      "treeData": {}
    },
    {
      "ingestFlowName": "ingestFlowNameSample2",
      "synched": "true",
      "treeData": {}
    },
    ...
  ]
}
```

##### 404 - Error

***

### GET /entities/{entity-name}/ingest_flow/{ingest-flow-name}

#### Description
- get flow details for the ingest flow of the entity

#### Parameters
- entity-name:
- ingest-flow-name:

#### Responses

##### 200 - OK

```
{
  "ingestFlowName": "ingestFlowNameSample1",
  "synched": "true",
  "treeData": {}
}
```

##### 404 - Error

***

### PUT /entities/{entity-name}/ingest_flow

#### Description
- create/update ingest flow

#### Parameters

```
{
  "entityName": "entityNameSample1",
  "ingestFlowName": "ingestFlowNameSample1",
  "pluginType": "XQuery",
  "dataFormat": "XML"
}
```
#### Responses

##### 200 - OK

##### 404 - Error

***

### DELETE /entities/{entity-name}/ingest_flow/{ingest-flow-name}

#### description
- delete ingest flow

#### Parameters
- entity-name:
- ingest-flow-name:

#### Responses

##### 200 - OK

##### 404 - Error

***

### POST /entities/{entity-name}/ingest_flow/{ingest-flow-name}/load_data

#### description
- load data using the ingest flow of the entity

#### Parameters
- entity-name:
- ingest-flow-name:

```json
{
  "path": "./input",
  "collections": "employees,data",
  "dataFormat": "RDF",
  "compressed": "false"
}
```

#### Responses

##### 200 - OK

```json
{
  "status": "success",
  "message": "Data loading successful."
}
```

##### 404 - Error

***

### GET /entities/{entity-name}/conformance_flow

#### Description
- get all conformance flow details for the entity

#### Parameters
- entity-name:

#### Responses

##### 200 - OK

```
{
  "conformanceFlows" : [
    {
      "conformanceFlowName": "conformanceFlowNameSample1",
      "synched": "true",
      "treeData": {}
    },
    {
      "conformanceFlowName": "conformanceFlowNameSample2",
      "synched": "true",
      "treeData": {}
    },
    ...
  ]
}
```

##### 404 - Error

***

### GET /entities/{entity-name}/conformance_flow/{conformance-flow-name}

#### Description
- get details on the conformance flow of the entity

#### Parameters
- entity-name:
- conformance-flow-name:

#### Responses

##### 200 - OK

```
{
  "conformanceFlowName": "conformanceFlowNameSample1",
  "synched": "true",
  "treeData": {}
}
```

##### 404 - Error

***

### POST /entities/{entity-name}/conformance_flow/{conformance-flow-name}/run

#### Description
- execute conformance flow of the entity

#### Parameters
- entity-name:
- conformance-flow-name:

#### Responses

##### 200 - OK

```
{
  "status": "success",
  "message": "Flow run successfully."
}
```

##### 404 - Error

***

### POST /entities/{entity-name}/conformance_flow/{conformance-flow-name}/test

#### Description
- test conformance flow of the entity

#### Parameters
- entity-name:
- conformance-flow-name:

#### Responses

##### 200 - OK

```
{
  "status": "success",
  "message": "Flow test successful."
}
```

##### 404 - Error

***

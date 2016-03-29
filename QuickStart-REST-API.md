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
},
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

#### description
- get all ingest flow details for the entity

#### params
- entity-name

#### response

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

***

### GET /entities/{entity-name}/ingest_flow/{ingest-flow-name}

#### description
- get flow details for the ingest flow of the entity

#### params
- entity-name:
- ingest-flow-name:

#### response

```
{
  "ingestFlowName": "ingestFlowNameSample1",
  "synched": "true",
  "treeData": {}
}
```

***

### PUT /entities/{entity-name}/ingest_flow

#### description
- create/update ingest flow

#### params
```
{
  "entityName": "entityNameSample1",
  "ingestFlowName": "ingestFlowNameSample1",
  "pluginType": "XQuery",
  "dataFormat": "XML"
}
```
#### response

```
Ok
```

***

### DELETE /entities/{entity-name}/ingest_flow/{ingest-flow-name}

#### description
- delete ingest flow

#### params
- entity-name:
- ingest-flow-name:

#### response

```
Ok
```

***

### GET /entities/{entity-name}/conformance_flow

#### description
- get all conformance flow details for the entity

#### params
- entity-name

#### response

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

***

### GET /entities/{entity-name}/conformance_flow/{conformance-flow-name}

#### description
- get details on the conformance flow of the entity

#### params
- entity-name:
- conformance-flow-name:

#### response

```
{
  "conformanceFlowName": "conformanceFlowNameSample1",
  "synched": "true",
  "treeData": {}
}
```

***

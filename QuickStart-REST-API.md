### GET /entities

#### params
- none

#### response

Entity List
```json
{
  "entities": [
     {"entityName": "example-entity-1"},
     {"entityName": "example-entity-2"},
     ...
  ]
}
```

### GET /entities/{entity-name}

#### params
- none

#### response

Entity List
```json
{
  "entityName": "example-entity-1",
  "isSynched": "false",
  "inputFlows": [{},...],
  "conformFlows": [{},...],
},
```

### PUT /entities/

#### params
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

#### response

```
Ok
```

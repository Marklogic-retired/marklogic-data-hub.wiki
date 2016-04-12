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
     "example-entity-1",
     "example-entity-2",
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
  "isSynched": false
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
  "entityName": "example-entity-1"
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

### GET /entities/{entity-name}/flow

#### Description
- get all flow details for the entity

#### Parameters
- entity-name:

#### Responses

##### 200 - OK

```
[
  {
    "flowName": "conformanceFlowNameSample1",
    "flowType": "conformance",
    "synched": "true"
  },
  {
    "flowName": "conformanceFlowNameSample2",
    "flowType": "input",
    "synched": "true"
  },
  ...
]
```

##### 404 - Error

***

### GET /entities/{entity-name}/flow/{flow-type}

#### Description
- get all flow details of {flow-type} for the entity

#### Parameters
- entity-name:
- flow-type:

#### Responses

##### 200 - OK

```
[
  {
    "flowName": "conformanceFlowNameSample1",
    "flowType": "conformance",
    "synched": "true"
  }
  ...
]
```

##### 404 - Error

***

### GET /entities/{entity-name}/flow/{flow-type}/{flow-name}

#### Description
- get details on the flow of the entity

#### Parameters
- entity-name:
- flow-type:
- flow-name:

#### Responses

##### 200 - OK

```
{
  "flowName": "conformanceFlowNameSample1",
  "flowType": "conformance",
  "synched": "true"
}
```

##### 404 - Error

***

### PUT /entities/{entity-name}/flow/{flow-type}

#### Description
- create/update flow

#### Parameters
- entity-name:
- flow-type:
- flow-name:

### Request Body
```
{
  "flowName": "flowNameSample1",
  "pluginType": "xquery|javascript",
  "dataFormat": "xml|json"
}
```
#### Responses

##### 200 - OK

##### 404 - Error

***

### DELETE /entities/{entity-name}/flow/{flow-type}/{flow-name}

#### description
- delete flow

#### Parameters
- entity-name:
- flow-type:
- flow-name:

#### Responses

##### 200 - OK

##### 404 - Error

***

### POSt /entities/{entity-name}/flow/{flow-type}{flow-name}/run

#### Description
- execute flow of the entity

#### Parameters
- entity-name:
- flow-type:
- flow-name:

#### Responses

##### 200 - OK

```
{
  "taskId": "122323"
}
```

##### 404 - Error

***

### POST /entities/{entity-name}/flow/{flow-type}/{flow-name}/test

#### Description
- test a flow

#### Parameters
- entity-name:
- flow-type:
- flow-name:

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

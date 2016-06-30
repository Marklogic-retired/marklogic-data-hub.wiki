### GET /entities

#### Description
- list all names of entities

#### Parameters
- none

#### Responses

##### 200 - OK 

```json
[
   "example-entity-1",
   "example-entity-2",
   ...
]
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
  "isSynched": true|false
}
```

##### 404 - No Such Entity

***

### POST /entities/

#### Description
- create/update properties of the entity

#### Parameters

```json
{
  "entityName": "example-entity-1"
}
```

#### Responses

##### 204 - NO CONTENT

##### 404 - No Such Entity

***

### DELETE /entities/{entity-name}

#### Description
- delete entity entity

#### Parameters
- entity-name:

#### Responses

##### 204 - NO CONTENT

##### 404 - No Such Entity

***

### GET /entities/{entity-name}/flows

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

##### 404 - No Such Entity

***

### GET /entities/{entity-name}/flows/{flow-type}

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

##### 404 - No Such Entity

***

### GET /entities/{entity-name}/flows/{flow-type}/{flow-name}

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

##### 404 - No Such Entity or Flow

***

### POST /entities/{entity-name}/flows/{flow-type}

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

##### 204 - NO CONTENT

##### 404 - No Such Entity

***

### DELETE /entities/{entity-name}/flows/{flow-type}/{flow-name}

#### description
- delete flow

#### Parameters
- entity-name:
- flow-type:
- flow-name:

#### Responses

##### 204 - NO CONTENT

##### 404 - No Such Entity

***

### POST /entities/{entity-name}/flows/{flow-type}{flow-name}/run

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

##### 404 - No Such Entity or Flow

##### 409 - Confict - flow hasn't been deployed.
***

### POST /entities/{entity-name}/flows/{flow-type}/{flow-name}/test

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

##### 404 - No Such Entity or Flow

***

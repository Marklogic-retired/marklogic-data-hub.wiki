
### PUT /flow_control/ingest_flow/load_data

#### description
- load data using the ingest flow of the entity

#### Parameters

```json
{
  "entityName": "sampleEntity1",
  "ingestFlowName": "sampleIngestFlow1",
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
  "taskId": "10983"
}
```

##### 404 - Error

***

### POST /control_flow/conformance_flow/run

#### Description
- execute conformance flow of the entity

#### Parameters

```json
{
  "entityName": "sampleEntityName1",
  "conformanceFlowName": "sampleConformanceFlow1"
}
```

#### Responses

##### 200 - OK

```json
{
  "taskId": "122323"
}
```

##### 404 - Error

***

### POST /control_flow/conformance_flow/test

#### Description
- test conformance flow of the entity

#### Parameters

```json
{
  "entityName": "sampleEntityName1",
  "conformanceFlowName": "sampleConformanceFlow1"
}
```

#### Responses

##### 200 - OK

```json
{
  "status": "success",
  "message": "Flow test successful."
}
```

##### 404 - Error

***

### GET /flow_control/{task-id}/wait

#### Description
- check status of a task and let it continue if not yet done.

#### Parameters
- task-id:

#### Responses

##### 200 - OK 

```json
{
  "taskId": "10056",
  "success": "false"
}
```

##### 404 - Error

```json
{
  "errorMessage": "Invalid task id"
}
```

***

### GET /flow_control/{task-id}/stop

#### Description
- check status of a task and stop it if not yet done.

#### Parameters
- task-id:

#### Responses

##### 200 - OK 

```json
{
  "taskId": "10056",
  "success": "false"
}
```

##### 404 - Error

```json
{
  "errorMessage": "Invalid task id"
}
```

***
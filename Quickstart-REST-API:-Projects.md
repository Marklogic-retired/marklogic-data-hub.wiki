## Endpoints

- GET  /projects
- POST /projects
- GET  /projects/{projectId}
- DELETE /projects/{projectId}
- POST /projects/{projectId}/login
- DELETE /projects/{projectId}/logout
- POST /projects/{projectId}/initialize
- GET  /projects/{projectId}/{environment}
- PUT /projects/{projectId}/{environment}/install
- DELETE /projects/{projectId}/{environment}/uninstall

***

### <a id="get-projects"></a>GET  /projects

### Description
- Return a list of known projects

#### Responses

##### 200 - OK
```json
[
  {
    "id": 1,
    "path": "/project"
  },
  ...
]
```

***

### POST /projects

### Description
- Create a new project description

#### Parameters
```json
{
  "path": "/project"
}
```

#### Responses

##### 201 - CREATED
```json
{
  "id": 1,
  "path": "/project"
}
```

***

### GET  /projects/{projectId}

### Description
- Gets a project description, status, etc

#### Responses

##### 200 - OK

```json
{
  "id": 1,
  "path": "/project",
  "environments": ["local", "dev", "qa", "prod"],
  "initialized": true|false
}
```

***

### DELETE /projects/{projectId}

### Description
- Removes a project from the known projects list. Doesn't actually delete anything from disk

#### Responses

##### 204 - NO CONTENT

***

### POST /projects/{projectId}/login

#### Description
- Logs the user into the projectId hub. Creates a session

#### Responses

##### 204 - NO CONTENT

##### 401 - Auth failed

***

### POST /projects/{projectId}/logout

#### Description
- Logs the user out of the projectId hub. Deletes the current session

#### Responses

##### 204 - NO CONTENT

***

### POST /projects/{projectId}/initialize

#### Description
- Initializes a Hub Project directory. This will create hub artifacts with the given settings.

#### Parameters

```json
{
  "mlHost": "localhost",
  "mlAppName": "marklogic-data-hub",

  "mlStagingAppserverName": "data-hub-STAGING",
  "mlStagingPort": "8010",
  "mlStagingDbName": "data-hub-STAGING",
  "mlStagingForestsPerHost": "4",

  "mlFinalAppserverName": "data-hub-FINAL",
  "mlFinalPort": "8011",
  "mlFinalDbName": "data-hub-FINAL",
  "mlFinalForestsPerHost": "4",

  "mlTraceAppserverName": "data-hub-TRACING",
  "mlTracePort": "8012",
  "mlTraceDbName": "data-hub-TRACING",
  "mlTraceForestsPerHost": "1",

  "mlModulesDbName": "data-hub-MODULES",
  "mlTriggersDbName": "data-hub-TRIGGERS",
  "mlSchemasDbName": "data-hub-SCHEMAS"
}
```

#### Responses

##### 200 - OK
```json
{
  "id": 1,
  "path": "/project",
  "environments": ["local", "dev", "qa", "prod"],
  "initialized": true|false
}
```

***

### GET  /projects/{projectId}/{environment}

#### Description
- Get the project's Configuration for the specified environment

#### Parameters
- none

#### Responses

##### 200 - OK

```json
{
  "environment": "local",
  "installed": true|false,
  "mlSettings": {
    "mlHost": "localhost",
    "mlAppName": "marklogic-data-hub",
    "mlStagingAppserverName": "data-hub-STAGING",
    "mlStagingPort": 8010,
    "mlStagingDbName": "data-hub-STAGING",
    "mlStagingForestsPerHost": 4,
    "mlFinalAppserverName": "data-hub-FINAL",
    "mlFinalPort": 8011,
    "mlFinalDbName": "data-hub-FINAL",
    "mlFinalForestsPerHost": 4,
    "mlTraceAppserverName": "data-hub-TRACING",
    "mlTracePort": 8012,
    "mlTraceDbName": "data-hub-TRACING",
    "mlTraceForestsPerHost": 1,
    "mlModulesDbName": "data-hub-MODULES",
    "mlTriggersDbName": "data-hub-TRIGGERS",
    "mlSchemasDbName": "data-hub-SCHEMAS"
  }
}
```

##### 404 - Error when environment is not found

***

### PUT /projects/{projectId}/{environment}/install

#### Description
- For the given environment, install/create all ML components (forests, databases, http servers, etc), if not yet installed, then deploy all modules that aren't deployed yet.

#### Parameters
- none

#### Responses

##### 204 - NO CONTENT

##### 404 - Error when environment is not found

***

### DELETE /projects/{projectId}/{environment}/uninstall

#### Description
- For the given environment, uninstall from MarkLogic

#### Parameters
- none

#### Responses

##### 204 - NO CONTENT

##### 404 - Error when environment is not found

***
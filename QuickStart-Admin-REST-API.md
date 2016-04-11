### PUT /admin/configuration

#### Description
- save configuration. The application will look for 2 free ports and assign those as either STAGING or FINAL port.

#### Parameters

```json
{
  "userName": "admin",
  "password": "password",
  "host": "localhost",
  "userPluginDirectory": "./plugins"
}
```

EDIT: I removed the ports from the above json because we will automagically choose open ports for you.

#### Responses

##### 200 - OK

##### 404 - Error

***

### GET /admin/configuration

#### Description
- get configuration from file

#### Parameters
- none

#### Responses

##### 200 - OK

```json
{
  "userName": "admin",
  "password": "password",
  "host": "localhost",
  "stagingRestPort": "8010",
  "finalRestPort": "8011",
  "userPluginDirectory": "./plugins"
}
```

##### 404 - Error

***

### GET /admin/install/status

#### Description
- check if tool is installed

#### Parameters
- none

#### Responses

##### 200 - OK

```json
{
  "status": "Yes."
}
```

##### 409 - Conflict

```json
{
  "status": "Version doesn't match the server."
}
```

##### 409 - Conflict

```json
{
  "status": "Installed on a different port."
}
```

##### 404 - Not Found.

```json
{
  "status": "Not installed."
}
```


##### 404 - Error

***

### PUT /admin/deploy

#### Description
- install/create all ML components (forests, databases, http servers, etc), if not yet installed, then deploy all modules that aren't deployed yet.

#### Parameters
- none

#### Responses

##### 200 - OK

##### 404 - Error

***

### DELETE /admin/undeploy

#### Description
- call uninstall and reset any file based configuration etc

#### Parameters
- none

#### Responses

##### 200 - OK

##### 404 - Error

***

### PUT /admin/install

#### Description
- install all ML components (forests, databases, http servers, etc)

#### Parameters
- none

#### Responses

##### 200 - OK

##### 404 - Error

***

### DELETE /admin/uninstall

#### Description
- uninstall or delete all ML components (forests, databases, http servers, etc)

#### Parameters
- none

#### Responses

##### 200 - OK

##### 404 - Error

***
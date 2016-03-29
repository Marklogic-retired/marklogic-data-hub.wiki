### POST /admin/login

#### Description
- login

#### Parameters

```json
{
  "userName": "admin",
  "password": "password"
}
```

#### Responses

##### 200 - OK

##### 404 - Error

***

### POST /admin/logout

#### Description
- logout

#### Parameters
- none

#### Responses

##### 200 - OK

##### 404 - Error

***

### PUT /admin/configure

#### Description
- save configuration

#### Parameters

```json
{
  "host": "localhost",
  "stagingRestPort": "8010",
  "finalRestPort": "8011",
  "userPluginDirectory": "./plugins"
}
```

#### Responses

##### 200 - OK

##### 404 - Error

***

### PUT /admin/deploy

#### Description
- deploy all to server

#### Parameters
- none

#### Responses

##### 200 - OK

##### 404 - Error

***

### PUT /admin/uninstall

#### Description
- uninstall all ML components (REST server etc)

#### Parameters
- none

#### Responses

##### 200 - OK

##### 404 - Error

***
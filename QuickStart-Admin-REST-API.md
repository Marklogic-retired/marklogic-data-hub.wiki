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
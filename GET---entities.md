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
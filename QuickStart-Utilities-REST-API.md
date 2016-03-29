### GET /utils/search_path

#### Description
- if relativePath is null or empty, return all root folders/path of the server.
- if relativePath is not null or empty, return all folders under that.

#### Parameters
- relativePath

#### Responses

##### 200 - OK 

```json
{
  "paths": [
     {
       "folder": "home",
       "path": "/home"
     },
     {
       "folder": "usr",
       "path": "/usr"
     },
     ...
  ]
}
```

##### 404 - Error
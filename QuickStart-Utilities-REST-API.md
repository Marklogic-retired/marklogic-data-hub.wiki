### GET /utils/search_path

#### Description
- if relativePath is null or empty, return all root folders/path of the server.
- if relativePath is not null or empty, return all folders under that.

> multiple root is applicable on windows environment where each drive corresponds to a root folder.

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
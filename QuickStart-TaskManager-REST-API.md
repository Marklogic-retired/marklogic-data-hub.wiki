### GET /task/{task-id}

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

### POST /task/{task-id}/stop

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

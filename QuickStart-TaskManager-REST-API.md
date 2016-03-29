### GET /task/{task-id}/wait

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

### GET /task/{task-id}/stop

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

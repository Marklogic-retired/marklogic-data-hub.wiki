# MarkLogic Data Hub Setup tasks
## hubUpdate
Update your DHF instance from a previous version. Run this after you update your build.gradle to point to a newer ml-data-hub plugin.
```
gradle hubUpdate
```

## hubEnableDebugging
Enable Extra Debugging within the Data Hub Framework
```
gradle hubEnableDebugging
```
---
## hubDisableDebugging
Disable Extra Debugging within the Data Hub Framework
```
gradle hubDisableDebugging
```
---
## hubEnableTracing
Enable Tracing within the Data Hub Framework
```
gradle hubEnableTracing
```
---
## hubDisableTracing
Disable Tracing within the Data Hub Framework
```
gradle hubDisableTracing
```
---
## hubInstallModules
Install the Data Hub Framework's built-in modules into MarkLogic
```
gradle hubInstallModules
```
---
## hubInfo
Print out some basic info about the Data Hub Framework config
```
gradle hubInfo
```
# MarkLogic Data Hub Scaffolding tasks
## hubInit
Initialize the current directory as a Data Hub Framework project
```
gradle hubInit
```
---
## hubCreateEntity
Create a boilerplate entity
```
gradle hubCreateEntity -PentityName=yourentityname
```
### Parameters
#### Required
entityName

---
## hubCreateInputFlow
Create an input flow
```
gradle hubCreateInputFlow -PentityName=yourentityname -PflowName=yourflowname [-PdataFormat=(xml|json)]
```
### Parameters
#### Required
entityName, flowName
#### Optional
dataFormat
#### Default Values
- dataFormat=xml or json

# MarkLogic Data Hub Flow Management tasks
## hubCreateHarmonizeFlow
Create a harmonize flow
```
gradle hubCreateHarmonizeFlow \
  -PentityName=yourentityname \
  -PflowName=yourflowname \
  -PdataFormat=(xml|json)
```
### Parameters
#### Required
entityName, flowName
#### Optional
dataFormat
#### Default Values
- dataFormat=xml or json

# MarkLogic Data Hub Flow Management tasks
## hubRunFlow
Run a harmonization flow
```
gradle hubRunFlow \
  -PentityName=yourentityname \
  -PflowName=yourflowname \
  -PbatchSize=100 \
  -PthreadCount=4 \
  -PsourceDB=data-hub-STAGING\
  -PdestDB=data-hub-FINAL \
  -PshowOptions=(true|false)
```

### Parameters
#### Required
entityName, flowName
#### Optional
- **batchSize** - the number of items to include in a batch.
- **threadCount** - the number of threads to run
- **sourceDB** - the name of the database to run against
- **destDB** - the name of the database to put harmonized results into
- **showOptions** - whether or not to print out options that were passed in to the command
#### Default Values
- batchSize=100
- threadCount=4
- sourceDB=the name of your staging db
- destDB=the name of your final db
- showOptions=false

### Passing Extra Options
You can also pass arbitrary key=value parameters to your flows. These key=value pairs will be available in the $options (xqy) or options (sjs) passed to your flows.

Simply prefix your keys with dhf:
```
gradle hubRunFlow \
  -PentityName=yourentityname \
  -PflowName=yourflowname \
  -Pdhf.myKey=myValue \
  -Pdhf.myOtherKey=myOtherValue
```

then you will get something like this in your options:
```json
  {
    "myKey": "myValue",
    "myOtherKey": "myOtherValue"
  }
```
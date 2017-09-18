Are you ready to move beyond the QuickStart?

# Using the Hub from your Java Project

If you are using gradle to manage your Java Project you can include a dependency on the Hub in your build.gradle like so:

**Gradle**

```groovy
dependencies {
   compile 'com.marklogic:marklogic-data-hub:2.0.0-rc.2'
}
```

**Maven**

```xml
<dependency>
  <groupId>com.marklogic</groupId>
  <artifactId>marklogic-data-hub</artifactId>
  <version>2.0.0-rc.2</version>
  <type>pom</type>
</dependency>
```

**Ivy**

```xml
<dependency org='com.marklogic' name='marklogic-data-hub' rev='2.0.0-rc.2'>
  <artifact name='$AID' ext='pom'></artifact>
</dependency>
```

# Using gradle to manage the Hub

The Data Hub Framework allows you to fully manage everything from gradle. An initialized Hub project includes the ml-data-hub gradle plugin in build.gradle for this purpose. To see all the available commands simply run:

```bash
gradle tasks
```

Or you can view the list of [All ml-gradle Tasks](https://github.com/marklogic-community/ml-gradle/wiki/All-tasks) on the ml-gradle github wiki.

Here are some common Tasks:
- Install the Hub: `gradle mlDeploy`
- Deploy your Plugins and modules: `gradle mlLoadModules`
- Uninstall the Hub: `gradle mlUndeploy`
- Watch your plugins dir for changes and auto-deploy: `gradle mlWatch`

## Customizing the MarkLogic configuration

The marklogic-config folder holds sub-folders containing JSON files. These files are used by ml-gradle to configure MarkLogic Server.

Each of the sub-folders maps to a configurable item in the manage API. If you need an example of what one of these files looks like you can see the list of fields in the [REST API docs](https://docs.marklogic.com/REST/management). Simply browse to the appropriate item's properties (GET) link. For example, [here is the link for databases.](https://docs.marklogic.com/REST/GET/manage/v2/databases/[id-or-name]/properties) Simply scroll down to the Usage section at the end for a list of all the properties.

If you prefer to see a real example you can ask MarkLogic to return the format to you by accessing the Management API directly from your browser. Simply navigate to [http://localhost:8002/manage/v2](http://localhost:8002/manage/v2) and start browsing down to the item in question. Then click on the link that says **related-view : properties**. Next click on the **alternative formats : json** link to view the json format.

### Changing the Forest Data Path
Read the [wiki page on customizing forest data paths](https://github.com/marklogic/marklogic-data-hub/wiki/Customizing-Forest-Configurations).

# Running Input Flows

There are several ways to run Input flows.

1. [MLCP](https://docs.marklogic.com/guide/ingestion/content-pump) - The key to invoking the Input flow is to use the Hub's input transform. The Quickstart UI generates the appropriate command line for you. The important options needed to run the transform are:
  ```
  -transform_module "/com.marklogic.hub/mlcp-flow-transform.xqy"
  -transform_namespace "http://marklogic.com/data-hub/mlcp-flow-transform"
  -transform_param "entity=YourEntityName,flow=YourFlowName,flowType=input,jobId=someString"
  ```

2. Via the [MarkLogic REST API](https://docs.marklogic.com/REST/PUT/v1/documents) - Like with MLCP you must specify the appropriate transform for the Input Flow to be executed. A sample Curl statement might look like:
  ```
  curl --anyauth --user user:password -T ./my-content -i \
    -H "Content-type: application/xml" \
    http://localhost:8010/v1/documents?uri=/shakespeare/plays/a_and_c.xml&transform=run-flow&trans:entity=YourEntityName&trans:flow=YourFlowName&trans:flowType=input&trans:job-id=someString
  ```

3. Via the [MarkLogic Java Client API](https://developer.marklogic.com/products/java). You must specify the appropriate transform for the flow to be run:
  ```java
  String doc = "<a/>";
  GenericDocumentManager docMgr = databaseClient().newDocumentManager();
  ServerTransform runFlow = new ServerTransform("run-flow");
  runFlow.addParameter("entity", entityName);
  runFlow.addParameter("flow", flowName);
  runFlow.addParameter("job-id", someString);
  docMgr.write(uri, new StringHandle(doc), runFlow);
  ```

# Running Harmonize Flows

## 1. Use the MarkLogic Data Hub Jar
  In your Java application you can include the jar as a dependency. Then you can invoke a flow using the FlowManager class.
  ```java
    /* TODO: make this example complete */
    FlowManager flowManager = new FlowManager();
    flowManager.runFlow()
  ```

## 2. Use Gradle. The ml-data-hub gradle plugin lets you do Hub stuff from the gradle command line. To run a flow:
  ```bash
    gradle hubRunFlow -PentityName=yourEntityName -PflowName=yourFlowName -PflowType=harmonize
  ```

## 3. REST Only. You can also invoke a Harmonize flow via the flow Rest extension. The caveat here is that you will not be able to run the collector. You can only run the other plugins. The reason for this is that Java invokes the collector. It then parallelizes the results and calls flow Rest extension with batches of ids.

First, you need the Flow XML. Get it Here:
```
GET /v1/resources/flow?rs:entity-name=EntityName&rs:flow-name=FlowName&rs:flow-type=harmonize
```

Then you can POST the Flow XML to the same endpoint with an identifier and job id.

```
POST /v1/resources/flow?rs:identifier=someIdentifier&rs:job-id=SomeJobID
```


The parameters are:
- rs:identifier (the identifier of the document(s) to operate on. could
- rs:job-id (a job id. any string is legit)
- rs:target-database (the name of the target database)
- rs:options (a json object with key/value pairs)
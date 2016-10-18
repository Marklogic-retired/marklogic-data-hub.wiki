Are you ready to move beyond the QuickStart?

# Using the Hub from your Java Project

If you are using gradle to manage your Java Project you can include a dependency on the Hub in your build.gradle like so:

```groovy
dependencies {
   compile 'com.marklogic:marklogic-data-hub:+'
}
```

# Using gradle to manage the Hub

The Data Hub Framework allows you to fully manage everything from gradle. An initialized Hub project includes the ml-data-hub gradle plugin in build.gradle for this purpose. To see all the available commands simply run:

```bash
gradle tasks
```

Here are some common Tasks:
- Install the Hub: `gradle mlDeploy`
- Deploy your Plugins and modules: `gradle mlLoadModules`
- Uninstall the Hub: `gradle mlUndeploy`
- Watch your plugins dir for changes and auto-deploy: `gradle mlWatch`

# Running Input Flows

There are several ways to run Input flows.

1. [MLCP](https://docs.marklogic.com/guide/ingestion/content-pump) - The key to invoking the Input flow is to use the Hub's input transform. The Quickstart UI generates the appropriate command line for you. The important options needed to run the transform are:
  ```
  -transform_module "/com.marklogic.hub/mlcp-flow-transform.xqy"
  -transform_namespace "http://marklogic.com/data-hub/mlcp-flow-transform"
  -transform_param "entity=YourEntityName,flow=YourFlowName,flowType=input"
  ```

2. Via the [MarkLogic REST API](https://docs.marklogic.com/REST/PUT/v1/documents) - Like with MLCP you must specify the appropriate transform for the Input Flow to be executed. A sample Curl statement might look like:
  ```
  curl --anyauth --user user:password -T ./my-content -i \
    -H "Content-type: application/xml" \
    http://localhost:8010/v1/documents?uri=/shakespeare/plays/a_and_c.xml&transform=run-flow&trans:entity=YourEntityName&trans:flow=YourFlowName&trans:flowType=input
  ```

3. Via the [MarkLogic Java Client API](https://developer.marklogic.com/products/java). You must specify the appropriate transform for the flow to be run:
  ```java
  String doc = "<a/>";
  GenericDocumentManager docMgr = databaseClient().newDocumentManager();
  ServerTransform runFlow = new ServerTransform("run-flow");
  runFlow.addParameter("entity-name", entityName);
  runFlow.addParameter("flow-name", flowName);
  docMgr.write(uri, new StringHandle(doc), runFlow);
  ```

# Running Harmonize Flows

1. Use the MarkLogic Data Hub Jar
  In your Java application you can include the jar as a dependency. Then you can invoke a flow using the FlowManager class.
  ```java
    /* TODO: make this example complete */
    FlowManager flowManager = new FlowManager();
    flowManager.runFlow()
  ```

2. Use Gradle. The ml-data-hub gradle plugin lets you do Hub stuff from the gradle command line. To run a flow:
  ```bash
    gradle hubRunFlow -PentityName=yourEntityName -PflowName=yourFlowName -PflowType=harmonize
  ```
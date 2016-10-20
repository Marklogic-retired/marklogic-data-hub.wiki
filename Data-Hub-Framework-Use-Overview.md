# Overall

The data hub framework is a set of tools and code that calls your code to move data into MarkLogic as raw data, then harmonized it to a final form and serves it.

They key being that it calls your code and supports that particular data flow.

# Extension points

The primary way to implement using the ML DHF is to create Entities and code the plugins that are generated. There should be little or no reason to code anything outside of a generated plugin, which lives in the "plugins" directory that you select at Data Hub startup time on the QuickStart gui (localhost:8080) as the "Project Directory." As soon as you select a project directory, the Data Hub quickstart will generate a bunch of code in that directory including "Plugins."

As you generate Entities (e.g. via the QuickStart application) new directories will be created in the Plugins directory.

As you generate Flows for those Entities (e.g. via the QuickStart application) you'll get scaffolding code that performs the basic data hub tasks, such as formatting content, adding headers or triples to content, and writing content to the database.

**You should only code by replacing the core function in the various plugins inside the 
    .../Plugins/Entities/<your-entity-name>/[Input|Harmonize]/<your-flow-name>/ 
directories !**

Well, there's an exception. You can put shared library code inside the .../Plugins/ directory (outside of any Entity) and it will be shared by all entity code.

## Other configuration
Other than adding code inside the Plugins directory, the only other change you should make is adding index settings to the databases in the .../marklogic-config/databases area. Generally, only change index settings here and do not delete, rename or alter the core databases (staging, final, trace, jobs, schemas, modules) which are expected to be in place by the framework.

# Data Flow
The data hub framework supports a typical data flow that MarkLogic developers have found is powerful enough to support any data hub integration, but is still simple enough to be efficient.

## Ingest
Ingest is done by running "Input" flows that are created for a particular Entity. 

### Ingest via mlcp 
If you click the "Run" button on QuickStart, an mlcp command line is generated for your future re-use, and that command is run. You may also copy the mlcp command to a shell script and run it from the command line - either is fine. This mlcp command includes
    -transform_module "/com.marklogic.hub/mlcp-flow-transform.xqy"  -transform_param "entity=WBProject,flow=LoadCSVFromSystemX,flowType=input" 
which tells mlcp to invoke the ingest flow logic and which flow to run. This causes that named input flow to run on every record as it comes in via mlcp, and that ingest flow in turn calls your ingest plugins (which you write by replacing the scaffolding code created for you).

### Ingest via REST
There is also a content transofrmation (see https://docs.marklogic.com/guide/rest-dev/transforms#id_31705) that allows the REST api to call your Input flow (which in turn calls the plugins you write). See [Advanced Hub Usage] for the URL to call from REST to PUT new data into a data hub using the flows.
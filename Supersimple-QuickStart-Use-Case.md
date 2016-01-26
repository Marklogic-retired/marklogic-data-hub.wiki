# Use case: Supsersimple Flow + QuickStart

This use case covers one path through the system utilizing only the Supersimple (drop and go) configuration option and the QuickStart GUI for interactions.

This use case illustrates that the “Supersimple” approach is actually quite feature-rich, and will take some time to develop (non-trivial, but still hopefully weeks not months). This is because of the “embarrassment of riches” that is built into MarkLogic already and only needs the Supersimple/QuickStart wrappers to expose and unify it.

## Steps

This sequence of steps is fairly generic, but chooses one particular order of operations through the system, without any customized flows, multiple plugins of a single type (e.g. 2 RDF extracts), Java plugins, scripted deployment, integration into a custom Java app, or other features outside the Supersimple approach. Despite its breadth, this use case fits the “Supersimple” paradigm where code and configuration is dropped into the right place and “just works.”

1. Download + Install
  1. Download MarkLogic + DataHub in a Box (equivalently QuickStart)
  1. Install MarkLogic via the Wizard. Configure the admin user
  1. Run quickstart out of the QuickStart.jar 
    1. Spring Boot sets up and starts a Tomcat instance 

2. Initial deployment 
  1. Developer opens the QuickStart GUI at <host>:8080
  1. GUI shows DHIB not installed, and ML version is acceptable (v8.0+)
  1. Deploy Framework to ML by clicking a button on QuickStart
    1. [implementation: DHIB ML libraries are in the .jar, and accessible to Tomcat]
    1. [implementation: ml-app-deployer is used to push code, set up Staging+Prod DBs, add any default indexes, security, users etc.]
    1. [includes setup of default REST server, REST API.]

3. Generate Data Hub Scaffolding
  1.	User Specifies “User Plugin” Area on the server file-system
  2. Click a button on QS to create a new Data Domain (e.g. “Customers” or “Shipments”)
    1.	This will deploy scaffolding (a set of empty plugin directories) in the User Plugin area. User must specify if the flow is Raw data to Staging (an Ingest Flow), or Staged data to Prod (a Conformation Flow). It should be possible to have many Raw flows in particular within one domain since there may be many raw data sets being integrated per domain.
      

4. Data Hub Development
  1. Conformance (Staged data -> Production data)
    1. Drop in a conform transform to the conformation-transform directory in the desired domain
      1. Initially support .xqy transforms. Later .js, .xslt or .template files)
    1. Deploy plugins (often code) during development to enable testing, by hitting the right button on QuickStart
    1. Test the transform via an automatically-created Test GUI on QS console
      1. [existence of a transform auto configures a testing REST endpoint. User browses to sample Staged data and uses it to test the transform]
      1. _Someday/TODO: if user pastes a sample input and verifies the output is as desired, save that input/output pair as a Test that is part of the overall test suite. Automated test directories and config TBD._

5. Flow execution and Testing
  1. Staging (Raw inputs ingested -> Staging DB)
      1. QuickStart feature to browse to a folder of data, pick a raw ingest flow, and ingest all data.
        1. Likely run mlcp internally. Ideally infer most mlcp props. Mlcp ingest transform will be hardcoded to the raw plugin controller. The idea here is to allow easy GUI-driven data loading for development and testing per QuickStart.
          1. Nice to have a button to generate some mlcp props so if someone wants to script as mlcp job that's easier.
  1. Augment the Conformance flow with a Collector
    1. Collectors identify the URIs of the Staged data to send to the conformance transform as input.
  1. Test the Conformance Collector via an auto-generated test page that shows the first 1,000 URIs/items output.
  1. Run the Conformance flow now that there is Staged data to use as inputs (again via button in QS)

6. View/test the REST services (QS and/or REST testing tool)
  1. [Note that deployment step 2)c)iii) set up the REST API, so conformed data is now available
  1. Test via both standard REST tools (external) and pages to list and click on the REST endpoints, specifying parameters. GUI-based alternative to curl/wget/POSTman. [may be too much scope since POSTMan etc. works - then again, having Tomcat running may make this much easier for us]

7. Create a REST Extension
  1. This will wrap the existing REST Extension capability of the REST API. 
    1. For DHIB purposes, we consider a typical MarkLogic REST Extension .xqy or .js file to be a Plugin. As such, dropping a conformant REST extension into the “rest-extensions” directory will cause it to be deployed as part of a Flow.
    1. See https://docs.marklogic.com/guide/rest-dev/extensions#id_41710 (.xqy), https://docs.marklogic.com/guide/rest-dev/extensions#id_21018 (.sjs) and 

8. Create a Search Options node (xml or JSON)
  1. This will wrap the existing persistent Search Options capability of the REST API. 
    1. For DHIB purposes, we consider an options node to be a plugin. Dropping it into the “search-options” directory will cause it to be deployed, and that search grammar to be immediately exposed on the /v1/search REST API.
    2. See https://docs.marklogic.com/guide/rest-dev/search#id_93884 

9. Create a custom snippet Plugin
  1. This will wrap the existing snippet configuration capability of the REST API. https://docs.marklogic.com/guide/rest-dev/search#id_10158 . We consider a chunk of snippeting code to be a Plugin.

10. Create a custom results transform
  1. This will wrap the existing result transform capability of the REST API. https://docs.marklogic.com/guide/rest-dev/search#id_94556 . We consider a chunk of transform code to create snippets to be a Plugin.

11. Test 
  1. Test the /v1/search REST API with new search syntax and faceted results (via the Options node specifying constraints)
  2. Test the snippeting transform at /v1/search
  3. Test the “transform on read” egress document transform via /v1/documents?...&transform=<trsnform-name>
    1. See  https://docs.marklogic.com/guide/rest-dev/transforms#id_31705 
  4. Test the custom REST Extension

12. Move beyond QuickStart
  1. Build headless versions of tasks to allow automation, testing, CI/CD. Use DHIB-lib.jar
    1. Because any task in QuickStart delegates to DHIB-lib.jar, headless processes can do anything that is listed above.
  1. Set up mlcp (or later, Data Movement SDK) script to ingest data, and run from the command line.
    1. Noted above: QuickStart can produce some mlcp properties as a convenience. We may also provide a wrapper shell script for mlcp that specifies the Raw to Staging plugin runner as the mlcp "transform" module.
  1. Build scripts or gradle tasks to run ingest, conform and tests






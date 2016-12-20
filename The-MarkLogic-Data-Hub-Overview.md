## What is it?
[[https://raw.githubusercontent.com/marklogic/marklogic-data-hub/design/images/what-is-marklogic-data-hub-gray.png]]

The MarkLogic Data Hub Framework (ML DHF) is a framework for ingesting, transforming and storing data from many data sources, gathering it into a single "Operational Data Hub" that provides the data via REST micro-services.

The Data Hub does a lot for you, so you can just write your code (as plugins) without dealing with deployment, overall code organization, threading issues, and other best practices on day 1. 

There's more in the Getting Started section. But very briefly, here are the steps to use the hub:

#### Overall Data Hub Building Steps
1. Download the release quick-start-x.x.x.war (__do not download the source code!__ the .war file "just works")
2. Copy the war into a clean directory and run it (java -jar quick-start-x.x.x.war) Do not put it in a Java container. Just run it.
3. Browse to the QuickStart GUI at localhost:8080 and create scaffolding by creating entities and flows
   * You then replace the default "NO-OP" plugin scaffolding (that is: for each plugin, replace the generated code that just copies data without any useful harmonization or modification) with code to do what you really want for your data
4. Use the QuickStart GUI to load and harmonize data
5. Add some REST services (put typical MarkLogic REST configurations, as defined in the MarkLogic REST developer guide, in the .../<your-entity>/harmonize/REST/services directory)

That's about it to start! You'll then have a working Data Hub. Read up on how to do DevOps, indexes or advanced configurations.

## How does it work?
### Ingest
First thing is first. Load all of your data into MarkLogic... every last bit. Upon ingest, data is stored in a staging area. Data can be loaded via:

- [MarkLogic Content Pump](https://docs.marklogic.com/guide/mlcp) - a Java command-line utility for ingesting content into MarkLogic.
- [MarkLogic Java Client API](https://github.com/marklogic/java-client-api) - A Java API for interacting with MarkLogic
- [REST APIs](https://docs.marklogic.com/guide/rest-dev/documents#id_11953) - MarkLogic exposes RESTful APIs for loading content

### Harmonize
Now that the data is loaded into the Staging area you will want to harmonize it. This can be as simple as keeping the data as-is or as involved as you want to make it. Some common actions that can be performed as part of the conformance step are:

- Normalize dates and other fields
- Enrich data with additional information
- Extract important data into indexes for faster searching
- Leverage semantic triples to enrich your data
- Denormalizing multiple data sources into one document

### Serve
Storing your data in the Data Hub is great, but you need to access it. Your data is made available to downstream sources via HTTP and REST.
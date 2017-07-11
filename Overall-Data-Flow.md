# Top Level - Raw data ingested to Staging, Harmonized in Final

The data hub framework provisions and supports two content databases. Staging for initial or "raw" data and Final for harmonized data. 

Raw data typically corresponds to some existing data source, such as a set of relational tables, JSON REST payload, standard XML representation, or binary. This database allows you to "load as-is" and store your data without modification if you choose (though the content plugin can also transform if you like).

Once data is successfully loaded to the Staging database using some process, it can then be harmonized and the harmonized form stored in the Final database. Harmonized data is typically in a usable format that you want to standardize on, serve or supports queries and analytics well. 

__For example,__ you may take a variety of disparate CSV files and JSON messages about medical patients and put them in Staging, and then convert them to industry-standard HL7 medical record documents which you store in Final. This would then support REST services, analytics and other functions on the HL7 documents.

## Flows and Plugins
### Initial load to Staging
All initial loads involve sending a number if incoming records to the ingest endpoint. There are two ways to do this. 
1. Use the QuickStart GUI button to load from a directory (on the QuickStart Server machine). This runs the mlcp code which is included in the DHF as an embedded Jar file (see [[Hub Components]]). This also produces a shell script line that can be used to run mlcp from the command line.
2. Have some batch job (such as the open-source MarkLogic Batch project https://github.com/marklogic-community/marklogic-spring-batch) load data to the /v1/documents rest endpoint as described in [[Advanced Hub Usage]].

#### Loading raw data to the Staging DB using the QuickStart GUI or mlcp
The Data Hub GUI (the QuickStart GUI) has a button to load data from a file-system directory (on the same machine that the QuickStart service runs on). This invokes the mlcp Java library, and also provides an mlcp command line as a convenience. You can copy that command line to a shell script and run manually instead of using the QuickStart GUI from that point, if you like.

The ingest flow will automatically be run (due to the -transform_module "/com.marklogic.hub/mlcp-flow-transform.xqy" parameter specified for mlcp loading, and associated -transform_param settings).

#### Loading raw data to the Staging DB through a REST ingest endpoint
For real-time data loads, or to connect to an external data loader such as an Hadoop, MarkLogic Spring Batch loader, ETL tools, an ESB or EAI tool, have those tools send content to the /v1/documents URL with the ingest content transform specified and parameters indicating which ingest flow to run. See the MarkLogic REST API and associated documentation for details (https://docs.marklogic.com/guide/rest-dev, https://docs.marklogic.com/REST).

The ingest flow to run on data submitted by a REST PUT or POST is specified via the &transform=run-flow HTTP parameter. Note this transform is slightly different than the one specified for an mlcp load.

#### Summary of Flows and Plugins
To frame the rest of this documentation, refer to this overall diagram showing the Input Flow and Harmonization Flow, how they include various plugins (user code that is written to be called by the framework) and how both Flows generate "enveloped" data per the [[Envelope Pattern]] (Further described in this training video: https://mlu.marklogic.com/ondemand/3bc5ff74).

[[images/OverallDataFlow.png]]

#### Plugins called during the Input Flow
The diagram above shows that the Input Flow runs an incoming record through three plugins: _content, header and triple._ These three plugins are applied to the content in sequence, and the result is written by the framework to the Staging DB. This transaction runs on the data-hub-STAGING application server, which is on port 8010 by default. It therefore runs in the context of the Staging database. 

*Note that Input Flows do not include a writer plugin* because both REST and mlcp input methods for MarkLogic control how to write content themselves. Use the various options in the REST API and mlcp to control the URI for the content, collections, permissions and such. Documentation for both can be found at docs.marklogic.com, particularly at https://docs.marklogic.com/guide/mlcp/import and https://docs.marklogic.com/guide/rest-dev.

The purpose of each plugin is:
* content - make any changes to the incoming record. E.g. if REST sends in a CSV row, you might convert it to JSON or XML here.
* headers - add metadata, normalized fields or other wrapper data without modifying the raw data (to maintain traceability to the sources). Common metadata include ingest date, batch number or description, source data system, record type, validation or quality issues detected.
* triples - augment the raw data with semantic triples (like RDF). This is relatively rare for raw data in current implementations of the ML DHF.

#### Plugins called during the Harmonize Flow
The diagram then shows the Harmonize Flows moving data from the Staging DB to the Final DB, by applying 6 plugins: _collector, content, headers, triples, writer._

This process *also runs on the data-hub-STAGING application server* with the Staging DB as the default database. This is because the reading and transforming of content in staging is the main function of this Flow. Only the writer plugin is run against the Final DB (by way of a function-invoke() or eval() that is embedded in the Hub Framework, which you don't need to implement).

The purpose of each plugin is:
* collector: define the set of IDS or URIs to process in the staging database. This typically defines a type or class of data to be processed with this Harmonize Flow because it is formatted the same.
* content: *the main work of the Data Hub Framework* - turn the raw data in some format into the desired final format. Often, only some data is harmonized, and other data is kept in raw form, and possibly harmonized later if needed.
** if many documents in Staging will be combined into one Harmonized document in Final, the related documents should be queried here.
* headers: add additional data, such as formatted or indexible fields, aggregates, security control markings etc.
* triples: project the data into the world of semantic triples (like RDF) so that SPARQL and OWL can be used to query this subset of the data
* writer: unlike ingest, you control the ingest directly in the Harmonize flow, and do so by implementing this plugin. The writer will specify URI, collections, permissions, and can write multiple documents if needed.

## Summary
Data flows from external sources, through Input Flows to become raw data in the Staging DB. The Harmonize Flows then gather data from the Staging DB and combine and transform it into a new form which is stored in the Final DB.

The developers implementing an Operational Data Hub (ODH) with this framework will write code for these plugins, as well as any REST services to serve and access the Final data.
# Top Level - Raw data ingested to Staging, Harmonized in Final

The data hub framework provisions and supports two content databases. Staging for initial or "raw" data and Final for harmonized data. 

Raw data typically corresponds to some existing data source, such as a set of relational tables, JSON REST payload, standard XML representation, or binary. This database allows you to "load as-is" and store your data without modification if you choose (though the content plugin can also transform if you like).

Once data is successfully loaded to the Staging database using some process, it can then be harmonized and the harmonized form stored in the Final database. Harmonized data is typically in a usable format that you want to standardize on, serve or supports queries and analytics well. 

_For example,_ you may take a variety of disparate CSV files and JSON messages about medical patients and put them in Staging, and then convert them to industry-standard HL7 medical record documents which you store in Final. This would then support REST services, analytics and other functions on the HL7 documents.

# Flows and Plugins
## Initial load to Staging
The Data Hub GUI (the QuickStart GUI) has a button to load data from a file-syste directory (on the same machine that the QuickStart service runs on). This invokes the mlcp Java library, and also provides an mlcp command line as a conveneince. You can copy that command line to a shell script and run manually instead of using the QuickStart GUI from that point, if you like.
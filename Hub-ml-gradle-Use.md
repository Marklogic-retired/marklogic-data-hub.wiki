
# Overview
The Data Hub Framework delegates deployment, configuration and DevOps generally to ml-gradle (see: https://github.com/marklogic-community/ml-gradle). Therefore, to deploy code, artifacts or do other tasks, refer to that documentation. Some specific tasks are listed below. Generally, you put configuration items in the appropriate directory under the 'user-config' directory and it they will be deployed when the hub code and configuration are deployed.

Note that the Data Hub Framework does use a slightly modified ml-gradle distribution, primarily modified to look for some artifacts in the various Entity directories under the Plugins directory in a data hub project. ml-gradle does not have a notion of plugins, so this capability is specific to the Data Hub Framework. 


# deploying schemas for XML content

ml-gradle will deploy schemas that are sourced out of the ‘user-config/schemas’ directory. This has been confirmed and tested with version 1.1.3 of the data hub framework. 
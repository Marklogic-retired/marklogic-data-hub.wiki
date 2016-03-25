If you want to run [MarkLogic Content Pump]() outside of QuickStart you will need to add some extra parameters. These parameters will tell MLCP to run a certain Input Flow.

Here's an example. Make sure you replace the ${VARIABLES} with your values.

```bash
mlcp import -mode local \
  -host 127.0.0.1 \
  -port ${STAGING_PORT} \
  -username ${ADMIN_USER} \
  -password ${ADMIN_PASSWORD} \
  -input_file_path /path/to/your/files \
  -input_file_type documents \
  -transform_module /com.marklogic.hub/mlcp-flow-transform.xqy \
  -transform_namespace http://marklogic.com/data-hub/mlcp-flow-transform \
  -transform_param "<params><entity-name>${ENTITY_NAME}</entity-name><flow-name>${FLOW_NAME}</flow-name><flow-type>input</flow-type></params>"
```
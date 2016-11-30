Perhaps you want to customize the forest configurations for your data hub. The Data Hub Framework uses ml-gradle for deployment and thus supports customization. 

## Specify a custom Forest Path by hard coding it
Here is an example of customizing the forests for the final database.

**${data-hub-project-dir}/marklogic-config/forests/final-forest.json**

```json
{
  "forest-name": "%%FOREST_NAME%%",
  "enabled": true,
  "database": "%%FOREST_DATABASE%%",
  "host": "%%FOREST_HOST%%",
  "data-directory": "/some/custom/directory"
}
```

The Data Hub framework will use the forests counts to create N forests per database using this configuration. If you want to let the framework maintain control of the naming you need to specify the variables like above.

## Make the custom forest path a variable

If you prefer not to hard code the path to the forest data directory you can specify a custom variable like so:

```json
{
  "forest-name": "%%FOREST_NAME%%",
  "enabled": true,
  "database": "%%FOREST_DATABASE%%",
  "host": "%%FOREST_HOST%%",
  "data-directory": "%%CUSTOM_FOREST_DIR_PATH%%"
}
```

### Using Properties files
Then in your build.gradle file you can tell ml-gradle to replace that token like so:

```groovy
ext {
  mlAppConfig {
    customTokens.put("%%CUSTOM_FOREST_DIR_PATH%%", customForestDirPath)
  }
}
```

Finally you can specify the "customForestDirPath" variable in your gradle.properties like so:
```properties
customForestDirPath=/my/custom/path
```

### Using Environment Variables
If you prefer to use environment variables you can alter your build.gradle to read like so:

```groovy
ext {
  mlAppConfig {
    customTokens.put("%%CUSTOM_FOREST_DIR_PATH%%", System.getenv('CUSTOM_FOREST_DIR_PATH'))
  }
}
```
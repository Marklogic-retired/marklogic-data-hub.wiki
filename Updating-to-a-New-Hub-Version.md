In order to update to a new hub version you need to do a few things.

## Update your build.gradle

In your build.gradle file you should update the following:

```groovy
id 'com.marklogic.ml-data-hub' version '1.0.2'  <= put the latest version of the data hub here
```

```groovy
dependencies {
    compile 'com.marklogic:marklogic-data-hub:1.0.2'  <= put the latest version of the data hub here
    compile 'com.marklogic:marklogic-xcc:8.0.5'
}
```

## Update the Hub Modules in MarkLogic

Once you have fixed your build.gradle file you need to run the gradle task to redeploy the hub modules into MarkLogic.

```bash
gradle hubInstallModules
```


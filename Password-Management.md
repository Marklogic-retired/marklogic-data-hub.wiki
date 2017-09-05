The easiest way to provide authentication information to the gradle plugin is to set `mlUsername` and `mlPassword` in `gradle.properties`.

If you prefer not to store passwords in plain text in a configuration file you can pass the properties to the command line with the -P flag.

```bash
gradle someTask -PmlUsername=admin -PmlUsername=admin
```

See this issue for more details
[https://github.com/marklogic-community/ml-gradle/issues/171](https://github.com/marklogic-community/ml-gradle/issues/171)
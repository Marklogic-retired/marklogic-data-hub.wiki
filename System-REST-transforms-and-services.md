```xquery
declare private variable $system-transforms := map:map()
    =>map:with("ml:extractContent",       "get-content")
    =>map:with("ml:inputFlow",            "run-flow")
    =>map:with("ml:sjsInputFlow",         "run-sjs-flow")
    =>map:with("ml:jobSearchResults",     "job-search")
    =>map:with("ml:traceSearchResults",   "trace-search")
    =>map:with("ml:traceUISearchResults", "trace-json")
    =>map:with("ml:prettifyXML",          "prettify");

declare private variable $system-resource-extensions := map:map()
    =>map:with("ml:dbConfigs",              "db-configs")
    =>map:with("ml:debug",                  "debug")
    =>map:with("ml:deleteJobs",             "delete-jobs")
    =>map:with("ml:entity",                 "entity")
    =>map:with("ml:flow",                   "flow")
    =>map:with("ml:sjsFlow",                "sjsflow")
    =>map:with("ml:hubstats",               "hubstats")
    =>map:with("ml:hubversion",             "hubversion")
    =>map:with("ml:piiGenerator",           "pii-generator")
    =>map:with("ml:scaffoldContent",        "scaffold-content")
    =>map:with("ml:searchOptionsGenerator", "search-options-generator")
    =>map:with("ml:tracing",                "tracing")
    =>map:with("ml:validate",               "validate");
```
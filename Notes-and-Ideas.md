# Notes


# Ideas
_Proto-RFEs, not ready for an issue or addition to the backlog_

* standardize and install prefixes. hub: to start, and user-defined. We never do this in consulting, but seems to promote standard namespace use.
* having the hub: prefix for an "envelope" namespace is confusing. Is everything related to the hub really an envelope?
* generate xpath/.js code in each plugin to access the standard elements. Maybe better as samples/docs. E.g.  _let $headers := $content/hub:headers_
* when there are differences in plugin arguments (e.g $content = content.xqy output in header generation vs $content = envelope in the writer) use a different var name, and/or generate the sample let statements to get standard items.
* generate a template of type asserts like _let $assert as element( (:add type here:) )? := $content/element()_ or find other ways to assert type info
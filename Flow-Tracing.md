# Flow Tracing Overview
Flow Tracing produces a detailed view of the flows as they happened. All Flow Tracing events are recorded in the `TRACES` database and can be viewed with several UIs, described below. Flow Tracing can be enabled and disabled as needed. Any uncaught exception will always result in a Flow Tracing event, regardless of whether tracing is currently enabled.

# Controlling Flow Tracing Events
A flag in the Modules database controls whether flow tracing is turned on. There are two ways to enable and disable Flow Tracing: using a gradle task, or via the Quick Start UI.

## Enabling and Disabling via Gradle
In the directory where the project framework code lives, run these commands to enable/disable flow tracing:

Enable: `gradle hubEnableTracing`

Disable: `gradle hubDisableTracing`

## Enabling and Disabling via the Quick Start UI
Navigate to the Settings screen in Quick Start. On that page, you will find a selector to enable and disable Flow Tracing.

[[https://github.com/marklogic-community/marklogic-data-hub/blob/design/images/screenshots/flow-tracing/FowTracingEnableDisableViaQuickStart.png]]

# Flow Tracing Database
All Flow Tracing events are stored to a separate database created when you initialized your project. By default, the database is called _your-project-name_-TRACING. An app server is created that is associated with this database, which provides a UI you can use to view the trace events. The default port for this app server 8012.

# Viewing Flow Tracing
## Viewing with Quick Start
You can view Flow Tracing events with Quick Start.

From the main Quick Start Dashboard, select Traces.

[[https://github.com/marklogic-community/marklogic-data-hub/blob/design/images/screenshots/flow-tracing/DisplayingTracingInQuickstartScreen1.png]]

This will show a list of all events currently in the database.

[[https://github.com/marklogic-community/marklogic-data-hub/blob/design/images/screenshots/flow-tracing/DisplayingTracingInQuickstartScreen2.png]]

Selecting a single trace event will display the detailed flow.

[[https://github.com/marklogic-community/marklogic-data-hub/blob/design/images/screenshots/flow-tracing/DisplayingSingleTraceInQuickstart.png]]

## Viewing with Flow Tracing Viewer
You can also view Flow Tracing events with a Trace Viewer provided in the application server associated with the TRACING database (by default installed on port 8012).

Navigate your browser to the port running the `TRACES` app server, by default on port 8012. You will be presented with the dedicated Trace Viewer application.

[[https://github.com/marklogic-community/marklogic-data-hub/blob/design/images/screenshots/flow-tracing/DisplayingSingleTraceInDedicatedApp.png]]

Selecting a single tracing event will display the detailed flow.

[[https://github.com/marklogic-community/marklogic-data-hub/blob/design/images/screenshots/flow-tracing/DisplayingSingleTraceInDedicatedApp.png]]


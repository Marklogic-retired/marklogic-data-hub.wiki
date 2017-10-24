# Tracing
Tracing produces a detailed view of the flows as they happened. All tracing events are recorded in the Traces database and can be viewed with several UIs, described below. Tracing can be enabled and disabled via a Gradle command, which sets a flag in the Modules database. Any uncaught exception will always result in a trace even, regardless of whether tracing is currently enabled.

# Controlling Trace Events
A flag in the Modules database controls whether tracing is turned on. Enable and disable tracing through a gradle task

In the directory where the project framework code lives, run these commands to enable/disable tracing:

Enable: `gradle hubEnableTracing`

Disable: `gradle hubDisableTracing`

# Tracing Database
All trace events are stored to a separate database created when you initialized your project. By default, the database is called _your-project-name_-TRACING. An app server is created that is associated with this database, which provides a UI you can use to view the trace events. The default port for this app server 8012.

# Viewing Traces


## Viewing with Quick Start
You can view Trace events with Quick Start.

From the main Quick Start Dashboard, select Traces.

(insert DisplayingTracingInQuickstartScreen1.png)

This will show a list of all events currently in the database.

(insert DisplayingTracingInQuickstartScreen2.png)

Selecting a single trace event will display the detailed flow.

(insert DisplayingSingleTraceInQuickstart.png)


## Viewing with Trace Viewer
You can also view Trace events with a Trace Viewer provided in the application server associated with the TRACING database (by default installed on port 8012).

Navigate your browser to the port running the Traces app server, by default on port 8012. You will be presented with the dedicated Trace Viewer.

(insert DisplayingTracingInDedicatedApp.png)

Selecing a single tracing event will display the detailed flow.

(insert DisplayingSingleTraceInDedicatedApp.png) 


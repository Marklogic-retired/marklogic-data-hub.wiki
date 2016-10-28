
## Data Hub Components

It is *very easy* to start up a MarkLogic Data Hub project using the Data Hub Framework. So easy that it can be hard to understand what the internal components are, and how they can be used in production without the QuickStart GUI.

Here is an overview of the components, how they are invoked via the QuickStart GUI, and how they can be invoked by an admin or how data can alternately be loaded (via a Data Hub Input Flow) using mlcp.

[[images/RuntimeArchitecture-who-calls-what.png]]

It's a pretty busy diagram. Here are some thing to be aware of.

### Most things are exposed through the QuickStart GUI
QuickStart is the overall .war file. Though it's a war, you can run it from the command line via java -jar QuickStart.x.x.x.war and it will start up its own Tomcat instance, and you can access the QuickStart GUI on port 8080. Typically, you do this on your own development machine.

Internally, though, this web app calls a set of libraries to do common Data Hub tasks, such as
* deploy code
* generate plugin code scaffolding in the folder structure the Data Hub Framework expects 
* run Input Flow jobs by invoking mlcp (as an embedded .jar)
* run Harmonize Flow jobs by invoking some code built on top of Spring Batch
* view traces and jobs

So while it is quickest and easiest to do these tasks through the web GUI on port 8080, you can also do them all by calling Java methods in the DataHub.jar (which is embedded inside QuickStart.jar, and is arguably the "real" data hub framework) or by calling gradle tasks which also call those Data Hub Framework functions.

### Which Server Runs What
In development mode, you may have both the QuickStart process and MarkLogic process running on your laptop. However it is useful to know what process is doing what.

Your machine will always have the web browser that points to the QuickStart GUI. The QuickStart GUI is best located on your own machine, because it accesses plugin code and marklogic configurations directly on the file system (that is, if the QuickStart machine is remote, you'll need to copy or edit your plugin code to/on that machine).

The machine running MarkLogic Server is more often remote. The connection and login credentials are entered on QuickStart Login so that the QuickStart tomcat instance can push code and data to MarkLogic.

### Different ways to run

#### Through QuickStart
* code deployment - automatic in QuickStart. QuickStart is constantly monitoring the Plugins directory for code changes, and deploying them to MarkLogic
* Input Flows - the "Run" button for an Input Flow captures data for known mlcp parameters, and calls mlcp internally. The data must be in a file-system mounted to the QuickStart server so it can be accessed.
* Harmonization Flows - the "Run" button for a Harmonization Flow invokes Data Hub batch processing code which gathers the ID/URI list from the collector, and sends requests (multi-threaded and batched) to MarkLogic to run the requested flow on each item.

#### Outside QuickStart
* code deployment - QuickStart generates gradle configuration files such that you can run ml-gradle commands to deploy code
* Input Flows - QuickStart generates the mlcp.sh command to run mlcp from the command line. This can be run from any machine that has data accessible to load
* Harmonization Flow from the command line - there is a gradle task to run a Harmonization flow
* Harmonization Flow from java - the DataHub-x.x.x.jar (which is inside of QuickStart-x.x.x.jar) has methods to run flows or perform other functions
* Real-time Harmonization - send any content into the Data Hub on the STAGING app server as described in [[Advanced Data Hub Usage]]

### Jar Organization
Here are the components described above, with the .jar nesting shown, and which functions are implemented in which jar file.

[[images/images/ProjectJarNestingAndFunctions.png]]

This illustrates that while the QuickStart GUI is the "face" of the Data Hub Framework, all tasks can be automated, called from Java, and/or run from the command line using the other jars, and without QuickStart-x.x.x.jar.
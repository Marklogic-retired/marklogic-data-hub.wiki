
## Data Hub Components

It is *very easy* to start up a MarkLogic Data Hub project using the Data Hub Framework. So easy that it can be hard to understand what the internal components are, and how they can be used in production without the QuickStart GUI.

Here is an overview of the components, how they are invoked via the QuickStart GUI, and how they can be invoked by an admin or how data can alternately be loaded (via a Data Hub Input Flow) using mlcp.

[[images/RuntimeArchitecture-who-calls-what.png]]

It's a pretty busy diagram. Here are some thing to be aware of.

### Most things are exposed through the QuickStart GUI
QuickStart is the overall .war file. Though it's a war, you can run it from the command line via java -jar QuickStart.x.x.x.war and it will start up its own Tomcat instance, and you can access the QuickStart GUI on port 8080. Typically, you do this on your own development machine.

Internally, though, this web app is calling a set of libraries to do common Data Hub tasks, such as
* deploy coce
* generate plugin code scaffolding in the folder structure the Data Hub Framework expects 
* run Input Flow jobs by invoking mlcp (as an embedded .jar)
* run batch Harmonize Flow jobs by invoking some code built on top of Spring Batch

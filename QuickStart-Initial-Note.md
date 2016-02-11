We have identified gaps that we should get onto the requirements list. These features may be a nice, separable task for Glenn and Mike if we define it well. 

Briefly, the idea is to have a console to drive the key features of DHIB so it is obvious how to use it, and quickly adoptable. The GUI (currently we’re referring to it as “QuickStart”) would 
* Be a Tomcat WebApp
* Have a pushbutton deployer, likely based on Spring Boot, that will setup Tomcat, make all the Java code/servlets available etc., and start it up
* Have a button to run any “flow” job (raw ingest to staging, staged conversion to conformed production, maybe both)
  * Query MarkLogic to know what flows exist (I assume – did not verify w/ Paxton)
* Query MarkLogic to see if the DHIB framework is already deployed
* Deploy it via ml-app-deployer java tool if desired (if the user hits the deploy button)
* Verify the version of ML is adequate to support DHIB (ML 8) before deploying
* Perhaps show/report on jobs in progress, completed, errors etc. 
  * We need to define how jobs will report/store their status to know how to report on it. This data model and API will drive both how DHIB computes/stores status and how QuickStart displays it.

An important design idea is to have the QuickStart Tomcat application call into the main DHIB libraries to do the important work. This enables external invocation of the core DHIB features by shell scripts, job controllers or other applications rather than requiring QuickStart. The kinds of APIS that would be callable in the core DHIB library would include:
* Deploy to MarkLogic
* Tell if it is already deployed to MarkLogic
* Check if the MarkLogic version is good/acceptable (error out on deploy sensibly if not)
* Run a Staging Ingest job
* Run a Batch Conformation job  - likely leveraging the SpringBatch library

(Note that “API” here includes making a Java Call to some object. I don’t mean another Java Process that runs DHIB, with QuickStart sending REST requests.)

So there’s a nice split between DHIB APIs to “do things” and a GUI to invoke these APIs and have a clean Tomcat-based console.

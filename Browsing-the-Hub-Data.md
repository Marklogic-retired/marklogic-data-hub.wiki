## WARNING: This information is extremely stale. Data browsing is now built into the QuickStart UI.

You created a Hub. You loaded data. You harmonized. But now you want to see the data.

This wiki will show you how to get up and running quickly with the Spring Boot Slush Generator project by @rjrudin https://github.com/rjrudin/slush-marklogic-spring-boot.

These instructions are slightly modified from the README on @rjrudin's repo to be targeted at Hub users.

First, ensure you have the Prerequisites installed. [Look here for prerequisites.](https://github.com/rjrudin/slush-marklogic-spring-boot#prerequisites)

Create a new folder for your project:
```bash
$ mkdir my-app
```

Run the generator from within the new folder:

```bash
$ cd my-app && slush marklogic-spring-boot
```

At this point you will be prompted with some questions. Here's an example set of answers for the Hub:

**? What is the name of your application?** my-app  
**? What MarkLogic host do you want to deploy to?** localhost  
**? What MarkLogic admin user do you want to deploy with?** admin  
**? What is the MarkLogic admin user password? (Or keep blank and modify in gradle.properties afterwards)** admin  
**? What port do you want the MarkLogic application REST API server to use?** 8011  <= This is the FINAL PORT
**? (Optional) What port do you want a MarkLogic REST API server for testing to use? (zero means no test server)** 0  
**? What port do you want the Spring Boot server to use?** 8081 <= changed to not conflict with quick-start Webapp  

Since the hub is already deployed you don't need to do any deploy to MarkLogic.

You can now build the UI assets:

```bash
$ gulp build
```

You can now launch Spring Boot via the command line:

```bash
$ gradle bootRun
```

If you open up your browser to http://localhost:8081 you will be able to log in and browser your data.


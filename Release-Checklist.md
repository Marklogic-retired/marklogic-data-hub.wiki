This is a checklist for creating a new DHF release. Make a fresh clone of the repo to use with these steps. 

### 1. Create a git flow release:
Initialize the git flow plugin. Use the default options. 

`git flow init`

make sure you specify:
Version tag prefix? []  <= type v

Tell git flow to set up a release branch. 

`git flow release start 2.0.2`

### 2. Update the version number in any relevant file
  - $dir/gradle.properties
  - $dir/README
  - $dir/examples/*
  - I generally grep for every occurrence of the previous version then update them. You can safely ignore CHANGELOG and quick-start/src/main/ui/app/codemirror/**

### 3. Update ChangeLog. I use a tool called [github_changelog_generator](https://skywinder.github.io/github-changelog-generator/)

First close any github tickets you want the tool to add to the changelog.

Make sure to do the future-release with the version you are going to release. 
```bash
github_changelog_generator --future-release v2.0.2 --token yourgithubtokengoeshere
```

You should give it a github token so that it can work the best: https://github.com/settings/tokens. Your token needs to have "notifications" checked. 

### 4. Run the tests
`docker-compose run marklogic` or `./gradlew test`

### 5. Checkin your changes

If necessary, remove `marklogic-data-hub/ye-olde-project/` and `quick-start/ye-olde-project` before checking in. 

```bash
git add .
git commit -m "prepping release 2.0.2"
```

### 6. Finish the git flow release
`git flow release finish 2.0.2`

Make sure to tag the release a v2.0.2. The v prefix is important.

### 7. Push all changes/tags
`git push origin develop master --tags`

### 8. Build & test WAR file

Build it

`gradle build -x test`

Smoke test it. Run the war file and get as far as logging in. This helps verify that the expected files made it into the build. 

`java -jar quick-start/build/libs/quick-start-{version}.war`

### 9. Edit the Release on https://github.com/marklogic-community/marklogic-data-hub/releases
 - click on the "Draft a new release" button
 - edit the newly added release.
 - set the Release Title to the version number "v2.0.2" <- don't forget the v prefix
 - upload the quickstart war file.
 - paste in the latest changes from Changelog

### 10. Push DHF jar to Bintray
You will need a bintray account. Your account should be a member of the marklogic-community team.
In order to publish you need an API Key. Get one here: https://bintray.com/profile/edit. Click on API key.  
Then put the API Key into your `~/.gradle/gradle.properties`

```properties
bintrayUser=yourusername
bintrayApiKey=yourkeyhere
```

```bash
cd marklogic-data-hub
gradle bintrayUpload
cd ..
```

### 11. Login to bintray and publish the uploaded release
https://bintray.com/paxtonhare/maven/marklogic-data-hub

### 12. Push Gradle Plugin to cloud
We use a shared marklogic account for this. You must get the api keys for the marklogic account. Contact the labs team for info on the account. 

Once you have the keys, put them in `~/.gradle/gradle.properties`
```properties
gradle.publish.key=yourkey
gradle.publish.secret=yoursecret
```

Now publish it.
```bash
cd ml-data-hub-plugin
gradle publishplugins
```

### 13. Test the cloud plugin
Easiest way is to go to the examples/barebones folder.

Then run:
```bash
gradle hubinit
gradle mlDeploy
etc...
```

### 14. email to relevant mailing lists

### 15. tweet
Make sure to mention #MarkLogic. Also point to the release page.

### 16. rejoice
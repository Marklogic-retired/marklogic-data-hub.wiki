This is a checklist for creating a new DHF release. Make a fresh clone of the repo to use with these steps. 

### 0. Pre-release actions for develop branch
* Do a dependency check. Update dependencies.md as needed
* Update Legal Notices for dependencies
* Verify readme.md and contributing.md are up to date
* Get confirmation from QA for release
* Confirm developer.marklogic.com is pointing to most current resource

### 1. Create a git flow release:
Initialize the git flow plugin. Use the default options. 

`git flow init`

make sure you specify:
Version tag prefix? []  <= type v

Tell git flow to set up a release branch. 

`git flow release start 2.0.3`

### 2. Update the version number in any relevant file
  - $dir/gradle.properties
  - $dir/README
  - $dir/examples/*
  - I generally grep for every occurrence of the previous version then update them. You can safely ignore CHANGELOG and quick-start/src/main/ui/app/codemirror/**

### 3. Update ChangeLog. I use a tool called [github_changelog_generator](https://github.com/github-changelog-generator/github-changelog-generator)

**FIRST** close any github tickets you want the tool to add to the changelog. Since this run counter-intuitive to how one might actually close tickets... there may be a way to get github_changelog_generator to pick up tickets with a certain tag or milestone. Someone should check into that.

Make sure to do the future-release with the version you are going to release. 
```bash
github_changelog_generator --future-release v2.0.3 --token yourgithubtokengoeshere
```

You should give it a github token so that it can work the best: https://github.com/settings/tokens. Your token needs to have "notifications" checked. 

### 4. Run the tests
`./gradlew test`

### 5. Create the final build
```bash
./gradlew clean && ./gradlew build -x test
```

### 6. Push DHF jar to Bintray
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

### 7. Login to bintray and publish the uploaded release
https://bintray.com/marklogic-community/Maven/marklogic-data-hub

### 8. Push Gradle Plugin to cloud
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
cd ..
```

### 9. Test the cloud plugin
Easiest way is to go to the examples/barebones folder.
```bash
cd examples/barebones
```

Then run:
```bash
gradle hubinit
gradle mlDeploy -PmlUsername=admin -PmlPassword=admin
gradle mlLoadModules -PmlUsername=admin -PmlPassword=admin
gradle mlUndeploy -PmlUsername=admin -PmlPassword=admin -Pconfirm=true
etc...
```

#### If the tests fail...
**IMPORTANT** If the test fail for any reason it's important that you back out the changes from bintray and plugins.gradle.org immediately.

##### To delete a bintray release
Login to bintray and go to https://bintray.com/marklogic-community/Maven/marklogic-data-hub/${version}/edit <- make sure you go to the appropriate version

There will be a delete button on that page

##### To delete a gradle plugin release
Login to plugins.gradle.org as the share marklogic account. Go to https://plugins.gradle.org/plugin/com.marklogic.ml-data-hub.

Poke the delete button

### 10. Test the Quickstart war
```bash
java -jar quick-start/build/libs/quick-start-{version}.war
```

Browse to the `examples/online-store` project and do a smoke test.

### 11. Checkin your changes

Assuming your tests of the cloud based applications and the quickstart worked...

If necessary, remove `marklogic-data-hub/ye-olde-project/` and `quick-start/ye-olde-project` before checking in. 

```bash
git add .
git commit -m "prepping release 2.0.3"
```

### 12. Finish the git flow release
`git flow release finish 2.0.3`

Make sure to tag the release a v2.0.3. **The v prefix is important.**

### 13. Push all changes/tags
`git push origin develop master --tags`

### 14. Close/label/milestone all open GH issues
 - go through the list of github issues and close the ones that were completed in this release
 - make sure to label and tag them as necessary

### 15. Edit the Release on https://github.com/marklogic-community/marklogic-data-hub/releases
 - go to the new release page: https://github.com/marklogic-community/marklogic-data-hub/releases/edit/v2.0.3 <- use the correct version
 - set the Release Title to the version number "v2.0.3" <- don't forget the v prefix
 - upload the quickstart war file.
 - paste in the latest changes from Changelog

### 16. Update docs branch for DHF website
 - generate javadocs from the release branch (if windows, copy build/javadoc into the new docs branch)
 - checkout the docs branch, create a new feature branch off it
 - make changes to the doc branch as necessary
 - use jekyll to test what it creates
 - when done, pull request against the docs branch
 - on merge, TravisCI should automatically push the built UI to gh-pages

### 17. email to relevant mailing lists

### 18. tweet
Make sure to mention #MarkLogic. Also point to the release page.

### 19. rejoice

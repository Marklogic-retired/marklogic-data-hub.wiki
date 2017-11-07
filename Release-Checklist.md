This is a checklist for creating a new DHF release

### 1. Create a git flow release:
`git flow release start 2.0.0-rc.1`

### 2. Update the version number in any relevant file
  - $dir/gradle.properties
  - $dir/README
  - I generally grep for every occurrence of the previous version then update them. You can safely ignore CHANGELOG

### 3. Update ChangeLog. I use a tool called [github_changelog_generator](https://skywinder.github.io/github-changelog-generator/)

First close any github tickets you want the tool to add to the changelog.

Make sure to do the future-release with the version you are going to release.
```bash
github_changelog_generator --future-release v2.0.1 --token yourgithubtokengoeshere
```

You should give it a github token so that it can work the best: https://github.com/settings/tokens

### 4. Run the tests
`docker-compose run marklogic`

### 5. Checkin your changes
```bash
git add .
git commit -m "prepping release 2.0.0-rc.1
```

### 6. Finish the git flow release
`git flow release finish 2.0.0-rc.1`

### 7. Push all changes/tags
`git push origin 2.0-develop 2.0-master --tags`

### 8. Edit the Release on https://github.com/marklogic-community/marklogic-data-hub/releases
 - edit the newly added release.
 - set the Release Title to the version number "2.0.0-rc.1"
 - upload the quickstart war file.
 - paste in the latest changes from Changelog

### 9. Push DHF jar to Bintray
First you need an API Key. Get one here: https://bintray.com/profile/edit. Click on API key.  
Then put the API Key into your `$hub-src-dir/marklogic-data-hub/gradle-local.properties`

```properties
bintrayUser=yourusername
bintrayApiKey=yourkeyhere
```

```bash
gradle bintrayUpload
```

### 10. Login to bintray and publish the uploaded release
https://bintray.com/paxtonhare/maven/marklogic-data-hub

### 11. Push Gradle Plugin to cloud
You need to setup logins and keys for this too: https://plugins.gradle.org/docs/submit

I put my keys in `~/.gradle/gradle.properties`
```properties
gradle.publish.key=yourkey
gradle.publish.secret=yoursecret
```

Now publish it.
```bash
cd ml-data-hub-plugin
gradle publishplugins
```

### 12. email to relevant mailing lists

### 13. tweet
Make sure to mention #MarkLogic. Also point to the release page.

### 14. rejoice
# Deployment

## Prerequisites
- Bintray Account
  - Create an [open source account](https://bintray.com/signup/oss) at Bintray
  - Ask an existing maintainer to add user to the [globalreachtech](https://bintray.com/globalreachtech) organization with full permissions
  - Make note of your API key from [profile settings](https://bintray.com/profile/edit)
- Sonatype Account
  - Create account at [Sonatype Jira](https://issues.sonatype.org/)
  - Ask an existing maintainer to add user to `com.globalreachtech` by raising a ticket
  - Login to [Nexus](https://oss.sonatype.org/) with same credentials
  - Make note of User Token key and password from [profile settings](https://oss.sonatype.org/#profile;User%20Token)

## Publishing to JCenter
- Ensure current build passes
- Remove `-SNAPSHOT` from version in `build.gradle`
- Run Gradle `bintrayUpload` task with following environment variables
  - `BINTRAY_USER` - username
  - `BINTRAY_KEY` - Bintray API key
- Go to the [package page](https://bintray.com/globalreachtech/grt-maven/tinyradius-netty) on Bintray web console - it should prompt you to publish the latest version

## Publishing to Maven Central
- Ensure latest version is published on JCenter already
- Go to the [Maven Central tab](https://bintray.com/globalreachtech/grt-maven/tinyradius-netty#central) on the package page
  - 'Go to Old Look' on the top banner if the tab doesn't show or redirects elsewhere
- If form isn't already filled with defaults, use your Sonatype key and password and 'Sync'
  - Check `Close and release repository when done.`

## Version Bumping
- Commit with the version field in `build.gradle` set to the released version
  - Tag said commit in format `v1.x.x`
- Make a new commit, bumping the version field in `build.gradle` to the next version with `-SNAPSHOT` suffix
  - Push both commits, ensuring tags are also pushed
- On the [releases](https://github.com/globalreachtech/tinyradius-netty/releases) page, draft and publish a new release
  - Ensure the release title and referred tag version match
  - Add list of changes
### Update `build.gradle`

Update the version number in `build.gradle` to reflect the target release.  Create a commit for this change.

```
    allprojects {
        group = 'org.mapfish.print'
        version = '3.2.0'
```

    git add build.gradle
    git commit -m 'Update version to 3.2.0'

### Tag

Tag the release and push the tag.

    git tag -a release/3.2.0 -m 'release/3.2.0'
    git push --tags upstream master

### Upload release to Sonatype

Upload the release to Sonatype as described here: https://github.com/mapfish/mapfish-print/blob/master/publish/README.rst

### Set the version in `build.gradle` to SNAPSHOT

Set the version `build.gradle` to SNAPSHOT for the next version. For example if we are about to release `3.2.0`, the snapshot version will be `3.3-SNAPSHOT`.

```
    allprojects {
        group = 'org.mapfish.print'
        version = '3.3-SNAPSHOT'
```

    git add build.gradle
    git commit -m 'Set version back to snapshot'
    git push upstream master

### Update docs

See https://github.com/mapfish/mapfish-print/tree/master/docs

This assumes you have are storing your gpg keyring password and the sonatype password stored in lastpass and you have the lastpass cli installed.

Set the signing key and key ring file properties in ~/.gradle/gradle.properties for the key that you will sign the artifacts with.
```
signing.keyId=FA88B11E
signing.secretKeyRingFile=/Users/dsmith/.gnupg/secring.gpg
```

# Publishing to maven local

```
./gradlew publishToMavenLocal -Psigning.password=`lpass show --notes gpgkeyring`
```

# Publishing a maven snapshot

On the master branch, run the following command:
```
./gradlew publish -Psigning.password=`lpass show --notes gpgkeyring` -PossrhUsername=`lpass show --username sonatype.org` -PossrhPassword=`lpass show --password sonatype.org`
```

# Publishing a release

Create a release branch
```
git checkout -b release/0.1.0
```

Remove the -SNAPSHOT from the version in build.gradle

Make sure it builds
```
./gradlew clean build
```

Publish to the maven staging repository
```
./gradlew publish -Psigning.password=`lpass show --notes gpgkeyring` -PossrhUsername=`lpass show --username sonatype.org` -PossrhPassword=`lpass show --password sonatype.org`
```

Follow the instructions on releasing the staging repository here:
https://central.sonatype.org/pages/releasing-the-deployment.html
tl;dr - find the fates repository in  https://oss.sonatype.org/ , close it, and release it.

Tag the release
```
git tag rel/0.1.0
git push origin rel/0.1.0
```

Switch back to master
```
git checkout master
```

Merge in the release branch
```
git merge release/0.1.0
git branch -d release/0.1.0
```

Roll the version in build gradle to 0.2.0-SNAPSHOT
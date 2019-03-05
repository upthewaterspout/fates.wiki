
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
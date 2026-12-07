## Release to Maven Central

Go to https://central.sonatype.com/publishing -> 
Avatar -> View User Tokens

Create token if it doesn't exist or expired. Copy the token and save it in your `~/.m2/settings.xml` file.

In the project folder:

```bash
mvn release:prepare

echo "test" | gpg --clearsign

mvn -B -ntp release:perform
```

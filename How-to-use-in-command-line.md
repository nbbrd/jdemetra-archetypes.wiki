Open a terminal and copy/paste:

```Shell
mvn archetype:generate -DarchetypeRepository=https://oss.jfrog.org/artifactory/oss-release-local -DarchetypeGroupId=be.nbb.demetra -DarchetypeArtifactId=demetra-archetype-bundle -DarchetypeVersion=2.2.0
```

Fill in the required properties and proceed.

Then cd into the generated project; you can build it like any other Maven project.

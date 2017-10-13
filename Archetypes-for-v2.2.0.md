__< not released yet >__

[Maven templates](https://maven.apache.org/guides/introduction/introduction-to-archetypes.html) for [JDemetra+ v2.2.0](https://github.com/jdemetra/jdemetra-app/releases/tag/v2.2.0). 

Available templates:

| ArtifactId | Description |
| ---------- | ----------- |
| `demetra-archetype-core` | An archetype to generate a core extension for JD+ |
| `demetra-archetype-desktop` | An archetype to generate a desktop extension for JD+ |
| `demetra-archetype-bundle` | An archetype to generate a core+desktop extension for JD+ |

## Pre-requisites
- JDK 1.8 or later
- maven 3.0 or later

## How to use in NetBeans

1. Open the wizard by clicking on `File > New Project...` menu.

2. In step 1, choose `Maven > Project from Archetype`.

3. In step 2, put the following properties:  

| Key | Value |
| --- | ----- |
| Group ID | `be.nbb.demetra` |
| Artifact ID | `demetra-archetype-bundle` |
| Version | `2.2.0` |
| Repository | `https://oss.jfrog.org/artifactory/oss-release-local` |

4. In step 3, fill the required properties.

5. Click on `finish` to generate the project.

## How to use in command line

Open a terminal and copy/paste:

```Shell
mvn archetype:generate -DarchetypeRepository=https://oss.jfrog.org/artifactory/oss-release-local -DarchetypeGroupId=be.nbb.demetra -DarchetypeArtifactId=demetra-archetype-bundle -DarchetypeVersion=2.2.0
```

Fill in the required properties and proceed.

Then cd into the generated project; you can build it like any other Maven project.


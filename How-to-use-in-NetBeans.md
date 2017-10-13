[NetBeans](https://netbeans.org/) can create new projects from a Maven Archetype by using a dedicated wizard.

Here is a step-by-step example for the `bundle` archetype of `v2.2.0` (feel free to adapt the parameters to your needs):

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

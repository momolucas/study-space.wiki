## Gradle Version Catalogs
The Gradle Version Catalogs is a new resouce introduced in Gradle to make mananing project dependencies easier. This resource allows you to define and centralize all dependency versions, plugins and other properties in the same place, faciliting the manangement and updating o dependencies in the project.

### Benefits
**1. Centralized dependencies:** Allows you to define all dependencies and plugins in a single place, avoiding the necessity to specify the version in different build files again.

**2. Easier updating:** Makes the updating versions easier because they are all centralized. This reduces the risk of version inconsistencies and conflicts. 

**3. Reuse:** Promotes the reuse of dependency definitions in mutiples modules of a multi-modules project, ensuring consistency.

**4. Readability and maintenance:** Improves the readability and maintance of build files, because the dependency version are refernced through the centralized catalog.


### How to configure and use

## Gradle Version Catalogs
The Gradle Version Catalogs is a new resouce introduced in Gradle 7.0+ to make mananing project dependencies easier. This resource allows you to define and centralize all dependency versions, plugins and other properties in the same place, faciliting the manangement and updating o dependencies in the project.

### Requirements
1 - At least Gradle 7.0 or higher<br>
2 - At least Kotlin 1.3.72 ou higher (minimum version to be compatible with Gradle 7.0)

### Benefits
**1. Centralized dependencies:** Allows you to define all dependencies and plugins in a single place, avoiding the necessity to specify the version in different build files again.

**2. Easier updating:** Makes the updating versions easier because they are all centralized. This reduces the risk of version inconsistencies and conflicts. 

**3. Reuse:** Promotes the reuse of dependency definitions in mutiples modules of a multi-modules project, ensuring consistency.

**4. Readability and maintenance:** Improves the readability and maintance of build files, because the dependency version are refernced through the centralized catalog.


### How to configure and use

1 - You need to create a file named `libs.versions.toml` inside the 'gradle' or 'gradle/lib' folder in your project. This file difines the versions and aliases for dependencies.<br>
```toml
[versions]
kotlin = "1.5.21"
coroutines = "1.5.0"
appcompat = "1.3.1"
constraintlayout = "2.1.0"

[libraries]
kotlin-stdlib = { module = "org.jetbrains.kotlin:kotlin-stdlib", version.ref = "kotlin" }
kotlin-coroutines = { module = "org.jetbrains.kotlinx:kotlinx-coroutines-core", version.ref = "coroutines" }
androidx-appcompat = { module = "androidx.appcompat:appcompat", version.ref = "appcompat" }
androidx-constraintlayout = { module = "androidx.constraintlayout:constraintlayout", version.ref = "constraintlayout" }

[plugins]
android-application = { id = "com.android.application", version = "7.0.1" }
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
```  
<br>
2 - In `settings.grade.kts`, you need to enable the use of the version catalog:

```gradle
dependencyResolutionManagement {
    versionCatalogs {
        create("libs") {
            from(files("gradle/libs.versions.toml"))
        }
    }
}
```

<br>
3 - To use the version catalog in the `build.gradle.kts` files of your modules, you have to reference the dependencies and plugins defined in the catalog:

```gradle
plugins {
    id("com.android.application")
    kotlin("android")
}

android {
    // Configurações do Android
}

dependencies {
    implementation(libs.kotlin.stdlib)
    implementation(libs.kotlin.coroutines)
    implementation(libs.androidx.appcompat)
    implementation(libs.androidx.constraintlayout)
``` 

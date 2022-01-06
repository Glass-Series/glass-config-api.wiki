# Adding Glass Config API

You want to use GCAPI to handle your mod config? Great!

1. Go into your `gradle.properties` and add a new line: `gcapi_version=1.0.0`
2. Go into your `build.gradle` and go into your `dependencies` block, and add `modImplementation "com.github.calmilamsy:glass-config-api:${project.gcapi_version}"` to it.
3. (IntelliJ) Open the gradle tab in the top right, and press the circle `Reload All Gradle Projects` button.
4. You have added GCAPI to your workspace. For the next steps, see [Using](Using).
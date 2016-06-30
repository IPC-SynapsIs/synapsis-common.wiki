## Gradle in one line

[[A single magic line describing Gradle|https://docs.gradle.org/current/userguide/userguide.html]]

***

## Mandatory tasks

A build.gradle file must at least define the following tasks :
* Wrapper task
* Build task
* Test task
* Stage task 
* Docker task

Each of these tasks will define a beforeTask and an afterTask, at least for logging purpose.

### Wrapper task
A default task used to download the Gradle Wrapper tools, which ensure the use of a single and only version of gradle, embedded in the project's root. The task will define the gradle version, and the gradle distribution url.

```gradle
task wrapper(type: Wrapper) {
    gradleVersion = 2.9
    distributionUrl = "https://services.gradle.org/distributions/gradle-$gradleVersion-all.zip"
}
```
### Build task

A default out of the box gradle task used to build the sources. Generally, the task will only consists in defining the plugin to apply, in our case spring boot plugin.

```gradle
apply plugin: 'spring-boot'
```

### Test task

A default out of the box gradle task to run the unit test and check whether the tests are OK or KO.

```gradle
```

### Stage task

A custom gradle task used to build project's artifact, ideally a standalone runnable jar. This task will define the path from where the artifact should be retrieved, the path where to deploy the built artifact and the proper name to give to the artifact.

```gradle
task stage(type: Copy, dependsOn: [clean, build]) {
    from jar.archivePath
    into project.rootDir
    rename {
        'app.jar'
    }
}
```

### Docker task

A custom docker task used to create the docker runnable container, nesting the runnable artifact and all required runtime ressources.

```gradle
```
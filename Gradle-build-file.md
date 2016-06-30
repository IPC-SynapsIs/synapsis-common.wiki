## Gradle in one line

[[A single magic line describing Gradle|https://docs.gradle.org/current/userguide/userguide.html]]

***

## Mandatory tasks

A build.gradle file must at least define the following tasks :
* Build task
* Test task
* Stage task 
* Docker task

Each of these tasks will define a beforeTask and an afterTask, at least for logging purpose.

### Build task

A default out of the box gradle task used to build the sources.

### Test task

A default out of the box gradle task to run the unit test and check whether the tests are OK or KO.

### Stage task

A custom gradle task used to build project's artifact, ideally a standalone runnable jar.

### Docker task

A custom docker task used to create the docker runnable container, nesting the runnable artifact and all required runtime ressources.

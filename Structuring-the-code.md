## Introduction
Each and every microservice, in a given technology must respect the following layout.  
This layout is built upon the applicative layer we intend to use, and may evolve considering the needs.

***

## Microservice tree

```
    src
    |___main
    |   |___resources
    |       |___docker
    |   |___java
    |       |___org
    |           |___ipc
    |               |___synapsis
    |                   |___$resourceName
    |                       |___$resourceServerClass.java
    |                       |___bean
    |                       |___dao
    |                       |___proxy
    |                       |___service
    |                       |___resource
    |___test
        |___resources
        |___java
```

## Common files

Each microservice must contains its own [[gradle|Gradle build file]] build files and its own docker files.
These two softwares are described more deeply in proper specific pages.

### Gradle build file

Gradle must always be used through Gradle Wrapper in order to ensure using the same version on each developer environment.
In consequence, at the root of the microservice's repository each microservice must include these files :

```java
    /** Contains the different build targets and instruction **/
    build.gradle
    /** Contains the global variables used in the gradle build files **/
    settings.gradle
    /** Gradle Wrapper unix script **/
    gradlew
    /** Gradle Wrapper windows script **/
    gradlew.bat
```

### Docker container file

Docker will be used to deploy microservices on each environment. A Dockerfile, describing the content of the Docker container, must be placed in docker folder, nested in the main/resources folder.
The Docker container must be built in the gradle package target.

***
    
## Interactions between layers

Each package listed above represents a layer. A microservice must be a single project, a single gradle module.
**Each layer knows only its subsequent layer** and only the subsequent layer, which states the following rules :
* A class in the layer can only use class from the subsequent layer, multiple if needed, and method from it own class. Exception made for :
    * The beans which are transverse
    * The util classes which are transverse
* A class in the layer does not know the sibling class or parent layer
* Layers can't be bypassed
* Each layer have a defined purpose

![Layers](https://github.com/IPC-SynapsIs/synapsis-common/blob/master/wiki/img/Layers.png)

### Resource layer
* Handle the rest request
* Validate the input data format
* Dispatch to [[service layer|https://github.com/IPC-SynapsIs/synapsis-common/wiki/Microservice-template#service-layer]]
* Handle functional or technical error and provide a transfer error (http)
* Returns consumer ready datas

### Service layer
* Contains the business code
* Transform the provided datas according to business rules
* Raises functional error
* Consumes [[proxy layer|https://github.com/IPC-SynapsIs/synapsis-common/wiki/Microservice-template#proxy-layer]]
* Returns consumer ready datas

### Proxy layer
* Contains the data providing code
* Transform the provided datas to match the persistency or interfaces format
* Determine whether to call the [[dao layer|https://github.com/IPC-SynapsIs/synapsis-common/wiki/Microservice-template#dao-layer]] or an [[other system|https://github.com/IPC-SynapsIs/synapsis-common/wiki/Microservice-template#dao-layer]]
* Raises technical error
* Returns business ready datas

### Dao Layer
* Contains the persistency code
* Controls and ensures data integrity
* Retrieve datas from the [[persistency layer|https://github.com/IPC-SynapsIs/synapsis-common/wiki/Microservice-template#dao-layer]]
* Returns raw datas

### Persistency layer
* Stores the datas for futur usage
* Do not contains any custom code, generally software or filesystem

### Other system
* Any other microservice or external service provider
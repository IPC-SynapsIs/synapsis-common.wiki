## Introduction
Each and every microservice, in a given technology must respect the following layout.  
This layout is built upon the applicative layer we intend to use, and may evolve considering the needs.

## Microservice tree

```
    Dockerfile
    src
    |___main
    |   |___resources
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

## Interactions between layers

![Layers](https://github.com/IPC-SynapsIs/synapsis-common/blob/master/wiki/img/Layers.png)

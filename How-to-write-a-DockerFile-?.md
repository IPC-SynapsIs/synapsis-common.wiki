Dockerfile is a single file with instruction.
The instructions is:
* **FROM** : Set the image with which you will start
* **MAINTAINER** : Author information
* **RUN** : Starts a command
* **ADD** : To copy a file from the host or from a URL
* **EXPOSE** : For to open a port
* **CMD** : Default command after starting the container

###Example of Dockerfile :
```
FROM java:8
ADD build/libs/synapsis-cv*.jar /app/synapsis-cv.jar
ADD src/main/resources/docker/run.sh /app/
RUN chmod +x /app/synapsis-cv.jar
RUN chmod +x /app/run.sh
EXPOSE 8080
ENTRYPOINT ["bash","run.sh"]
WORKDIR /app
```

* **FROM java:8** : I start with an image that contains java 8, for another image check this site : https://hub.docker.com/
* **ADD build/libs/synapsis-cv*.jar /app/synapsis-cv.jar** : Send my jar to Docker image
* **ADD src/main/resources/docker/run.sh /app/** : Send this script for start my application, in this file you can find ``` java -jar synapsis-cv.jar ```
* **RUN chmod +x []**: simple command linux
* **EXPOSE 8080** : My application is running on port 8080, i open this port
* **ENTRYPOINT ["bash","run.sh"]** : This is a default command starting the container 
* **WORKDIR /app** : Configure default workdir

### How to use this Dockerfile ? :
1. The firt step, we need create an image docker with this file, for this on you can execute this command ``` docker build -t image-name -f path/to/Dockerfile . ```
2. Now you can work with this image, ``` docker run -d -p 8080:8080 synapsis/cv bash```, i use a flag -d to start in the background, and i use -p 8080:8080 for mapping port between host machine and image docker

#  How to use external configuration ?
The server configuration is present on : https://github.com/IPC-SynapsIs/synapsis-configuration
it is configured for use the properties/yml on : https://github.com/IPC-SynapsIs/synapsis-properties
for each application is associated with a folder, for exemple for the application synapsis-cv you can find the properties/yml for this application on https://github.com/IPC-SynapsIs/synapsis-properties/tree/master/synapsis-cv

# Exemple Synapsis-cv

For use the external config, you need init only two properties : 
* ***spring.application.name:*** name of the application on application.yml
* ***spring.cloud.config.uri:*** url configuration server on bootstrap.yml

![Layers](https://github.com/IPC-SynapsIs/synapsis-common/blob/master/wiki/img/confProjet.png)


On https://github.com/IPC-SynapsIs/synapsis-properties/synapsis-cv you find several files:
* ***synapsis-cv.yml*** : is always charged
* ***synapsis-cv-dev.yml*** : is charged if dev profile is actived
* ***synapsis-cv-prod.yml*** : is charged if prod profile is actived

![Layers](https://github.com/IPC-SynapsIs/synapsis-common/blob/master/wiki/img/properties.PNG)

you can add multiple profiles on the following syntax : ***[Application name]-[profile name].yml***

for check if your properties is correctly charged you need to visit <Configuration server>/[Application name]/[profile name]
for exemple : 
* http://52.57.58.222:8888/synapsis-cv/dev
* http://52.57.58.222:8888/synapsis-cv/prod

if you visit http://52.57.58.222:8888/synapsis-cv/trololo, you see only synapsis-cv.yml properties, trololo profile do not exist 

# Start with a profile x
For this you need change the properties ***spring.profiles.active***

* java -jar -Dspring.profiles.active=prod synapsis-cv.jar

if you start your application without specied ***spring.profiles.active***, the default value is "default"





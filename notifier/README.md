# Notifier API

## Objective
Creating REST Spring Boot API

## Technology Stack
* Spring Boot
* MYSQL 
* Helm

## Prerequisites
* JAVA(JDK)
* Docker
* Helm

## Running application locally
- Run following commands in the root directory
```
$ mvn package
$ cd target
$ java -jar notifier-latest.jar
```
* Shutdown application locally
```
$ ctrl+c
```

## Build Docker image
```
$ docker build -t <image-name> .
```

## Run application by Docker image
```
$ docker run --rm -p 9094:9094 <image-name>
```
The application should be running and listening for HTTP requests on port 9094 on localhost<br/>
http://localhost:9094/

## Deploy application on Kubernetes Cluster
```
$ helm install notifier ./helm/
```

## Uninstall application on Kubernetes Cluster
```
$ helm delete notifier
```

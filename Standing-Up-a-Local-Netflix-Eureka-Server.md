This guide walks you through the process of standing up and consuming the Netflix Eureka server.

## What you’ll need
* About 15 minutes
* A favorite text editor or IDE
* JDK 1.8 or later
* Gradle 4+ or Maven 3.2+

## Standing Up a Local Netflix Eureka Server

Here I will consider two different ways of standing up a local instance of  Netflix Eureka. If you are not familiar with Eureka, it provides a central registry where (micro)services can register themselves and client applications can use this registry to look up specific instances hosting a service and to make the service calls. 

## Step by step

Open "Discrover.Eureka" folder in your solution folder.

### For Windows OS users

Execute gradle.

> gradlew bootRun

### For Unix OS Users

Execute gradle.

> gradle bootRun

Eureka server runs default on 8761

Go to http://localhost:8761 to see binded services

Well done.




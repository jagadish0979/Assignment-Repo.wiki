Welcome to the Assignment-Repo wiki!

Cognizant Assignment Project
=============================
Getting Started
----------------
These instructions will get you a copy of the project up and running on your local machine for development and testing purposes. See deployment for notes on how to deploy the project on a live system.

Prerequisites
-------------
You need to install JDK 1.8

Deployment
----------
Consul Execution
Download consul.zip file from the shared location.
Extract to a folder
Go to command prompt
Go to consul folder
Rename consul.txt to consul.exe
Execute consul.cmd (It’s a prerequisite for spring boot application)
Go to URL : http://localhost:8050/ui - Here we can see consul container ui consists of all services
Initially we will be having only consul service is running.
Spring Boot Application Excecution
Download CognizantAssignments project from the shared location
Go to command prompt
Go to CognizantAssignments project root folder
Execute run.cmd
After executing run.cmd it will build and start the application
Go to URL : http://localhost:8050/ui - Here we can see consul container ui consists of all services
We can see three services running.
make sure consul, CognizantAssignments-service and CognizantAssignments-Service-management are running with out any issues
Go to Spring Boot Application URL http://localhost:9080/assignments
You will get a login page
Login to the application using admin/admin.
If user failed to login following screen will get displayed it will redirect to error login page
if success it will go to the main page
Testing
JUnit Test cases written for all functionalities. All test cases are getting passed. While executing Spring Boot Application we can see all the tests passed in the maven build.
Perform end to end manual functional testing once basing on functionalities availbale on the application.
Download the TestData folder for manual testing.
Technologies Used
Java 8 Version Spring Boot - Microservices Angular JS - Javascript Framework Maven - Dependency Management

Versioning
We have used github for versioning. For the versions available, see the branches & tags on this repository.

Authors
JAGADISH ANALA

License
This project is an assignment project
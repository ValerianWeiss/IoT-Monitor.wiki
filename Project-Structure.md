In General the Application consists out of 7 components:

* A Authentication server (Spring Boot Microservice)
* A Resource server (Spring Boot Microservice)
* A Websocket server (Spring Boot Microservice)
* A service registry (Spring Boot Microservice)
* A API gateway (Spring Boot Microservice)
* A MySql database
* A Tomcat web server which contains the Vue front end

![Diagram of project structure](https://github.com/ValerianWeiss/IoT-Monitor/blob/c19b6e902882070451aa90d8d7812113d45d9509/ProjectStructure.PNG)

# Authentication server
The Authentication server is managing the authentication and authorization of the users. That means if a user wants to login or register, the user is talking to the Authentication server. If a user is requesting a resource (e.g. GET-Request) on the Resource server which is protected and you have to be logged in to get a response, the Resource server will send a request to the Authentication server, and asks him if the user is logged in.
To validate if a user is logged in, JWTs are used. So as a users you will always send a JWT with your requests, which can be validated.

# Resources server
The Resource server is a gateway to the Database and offers a REST-API which the User can access via the Vue front end. The data which will be returned will be visualized in the front end.

# Websocket server
The Websocket server is the access point for the websocket clients from the Vue front end. So this Microservice contains a Websocket Broker which publishes messages to certain topics.
It also offers an REST-API to add data points for to some topics, which are getting published immediately. All data points which are getting received will be stored in the Database.

# Tomcat web server which contains the Vue front end
The webserver offers the Vue application which is a Single Page Application (SPA). The front end is interacting with the backend via REST and websockets. The Vue application is also using Vuex and Vue Router. To protect certain routes in the SPA there is a routine in the Vue Router object which is talking to the Authentication server.



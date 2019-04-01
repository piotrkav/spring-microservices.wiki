# Spring Boot Microservices

### Architecture
Project was written with usage of:
* Spring Boot services
* Netflix Eureka
* Netflix Zuul
* MongoDB
* RabbitMQ
### Description
Project simulates processes of fabric creation in a company.
It is divided to 2 services:
* fabric-service
* order-service

Services are registered in Eureka Discovery Serice.
Both are running on diffrent ports, but are accessable on port 8765, 
as Netflix Zuul Gateway redirects with usage of the discovery service.


***
![Microservices architecture](services/PSIDI_component_diagram.png)

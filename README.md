# Migration de Eureka vers Consul

Projet de migration d'un système de découverte de services de Eureka vers Consul.

## Fonctionnalités

- Découverte de services avec Consul
- Enregistrement automatique des microservices
- Gateway avec routage dynamique
- Health checks intégrés

## Technologies

- Spring Boot 3.2.0
- Spring Cloud Consul
- Spring Cloud Gateway
- MySQL
- Maven

## Installation

1. Démarrer Consul :
   ```bash
   consul agent -dev
   ```

2. Lancer les services :
   ```bash
   # Service Client
   cd client
   mvn spring-boot:run

   # Service Car
   cd car
   mvn spring-boot:run

   # Gateway
   cd gateway
   mvn spring-boot:run
   ```

3. Accéder à Consul UI : http://localhost:8500

## Structure

- `client/` : Microservice client (port 8088)
- `car/` : Microservice car (port 8082)
- `gateway/` : API Gateway (port 8888)

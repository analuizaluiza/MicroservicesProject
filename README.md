# Microservices Project

Projeto desenvolvido para explorar a arquitetura de microsserviços utilizando Java, Spring Boot e Spring Cloud. A aplicação é composta por serviços independentes, com descoberta de serviços e integração com bancos de dados relacionais e não relacionais.

## Arquitetura

O projeto é dividido em quatro microsserviços, cada um com uma responsabilidade específica:

| Serviço | Descrição |
|---|---|
| **Cloud Gateway** | Ponto de entrada da aplicação, responsável por receber e encaminhar as requisições aos microsserviços. |
| **Service Registry** | Gerencia o registro e a descoberta dos serviços utilizando Netflix Eureka. |
| **School Service** | Serviço responsável pelos dados de escolas, utilizando MySQL e Spring Data JPA. |
| **Student Service** | Serviço responsável pelos dados de estudantes, utilizando MongoDB e Spring Data MongoDB. |

## Tecnologias utilizadas

- **Java 17** — linguagem de programação.
- **Spring Boot 3.3.4** — desenvolvimento dos microsserviços.
- **Spring Cloud 2023.0.3** — integração e gerenciamento da arquitetura.
- **Spring Cloud Gateway** — roteamento de requisições.
- **Netflix Eureka** — registro e descoberta de serviços.
- **Spring Data JPA** — persistência de dados relacionais.
- **MySQL** — banco de dados relacional.
- **Spring Data MongoDB** — integração com banco de dados NoSQL.
- **MongoDB** — armazenamento de documentos.
- **Lombok** — redução de código repetitivo.
- **Maven** — gerenciamento de dependências e build.

## Estrutura do projeto

O projeto está organizado em quatro microsserviços backend e uma aplicação frontend, responsável pela interface de interação com o usuário.

```text
MicroservicesProject/
│
├── cloudgateway/
│   └── src/main/
│       ├── java/com/hexagon/cloudgateway/
│       │   └── CloudgatewayApplication.java
│       └── resources/
│           ├── application.properties
│           └── application.yml
│
├── school-service/
│   └── src/main/
│       ├── java/com/hexagon/schoolservice/
│       │   ├── SchoolServiceApplication.java
│       │   ├── controller/
│       │   │   └── SchoolController.java
│       │   ├── entity/
│       │   │   └── School.java
│       │   ├── repository/
│       │   │   └── SchoolRepository.java
│       │   └── service/
│       │       └── SchoolService.java
│       └── resources/
│           └── application.properties
│
├── serviceregistry/
│   └── src/main/
│       ├── java/com/hexagon/serviceregistry/
│       │   └── ServiceRegistryApplication.java
│       └── resources/
│           └── application.properties
│
├── studentservice/
│   └── src/main/
│       ├── java/com/hexagon/studentservice/
│       │   ├── StudentServiceApplication.java
│       │   ├── controller/
│       │   │   └── StudentController.java
│       │   ├── dto/
│       │   │   ├── School.java
│       │   │   └── StudentResponse.java
│       │   ├── model/
│       │   │   └── Student.java
│       │   ├── repository/
│       │   │   └── StudentRepository.java
│       │   └── service/
│       │       └── StudentService.java
│       └── resources/
│           └── application.properties
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── .gitignore
│   ├── README.md
│   ├── babel.config.js
│   ├── jsconfig.json
│   ├── package.json
│   ├── package-lock.json
│   ├── server.js
│   └── vue.config.js
│
├── index.html
└── README.md

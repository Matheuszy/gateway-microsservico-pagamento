# Gateway - API Gateway com Spring Cloud

Um API Gateway construído com **Spring Cloud Gateway** e **Netflix Eureka** para roteamento e descoberta dinâmica de serviços em uma arquitetura de microsserviços.

## 🚀 Características

- **Spring Cloud Gateway**: Roteamento inteligente e dinâmico de requisições
- **Netflix Eureka**: Descoberta automática de serviços
- **Spring Boot 4.0.6**: Framework moderno e eficiente
- **Java 17**: Última versão LTS de Java
- **Actuator**: Monitoramento e gerenciamento da aplicação
- **Locator Dinâmico**: Descoberta automática de serviços com Eureka

## 📋 Pré-requisitos

- Java 17 ou superior
- Maven 3.6.0 ou superior
- Eureka Server rodando em `http://localhost:8081/eureka`

## 🔧 Configuração

### Propriedades da Aplicação

O arquivo `application.properties` contém as seguintes configurações:

```properties
spring.application.name=gateway
server.port=8082

# Eureka Configuration
eureka.client.serviceUrl.defaultZone=http://localhost:8081/eureka
spring.cloud.gateway.discovery.locator.enabled=true
spring.cloud.gateway.discovery.locator.lower-case-service-id=true

# Actuator
management.endpoints.web.exposure.include=info,health
management.endpoint.health.show-details=always
```

🏗️ Estrutura do Projeto

gateway/
├── src/
│   ├── main/
│   │   ├── java/codex/gateway/gateway/
│   │   │   └── GatewayApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
│       └── java/codex/gateway/gateway/
│           └── GatewayApplicationTests.java
├── pom.xml
└── README.md


▶️ Como Executar

mvn clean package

Executar a aplicação:

mvnw.cmd spring-boot:run


🔗 Roteamento de Serviços
O gateway usa o Eureka para descobrir serviços automaticamente. Quando um serviço está registrado no Eureka, você pode acessá-lo através do gateway:
http://localhost:8082/{service-name}/{endpoint}

👨‍💻 Autor
Desenvolvido por Matheus

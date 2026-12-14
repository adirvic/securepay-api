# SecurePay API

Projeto de estudo: uma API de pagamentos construída para praticar conceitos de
segurança, boas práticas e design patterns, com exemplos do que fazer e do que
não fazer.

## Stack

- Java 21
- Spring Boot 4.2 (Web MVC, Security, Validation)
- Maven (via Maven Wrapper)

## Como rodar

```bash
./mvnw spring-boot:run      # Linux/macOS
mvnw.cmd spring-boot:run    # Windows
```

## Como testar

```bash
./mvnw test
```

## Objetivos de estudo

Cada funcionalidade é desenvolvida em uma branch `feature/task-N-...` e, sempre
que fizer sentido, acompanhada de um exemplo do jeito errado (❌) e do jeito
certo (✅), com a explicação do porquê.

- [ ] Task 1: Security filter chain

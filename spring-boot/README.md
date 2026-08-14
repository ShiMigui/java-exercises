# Spring Boot

APIs REST desenvolvidas com **Spring Boot** + JPA/Hibernate. Cada projeto é um Maven wrapper (`mvnw`) e pode ser executado com `./mvnw spring-boot:run`.

## Projetos

| Projeto | Descrição |
|---|---|
| [java-web-workshop](./java-web-workshop/) | API REST de departamentos e vendedores (workshop do curso). |
| [java-web-user-orders](./java-web-user-orders/) | API REST de pedidos: `User`, `Order`, `Payment`, `Product`, `Category`, com relacionamentos e enums. |
| [atividade-poo](./atividade-poo/) | Atividade de POO (FATEC) — CRUD de pessoas, funcionários e experiências profissionais. |

## Executando

```bash
cd <projeto>
./mvnw spring-boot:run
```

A API sobe em `http://localhost:8080`. As aplicações usam o banco H2 em memória (perfil de desenvolvimento).

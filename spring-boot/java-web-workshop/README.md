# java-web-workshop

API REST de **departamentos e vendedores** construída com Spring Boot (workshop do curso de Java).

## Endpoints

- `/departments` — CRUD de departamentos
- `/sellers` — CRUD de vendedores
- `/sellers/department/{id}` — vendedores por departamento

## Stack

- Spring Boot + Spring Data JPA
- Banco H2 (dev) / PostgreSQL
- Tratamento de exceções com `@RestControllerAdvice`

## Executando

```bash
./mvnw spring-boot:run
```

Disponível em `http://localhost:8080`.

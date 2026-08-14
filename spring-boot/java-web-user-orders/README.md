# java-web-user-orders

API REST de **usuários e pedidos** construída com Spring Boot (projeto do curso de Java Web).

Permite criar, listar, atualizar e deletar recursos via requisições HTTP:

- `User` — usuários
- `Order` — pedidos (com enum de status)
- `Payment` — pagamentos
- `Product` — produtos
- `Category` — categorias

## Stack

- Spring Boot + Spring Data JPA
- Mapeamento de entidades com chave composta (`entities/pk`)
- Enums (`OrderStatus`) e relações 1:N / N:N
- População inicial via `CommandLineRunner`

## Executando

```bash
./mvnw spring-boot:run
```

Disponível em `http://localhost:8080`. Para testar os endpoints, use o Insomnia/Postman ou o endpoint raiz `GET /users`.

## Exemplos de endpoints

| Método | Rota |
|---|---|
| GET | `/users`, `/users/{id}` |
| POST | `/users` |
| PUT | `/users/{id}` |
| DELETE | `/users/{id}` |
| GET | `/orders`, `/products`, `/categories` |

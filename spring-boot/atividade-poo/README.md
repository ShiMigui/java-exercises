# atividade-poo

Atividade de **Programação Orientada a Objetos** (FATEC PG) — API REST em Spring Boot para cadastro de pessoas, funcionários e experiências profissionais.

## Funcionalidades

- CRUD de `Pessoa` e `Funcionario`
- CRUD de `ExperienciaProfissional` vinculada a uma pessoa
- Relacionamentos JPA (`@OneToMany`, `@ManyToOne`)
- Tratamento global de exceções

## Endpoints principais

- `POST /pessoas` — cadastrar pessoa
- `POST /pessoas/{id}/experiencias` — adicionar experiência profissional
- `GET /pessoas/{id}` — consultar pessoa com experiências

## Executando

```bash
./mvnw spring-boot:run
```

Disponível em `http://localhost:8080`.

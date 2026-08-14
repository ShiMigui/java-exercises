# demo-dao-jdbc

Exemplo do padrão **DAO (Data Access Object)** com JDBC e MySQL, estudado no curso de Java.

## Funcionalidades

- CRUD de `Seller` e `Department`
- Uso de `PreparedStatement`, transações e rollback
- Tratamento de exceções de banco (`DBException`, `DBIntegrityException`)

## Configuração

Edite [DB.properties](./DB.properties) com as credenciais do seu MySQL:

```properties
user=root
password=root
dburl=jdbc:mysql://localhost:3306/mybdjdbc
```

Crie o banco e as tabelas executando [script.sql](./script.sql).

## Executando

```bash
javac -cp . src/application/Program.java
java -cp . src.application.Program
```

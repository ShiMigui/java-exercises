# DAO JDBC

Aplicação de exemplo usando o padrão **DAO (Data Access Object)** com JDBC e MySQL. Demonstra o uso de `PreparedStatement`, transações e tratamento de exceções em banco de dados.

## Estrutura

```
demo-dao-jdbc/
├── DB.properties      # credenciais de conexão
├── script.sql         # script de criação das tabelas (Seller, Department)
└── src/
    ├── application/   # ponto de entrada (Program.java)
    ├── model/
    │   ├── dao/       # interfaces DAO
    │   ├── daos/impl/ # implementações JDBC
    │   └── entities/  # entidades (Seller, Department)
    └── db/            # conexão e exceções de banco
```

## Executando

1. Crie o banco usando [script.sql](./demo-dao-jdbc/script.sql).
2. Ajuste as credenciais em [DB.properties](./demo-dao-jdbc/DB.properties).
3. Execute:

```bash
cd demo-dao-jdbc
javac -cp . src/application/Program.java
java -cp . src.application.Program
```

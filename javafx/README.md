# JavaFX Desktop

Aplicações desktop CRUD construídas com **JavaFX** e **FXML**, aplicando os padrões MVC/MVP e DAO.

## Projetos

### [javafx-workshop](./javafx-workshop/)

CRUD de vendedores (Sellers) e departamentos (Departments) com JavaFX. Arquitetura em camadas (GUI → Service → DAO), usando dados locais em memória e FXML para as telas.

### [javafx-seller](./javafx-seller/)

Versão ampliada do CRUD de departamentos com JavaFX. Inclui:

- Padrões DAO e Service com interfaces (`IEntity`, `IEntityDao`, `IEntityService`)
- Confirmações e alertas customizados (`AlertBuilder`, `ConfirmationBuilder`)
- Restrições em campos de texto (`TextfieldConstraint`)
- Persistência em memória com dados locais

## Executando

Ambos os projetos são feitos para IDE (Eclipse/IntelliJ com SceneBuilder). Abra a pasta do projeto na IDE e execute a classe `application/Main.java` (ou o arquivo `.fxbuild` no Eclipse).

> Os arquivos `.project`/`.classpath` são do Eclipse.

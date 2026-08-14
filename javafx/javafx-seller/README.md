# javafx-seller

Aplicação desktop CRUD de **departamentos** com JavaFX, evoluída a partir do `javafx-workshop`.

## Destaques

- Padrões **DAO** e **Service** com interfaces genéricas (`IEntity`, `IEntityDao`, `IEntityService`)
- Alertas e diálogos de confirmação reutilizáveis
- Restrições de entrada em campos de texto
- Persistência em memória (dados locais)

## Estrutura

```
src/
├── application/Main.java        # entrada da aplicação
├── gui/                         # telas FXML + controllers
└── model/
    ├── entities/dao/            # DAOs e factory
    ├── interfaces/              # contratos genéricos
    ├── services/                # regra de negócio
    └── db/                      # conexão e exceções
```

## Executando

Abra na IDE (Eclipse/IntelliJ) com suporte a JavaFX e execute `application/Main.java`.

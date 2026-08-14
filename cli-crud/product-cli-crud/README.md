# product-cli-crud

CRUD de produtos via **linha de comando** em Java puro.

## Funcionalidades

- Cadastrar, listar, atualizar e remover produtos
- Validação de entrada com `InputHandler`
- Persistência em memória (lista de produtos)

## Estrutura

```
src/
├── App.java                 # ponto de entrada e menu
├── InputHandler.java        # leitura/validação de entradas
└── entities/
    ├── Product.java         # entidade Produto
    └── ProductRepository.java  # repositório em memória
```

## Executando

```bash
javac src/App.java
java -cp src App
```

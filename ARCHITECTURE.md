# Arquitetura do Pokémon API

Este documento detalha a arquitetura do sistema Pokémon API para auxiliar no entendimento e na manutenção do projeto.

## Visão Geral

Pokémon API é uma aplicação backend RESTful escrita em Go, que gerencia dados de pokémons em um banco PostgreSQL.

## Componentes Principais

- **Client**: Consome a API via HTTP.
- **Server**: Aplicação Go que recebe e processa requisições.
- **Middleware**: Responsável por CORS e logging de requests.
- **Handler**: Contém a lógica dos endpoints relacionados a pokémons.
- **Store**: Camada de persistência usando PostgreSQL.
- **Database**: Banco de dados PostgreSQL.

## Fluxo de Dados

1. O cliente realiza uma requisição HTTP.
2. Middleware processa a requisição (CORS, logging).
3. Handler executa a lógica de negócio.
4. Store realiza operações no banco.
5. Resposta é enviada ao cliente.

## Diagramas

```mermaid
flowchart TD
    Client -->|HTTP Requests| Server[API HTTP Server]
    Server --> Middleware[Middleware (CORS, Logging)]
    Server --> Handler[PokemonHandler]
    Handler --> Store[PokemonStore (Postgres)]
    Store -->|SQL Queries| Database[(Postgres DB)]

subgraph Server Application
    Middleware --> Handler
end
```

## Escalabilidade

- O servidor está preparado para lidar com múltiplas conexões HTTP concorrentes, beneficiando-se do modelo concorrente do Go.
- O uso do PostgreSQL suporta escalabilidade horizontal do banco quando configurado adequadamente.

## Considerações Finais

Este documento deve ser atualizado conforme o sistema evoluir e novas funcionalidades forem adicionadas.
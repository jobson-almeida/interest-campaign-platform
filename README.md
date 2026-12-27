# Interest Campaign Platform

API REST para gerenciamento de campanhas segmentadas por interesses, desenvolvida com Node.js, TypeScript e Prisma e organizada com princípios de Clean Architecture.

A plataforma foi concebida para conectar participantes ou públicos aos interesses associados às campanhas. Esse modelo pode representar voluntários inscritos em ações sociais, consumidores interessados em conteúdos e ofertas ou outros públicos que precisam ser relacionados a campanhas específicas.

O projeto disponibiliza operações de cadastro, consulta, atualização e exclusão para interesses, usuários, posts e campanhas, com persistência em PostgreSQL e documentação interativa em Swagger.

## Visão do domínio

O domínio é formado por quatro recursos principais:

- **Interesses:** temas ou categorias usados para segmentar usuários e campanhas.
- **Usuários:** participantes, clientes ou voluntários que informam seus interesses.
- **Campanhas:** ações com nome, texto, público por interesses, período de duração e status.
- **Posts:** publicações associadas aos usuários da plataforma.

Uma campanha pode estar relacionada a um ou mais interesses e possuir uma data inicial e uma data final. Essa combinação permite representar cenários de marketing, ações sociais, campanhas de voluntariado, comunicação dirigida ou divulgação de conteúdo segmentado.

O projeto não representa necessariamente uma rede comunitária: os usuários podem ser voluntários, consumidores ou participantes de uma ação. As publicações podem ser usadas como atualizações, interações ou conteúdo vinculado a esse público.

## Funcionalidades

- CRUD de interesses, usuários, posts e campanhas.
- Persistência de dados com Prisma ORM e PostgreSQL.
- Validação de regras de negócio nas camadas de aplicação e domínio.
- Relações entre usuários, interesses, posts e campanhas.
- Documentação interativa da API com Swagger UI.
- Testes de integração com Vitest.
- Ambiente de desenvolvimento containerizado com Docker Compose.

## Tecnologias

- Node.js 24
- TypeScript 7
- Express 5
- Prisma 7
- PostgreSQL
- Vitest 5
- Swagger UI
- Docker e Docker Compose

## Pré-requisitos

- Docker
- Docker Compose

O ambiente de desenvolvimento já inclui a configuração do banco de dados. Não é necessário criar um arquivo `.env` para executar o projeto com Docker Compose.

## Executar localmente

Na raiz do projeto, execute:

```bash
docker compose up --build
```

O Compose:

- cria a aplicação e o banco PostgreSQL;
- aplica as migrações do Prisma;
- inicia a API na porta `3000` do container;
- disponibiliza a API em `http://localhost:4000`.

Para interromper os serviços, pressione `Ctrl+C` no terminal onde o Compose está em execução e, em seguida, execute:

```bash
docker compose down
```

Os dados do PostgreSQL são armazenados no diretório `postgres/` e permanecem disponíveis após reiniciar os serviços.

## Documentação da API

A documentação interativa está disponível em:

```text
http://localhost:4000/api-docs
```

A API disponibiliza os seguintes recursos:

| Recurso | Endpoints |
| --- | --- |
| Interesses | `GET /interests`, `POST /interests`, `GET /interests/:unique`, `PUT /interests/:unique`, `DELETE /interests/:id` |
| Usuários | `GET /users`, `POST /users`, `GET /users/:unique`, `PUT /users/:id`, `DELETE /users/:id` |
| Posts | `GET /posts`, `POST /posts`, `GET /posts/:id`, `PUT /posts/:id`, `DELETE /posts/:id` |
| Campanhas | `GET /campaigns`, `POST /campaigns`, `GET /campaigns/:id`, `PUT /campaigns/:id`, `DELETE /campaigns/:id` |

Os formatos de entrada e saída de cada rota estão descritos no Swagger UI.

## Executar os testes

Com os serviços em execução, acesse o container da aplicação:

```bash
docker compose exec application bash
```

Em seguida, execute:

```bash
npm test
```

Os testes são executados com Vitest e cobrem os casos de integração dos repositórios.

## Estrutura do projeto

```text
src/
├── application/       # Casos de uso da aplicação
├── domain/            # Entidades, regras e contratos do domínio
├── infra/             # Express, Prisma, controllers e adaptadores
├── index.ts           # Inicialização da aplicação
└── swagger.json       # Especificação OpenAPI
prisma/
└── schema.prisma      # Modelos e configuração do banco
tests/                 # Testes de integração
```

## Autor

Desenvolvido por [Jobson Almeida](https://github.com/jobson-almeida).

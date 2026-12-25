# BoardTasks (`BoarTaks`) — Quadro Kanban com Spring Boot + Front-end Web

![Java](https://img.shields.io/badge/Java-21-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![JavaScript](https://img.shields.io/badge/HTML%2FCSS%2FJS-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

Aplicação de quadro Kanban para organização de tarefas em colunas, com **API REST em Spring Boot** e **interface web em HTML, CSS e JavaScript puro** (incluindo tela dedicada de relatório de cards concluídos por período).

Escrevi também um artigo contando o processo de construção desse projeto no Medium: [Aplicando conhecimentos em desenvolvimento com Java](https://medium.com/@demanxier/aplicando-conhecimentos-em-desenvolvimento-com-java-0c272d941b0d).

## O que o sistema faz

- Cria cards de tarefas com validação de entrada (`@Valid`) e tratamento centralizado de erros (`GlobalExceptionHandler`).
- Movimenta cards entre colunas de status (`StatusColuna`).
- Atualiza a descrição de cards existentes.
- Filtra cards por status ou retorna o quadro completo.
- Gera relatório de tarefas concluídas dentro de um intervalo de datas (`inicio` e `fim`).

## Endpoints (`/api/v1/cards`)

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `POST` | `/api/v1/cards` | Cria um novo card |
| `GET` | `/api/v1/cards` | Lista cards (aceita query opcional `?status=...`) |
| `PUT` | `/api/v1/cards/{id}/move?newStatus=...` | Move um card para outra coluna |
| `PUT` | `/api/v1/cards/atualizar/{id}` | Atualiza a descrição de um card |
| `GET` | `/api/v1/cards/relatorio/concluido?inicio=...&fim=...` | Relatório de cards concluídos no período (ISO DateTime) |

## Como rodar localmente

Por padrão o projeto já sobe com banco **H2 em memória**, sem precisar instalar banco externo.

```bash
git clone https://github.com/Demanxier/BoarTaks.git
cd BoarTaks

mvn spring-boot:run
```

A API fica disponível em `http://localhost:8080/api/v1/cards` (console H2 em `http://localhost:8080/h2-console`).

Para abrir o front-end, basta servir ou abrir `src/main/resources/frontend/index.html` no navegador (com a API rodando na porta `8080`).

Se preferir usar **PostgreSQL**, defina as variáveis de ambiente `DB_URL`, `DB_USERNAME` e `DB_PASSWORD` antes de iniciar.

## Estrutura

```text
src/main/
├── java/com/demanxier/cards/
│   ├── CardsApplication.java
│   ├── controller/CardController.java
│   ├── dto/                        # Records e DTOs de entrada/saída
│   ├── exception/                  # GlobalExceptionHandler e CORS (WebConfig)
│   ├── model/                      # Card e enum StatusColuna
│   ├── repository/CardRepository.java
│   └── service/CardService.java
└── resources/
    ├── application.properties
    └── frontend/                   # index.html, relatorio.html, css/ e js/
```

## Licença

MIT — veja [LICENSE](LICENSE).

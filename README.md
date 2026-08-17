# projeto-datum

Repositório orquestrador da stack **Datum**: reúne os 4 microsserviços (como *git submodules*), a infraestrutura (MariaDB + RabbitMQ) e o `docker-compose.yml` que sobe a solução completa com um único comando.

## Função do serviço

Este repositório não contém código de aplicação — sua função é **compor e orquestrar** a stack Datum, um sistema de gestão de clientes com autenticação centralizada, consulta de score e atualização de status assíncrona. Ele fornece:

- Os **submódulos git** de cada microsserviço (`datum-srv-*`).
- A **infraestrutura como código** de apoio (`infra/`): schema/seed inicial do MariaDB e topologia (exchanges/filas/usuários) do RabbitMQ.
- O `docker-compose.yml` que builda as imagens (multi-stage, sem precisar de Maven/JDK no host) e sobe tudo — banco, mensageria e os 4 serviços — na rede `datum-net`, na ordem correta de dependência (`depends_on` + healthchecks).

## Serviços da stack

| Serviço | Porta | Função |
|---|---|---|
| [`datum-srv-auth`](https://github.com/alexmart001/datum-srv-auth) | `9000` | Authorization Server (OAuth2). Autentica usuários finais (grant customizado `password`) e emite os JWTs usados por toda a stack. |
| [`datum-srv-clientes`](https://github.com/alexmart001/datum-srv-clientes) | `8080` | API REST principal — CRUD de clientes. Orquestra chamadas ao serviço de score e publica/consome eventos no RabbitMQ. |
| [`datum-srv-score-cliente`](https://github.com/alexmart001/datum-srv-score-cliente) | `8090` | Serviço de consulta de score do cliente por CPF. Implementação atual é um **mock** (sempre retorna o mesmo score/classificação). |
| [`datum-srv-status-publisher`](https://github.com/alexmart001/datum-srv-status-publisher) | `8095` | Recebe solicitações de alteração de status de cliente e publica o evento de forma assíncrona no RabbitMQ (não altera o banco diretamente). |

## Tecnologias

| Categoria | Tecnologia |
|---|---|
| Linguagem / runtime | Java 21 |
| Framework | Spring Boot 3.5.x (Web, Data JPA, Validation, Actuator) |
| Segurança | Spring Security, Spring Authorization Server (OAuth2), OAuth2 Resource Server (JWT) |
| Mensageria | Spring AMQP (RabbitMQ) |
| Persistência | Hibernate / JPA, driver `mariadb-java-client` |
| Build | Maven (via `mvnw`, sem necessidade de Maven instalado no host) |
| Containers | Docker + Docker Compose (build multi-stage `eclipse-temurin:21-jdk`) |
| Banco de dados | MariaDB 12.3.2 |
| Mensageria (infra) | RabbitMQ 4.3.4 (com plugin de management) |

## Dependências (infraestrutura necessária para funcionar)

| Dependência | Usada por | Função |
|---|---|---|
| **MariaDB** (`datum-mariadb`) | `datum-srv-auth`, `datum-srv-clientes` | Banco `datum_db`: tabelas `tb_usuario` (autenticação) e `tb_cliente` (dados de clientes). Schema e dados de dev importados automaticamente na primeira subida (`infra/mariadb/init`). |
| **RabbitMQ** (`datum-rabbitmq`) | `datum-srv-clientes`, `datum-srv-status-publisher` | Mensageria assíncrona entre os serviços (ver [topologia](#topologia-do-rabbitmq) abaixo). Topologia importada de `infra/rabbitmq/definitions.json` a cada subida (idempotente). |

`datum-srv-score-cliente` não tem dependências de infraestrutura (stateless, sem banco/fila) — apenas expõe uma API HTTP mockada.

Credenciais e demais variáveis ficam em um arquivo `.env` na raiz (não versionado — ver `.gitignore`), consumido pelo `docker-compose.yml`.

## Arquitetura da solução

Visão geral de todos os componentes, com os principais fluxos entre eles:

```mermaid
flowchart LR
    subgraph EXT["Fora da stack"]
        POSTMAN["Cliente da API<br/>(Postman / app)"]
        ADMIN["Sistema/usuário ADMIN<br/>(solicita mudança de status)"]
        DOWNSTREAM["Consumidor externo<br/>da fila process-datum001"]
    end

    subgraph NET["docker-compose · rede datum-net"]
        AUTH["datum-srv-auth :9000<br/>Authorization Server"]
        CLIENTES["datum-srv-clientes :8080<br/>API de Clientes"]
        SCORE["datum-srv-score-cliente :8090<br/>Score (mock)"]
        STATUS["datum-srv-status-publisher :8095<br/>Publicador de status"]
        DB[("MariaDB :3306 - datum_db<br/>tb_usuario, tb_cliente")]
        MQ{{"RabbitMQ :5672<br/>mgmt :15672"}}
    end

    POSTMAN -- "1 · POST /oauth2/token<br/>grant_type=password" --> AUTH
    POSTMAN -- "2 · CRUD /customers<br/>Bearer JWT" --> CLIENTES
    ADMIN -- "POST /customers/{id}/status<br/>Bearer JWT (ADMIN)" --> STATUS

    CLIENTES -. "valida assinatura<br/>via /oauth2/jwks" .-> AUTH
    STATUS -. "valida assinatura<br/>via /oauth2/jwks" .-> AUTH

    CLIENTES -- "GET /scores/{cpf}" --> SCORE
    CLIENTES -- JPA --> DB
    AUTH -- JPA --> DB

    CLIENTES -- "publica CUSTOMER_CREATED<br/>(exchange datum001.topic)" --> MQ
    STATUS -- "publica CUSTOMER_STATUS_CHANGE<br/>(fila customer_status_changed)" --> MQ
    MQ -- "entrega CUSTOMER_STATUS_CHANGE" --> CLIENTES
    MQ == "fila process-datum001" ==> DOWNSTREAM
```

### Fluxo 1 — Autenticação, criação de cliente e consulta de score

```mermaid
sequenceDiagram
    actor U as Usuário (Postman)
    participant AUTH as datum-srv-auth
    participant CLI as datum-srv-clientes
    participant DB as MariaDB
    participant MQ as RabbitMQ
    participant SCORE as datum-srv-score-cliente

    U->>AUTH: POST /oauth2/token (grant_type=password)
    AUTH-->>U: access_token (JWT, claim "roles")

    U->>CLI: POST /customers (Bearer JWT, role ADMIN)
    CLI->>AUTH: valida assinatura (JWKS, cacheado)
    CLI->>DB: INSERT tb_cliente
    CLI->>MQ: publica CUSTOMER_CREATED<br/>(datum001.topic / usuarios.criados.cliente)
    CLI-->>U: 201 Created

    U->>CLI: GET /customers/{id}/score (Bearer JWT)
    CLI->>SCORE: GET /scores/{cpf}
    SCORE-->>CLI: score + classificação (mock)
    CLI-->>U: 200 OK
```

### Fluxo 2 — Alteração de status (assíncrona, via fila)

```mermaid
sequenceDiagram
    actor A as Sistema/usuário ADMIN
    participant STATUS as datum-srv-status-publisher
    participant AUTH as datum-srv-auth
    participant MQ as RabbitMQ<br/>(fila customer_status_changed)
    participant CLI as datum-srv-clientes
    participant DB as MariaDB

    A->>STATUS: POST /customers/{id}/status (Bearer JWT, role ADMIN)
    STATUS->>AUTH: valida assinatura (JWKS)
    STATUS->>MQ: publica CUSTOMER_STATUS_CHANGE
    STATUS-->>A: 202 Accepted

    MQ-->>CLI: entrega CUSTOMER_STATUS_CHANGE (@RabbitListener)
    CLI->>DB: UPDATE tb_cliente SET status = ...
```

### Topologia do RabbitMQ

| Exchange | Tipo | Fila | Routing key | Publicado por | Consumido por |
|---|---|---|---|---|---|
| `datum001.topic` | topic | `process-datum001` | `usuarios.criados.*` | `datum-srv-clientes` (evento `CUSTOMER_CREATED`) | Consumidor externo à stack (fila já existente, administrada fora deste repositório) |
| *(padrão, sem exchange dedicado)* | — | `customer_status_changed` | nome da fila (roteamento direto) | `datum-srv-status-publisher` (evento `CUSTOMER_STATUS_CHANGE`) | `datum-srv-clientes` (`CustomerStatusChangeListener`) |

Os exchanges `customer.events.exchange` e `customer.events.dlx` também são declarados em `infra/rabbitmq/definitions.json`, mas não estão em uso pelos serviços atuais (reservados para evolução futura, ex.: dead-lettering).

### Autenticação e autorização

- Todo Access Token é um **JWT assinado com RSA**, emitido apenas pelo `datum-srv-auth`, contendo a claim `roles` (`USER` ou `ADMIN`).
- `datum-srv-clientes` e `datum-srv-status-publisher` são **OAuth2 Resource Servers**: validam o token via JWKS (`{issuer}/oauth2/jwks`, descoberto automaticamente a partir do `issuer-uri`) — nenhum dos dois conhece a senha do usuário, apenas confia na assinatura do `datum-srv-auth`.
- Regra geral de autorização: `USER` pode consultar (GET); `ADMIN` pode consultar, criar, alterar e excluir/alterar status.
- `datum-srv-score-cliente` não valida token — é um serviço interno, chamado apenas por `datum-srv-clientes` via REST síncrono.

### Portas publicadas no host

| Serviço | Porta no host | Porta interna (rede `datum-net`) |
|---|---|---|
| `datum-srv-auth` | `9000` | `9000` |
| `datum-srv-clientes` | `8080` | `8080` |
| `datum-srv-score-cliente` | `8090` | `8090` |
| `datum-srv-status-publisher` | `8095` | `8095` |
| MariaDB | `3307` | `3306` (evita conflito com MariaDB nativo do host) |
| RabbitMQ (AMQP / management UI) | `5673` / `15673` | `5672` / `15672` (idem) |

## Como subir

```bash
git clone --recurse-submodules https://github.com/alexmart001/projeto-datum.git
cd projeto-datum
# criar o .env na raiz com as credenciais (DB_*, RMQ_*) - ver docker-compose.yml
docker compose up
```

Nenhum passo manual antes: os jars são compilados dentro dos próprios containers, e o schema/dados de dev do MariaDB e a topologia do RabbitMQ são importados automaticamente na primeira subida.

Usuários de exemplo (criados pelo `datum-srv-auth` na primeira subida, se a tabela `tb_usuario` estiver vazia): `admin`/`admin123` (role `ADMIN`) e `user`/`user123` (role `USER`).

```bash
curl -s -u postman-client:postman-secret -d "grant_type=password&username=admin&password=admin123" http://localhost:9000/oauth2/token
```

## Estrutura do repositório

```
projeto-datum/
├── docker-compose.yml        # orquestra banco, mensageria e os 4 serviços
├── infra/
│   ├── mariadb/init/         # schema + dados de dev (1ª subida)
│   └── rabbitmq/             # definitions.json + rabbitmq.conf (topologia)
├── datum-srv-auth/           # submódulo git
├── datum-srv-clientes/       # submódulo git
├── datum-srv-score-cliente/  # submódulo git
└── datum-srv-status-publisher/ # submódulo git
```

Cada submódulo tem seu próprio README com detalhes de função, tecnologias e arquitetura interna do serviço.

# Arquitetura do Sistema

> **Status:** documento oficial de referência para desenvolvimento no modelo *Spec-Driven Development* (SDD).
> **Base da análise:** código-fonte em `src/`, `prisma/schema.prisma`, `package.json`, `Dockerfile`, `docker-compose.yml`, `prisma.config.ts` e histórico Git (até o commit `b99a0b2`).
> **Convenção:** tudo que não puder ser comprovado diretamente no código está marcado como **Hipótese**.
> **Documentos relacionados:** [Objetivo do Sistema](./OBJETIVO_DO_SISTEMA.md) · [READMEs de módulos](../src/modules/README.md)

---

## 1. Visão Arquitetural

### 1.1 Estilo

O sistema é uma **API REST monolítica modular** (*modular monolith*), escrita em **Node.js (CommonJS)** com **Express 5**. Ela persiste dados relacionais no **PostgreSQL** via **Prisma ORM 7** (com o driver adapter `@prisma/adapter-pg`) e usa o **Redis** como armazenamento de chave-valor para carrinho, cache e refresh tokens.

Cada domínio fica em `src/modules/<dominio>/` e segue uma **arquitetura em camadas** interna:

```
Routes  →  Controller  →  Service  →  Repository  →  Prisma Client (PostgreSQL)
                             └──────────────────────→  Redis Client
```

### 1.2 Mapa de Diretórios

| Caminho | Papel | README |
|---|---|---|
| `src/server.js` | Composition root: cria o app Express, registra middlewares globais e rotas, sobe o servidor | [src/README.md](../src/README.md) |
| `src/config/` | Singletons de infraestrutura: Prisma, Redis e Logger | [config/README.md](../src/config/README.md) |
| `src/middlewares/` | Middlewares transversais: auth, erros, validação e logging | [middlewares/README.md](../src/middlewares/README.md) |
| `src/utils/` | Utilitários compartilhados: `AppError` e JWT | [utils/README.md](../src/utils/README.md) |
| `src/modules/auth` | Registro e login | [auth/README.md](../src/modules/auth/README.md) |
| `src/modules/users` | Perfil, atualização e exclusão de usuário | [users/README.md](../src/modules/users/README.md) |
| `src/modules/categories` | CRUD de categorias hierárquicas | [categories/README.md](../src/modules/categories/README.md) |
| `src/modules/products` | Catálogo e CRUD de produtos, com cache de listagem | [products/README.md](../src/modules/products/README.md) |
| `src/modules/cart` | Carrinho de compras guardado no Redis | [cart/README.md](../src/modules/cart/README.md) |
| `src/modules/orders` | Checkout e listagem de pedidos | [orders/README.md](../src/modules/orders/README.md) |
| `src/modules/payments` | Ciclo de vida do pagamento (stub) | [payments/README.md](../src/modules/payments/README.md) |
| `prisma/` | Schema do banco (modelos, enums, relações) | [prisma/README.md](../prisma/README.md) |

### 1.3 Diagrama de Componentes

```mermaid
flowchart LR
    Client["Cliente HTTP"] --> Server["server.js (Express)"]
    Server --> MW["middlewares/*"]
    Server --> AUTH[auth]
    Server --> USERS[users]
    Server --> CAT[categories]
    Server --> PROD[products]
    Server --> CART[cart]
    Server --> ORD[orders]
    Server --> PAY[payments]

    AUTH -->|userRepository| USERS
    ORD -->|cartService| CART
    ORD -->|productRepository| PROD
    ORD -.->|"redis.del cart:* (acoplamento oculto)"| CART
    ORD -.->|"tx.payment.create"| PAY
    PAY -.->|"tx.order.update"| ORD
    CART -.->|"prisma.product (sem repository)"| PROD

    subgraph Infra["config/"]
        DB[(PostgreSQL via Prisma)]
        RDS[(Redis)]
        LOG[Winston Logger]
    end

    AUTH --> RDS
    CART --> RDS
    PROD --> RDS
    ORD --> RDS
    USERS --> DB
    CAT --> DB
    PROD --> DB
    ORD --> DB
    PAY --> DB
    CART --> DB
```

Linhas tracejadas = acoplamentos que **violam** as regras da seção 3 (ver catálogo de débitos, seção 9).

---

## 2. Padrões Utilizados

| Padrão | Onde | Evidência |
|---|---|---|
| **Layered Architecture** | Todos os módulos (exceto `cart`, sem repository) | Arquivos `*Routes`, `*Controller`, `*Service` e `*Repository` |
| **Repository** | `users`, `categories`, `products`, `orders`, `payments` | Objetos literais que encapsulam chamadas `prisma.<model>.*` |
| **Singleton de módulo** | `config/database.js`, `config/redis.js`, `config/logger.js` | `module.exports` de uma única instância (cache de `require`) |
| **Objeto literal como serviço** | Controllers, services e repositories | `const xService = { metodo: async () => {} }`. Não há classes nem DI |
| **Erro operacional tipado** | `utils/AppError.js` + `middlewares/errorHandler.js` | `AppError(message, statusCode, code, details)` |
| **Middleware chain** | Rotas | `authMiddleware`, `adminOnly`, `validator[]` + `validateRequest` |
| **Cache-aside** | `productService.listProducts` | `redis.get` → miss → DB → `redis.set` com TTL de 60 s |
| **Unit of Work (transação)** | `orderRepository.createOrderTransaction`, `paymentService.confirmPayment/cancelPayment` | `prisma.$transaction(async tx => ...)` |
| **Snapshot de preço** | `OrderItem.price`, carrinho no Redis | Comentário no schema: "Preço snapshot no momento da compra" |
| **Eventos simulados** | `orderService.checkout`, `paymentService.confirmPayment` | Só `logger.info('Evento Emitido: ...')`. **Não há** broker nem publisher |
| **API versionada por prefixo** | `server.js` | `/api/v1/*` |

---

## 3. Regras Arquiteturais

> As regras abaixo são **normativas** para novas implementações. Quando o código atual as viola, a violação está catalogada na seção 9.

- **R1 – Fluxo de camadas unidirecional.** `Routes → Controller → Service → Repository`. Um Controller nunca acessa Repository, Prisma ou Redis.
- **R2 – Acesso a dados só no Repository.** Somente `*Repository.js` importa `config/database`. Services não usam `prisma` diretamente.
  *Violações atuais:* `cartService` (DT-10) e `paymentService` (DT-13).
- **R3 – Fronteira de módulo pelo Service.** Um módulo só consome outro pelo **Service público** dele, nunca pelo Repository nem pelo modelo Prisma de outro domínio.
  *Violações atuais:* `orderService → productRepository` (DT-11), `authService → userRepository` (DT-15), `orderRepository → tx.payment` (DT-14), `paymentService → tx.order` (DT-13).
- **R4 – Chaves Redis são privadas do módulo dono.** O formato `cart:{tenant}:{user}` pertence ao `cart`.
  *Violação atual:* `orderService` monta a chave manualmente (DT-12).
- **R5 – Erros de negócio via `AppError`.** Services lançam `AppError` com `statusCode` e `code` semântico. Controllers só repassam com `next(error)`. Respostas de erro montadas à mão no controller são proibidas.
  *Violações atuais:* `cartController` e `userController` (DT-18).
- **R6 – Autenticação/autorização declarada na rota.** `authMiddleware` e checagens de papel ficam no router do módulo.
  *Inconsistência atual:* o `cart` recebe `authMiddleware` em `server.js` (DT-16).
- **R7 – Validação de entrada na borda.** Toda rota que recebe `body`, `params` ou `query` deve ter um validator `express-validator` + `validateRequest`. Hoje só o `auth` cumpre isso (DT-05).
- **R8 – Transações para invariantes multi-entidade.** Operações que alteram estoque, pedido e pagamento juntas precisam rodar em `prisma.$transaction`.

---

## 4. Convenções Técnicas

### 4.1 Nomenclatura e estrutura

- Pastas de módulo no **plural** (`products`, `orders`), exceto `auth` e `cart`.
- Arquivos em `camelCase` com o prefixo da entidade no **singular**: `productService.js`, `categoryRoutes.js`.
- Cada arquivo exporta **um objeto literal** com o mesmo nome do arquivo (`module.exports = productService`).
- Mensagens ao usuário em **português**; códigos de erro em **inglês, UPPER_SNAKE_CASE**.

### 4.2 Códigos de erro em uso

| `code` | HTTP | Uso |
|---|---|---|
| `INVALID_PAYLOAD` | 400 | Validação, carrinho vazio, falta de `Idempotency-Key` |
| `UNAUTHORIZED` | 401 | Token ausente/inválido, credenciais inválidas |
| `FORBIDDEN` | 403 | Falta de papel ADMIN ou acesso a recurso de outro usuário |
| `RESOURCE_NOT_FOUND` | 404 | Entidade ou rota inexistente |
| `CONFLICT` | 409 | E-mail/SKU duplicado, produto indisponível, categoria com produtos |
| `OUT_OF_STOCK` | 409 | Estoque insuficiente |
| `INTERNAL_SERVER_ERROR` | 500 | Padrão do `AppError` e falha no checkout |

### 4.3 Envelope de resposta

- **Erro (padronizado pelo `errorHandler`):**
  ```json
  { "error": { "code": "...", "message": "...", "details": {}, "stack": "(só em development)" } }
  ```
- **Sucesso (convenção predominante):** `{ "data": ... }`. Variações existentes (DT-18):
  - `auth`: `{ data, meta: { timestamp } }`
  - `GET /products`: `{ data, pagination: { page, limit, totalItems, totalPages } }`
  - `POST /orders`: `{ data, message }`
  - `DELETE` (products, categories, users): `204` sem corpo

### 4.4 Autenticação

- JWT de acesso no header `Authorization: Bearer <token>`. Payload: `{ sub: userId, role }`, assinado com `JWT_ACCESS_SECRET`.
- Refresh token JWT (`{ sub }`, `JWT_REFRESH_SECRET`) gravado no Redis em `refresh:{userId}` com TTL fixo de 7 dias. **Nenhum endpoint consome esse token** (DT-06).
- `req.user` é preenchido pelo `authMiddleware` com o payload decodificado (`sub`, `role`, `iat`, `exp`).

### 4.5 Variáveis de ambiente

| Variável | Consumidor | Obrigatória |
|---|---|---|
| `DATABASE_URL` | `config/database.js`, `prisma.config.ts` | Sim |
| `REDIS_HOST` / `REDIS_PORT` | `config/redis.js` | Não (padrão `localhost:6379`) |
| `JWT_ACCESS_SECRET` / `JWT_ACCESS_EXPIRATION` | `utils/token.js` | Sim |
| `JWT_REFRESH_SECRET` / `JWT_REFRESH_EXPIRATION` | `utils/token.js` | Sim |
| `NODE_ENV` | logger, httpLogger, errorHandler | Não (padrão `development`) |
| `PORT` | `server.js` | Não (padrão `3000`) |
| `DB_USER` / `DB_PASSWORD` / `DB_NAME` | `docker-compose.yml` (serviço postgres) | Não |

---

## 5. Separação de Responsabilidades

| Camada | Responsabilidade | Não deve |
|---|---|---|
| **Routes** | Mapear verbo + caminho, encadear auth/validação/autorização | Conter regra de negócio |
| **Controller** | Extrair dados de `req`, chamar o service, montar a resposta HTTP | Acessar DB/Redis, decidir regras de negócio |
| **Service** | Regras de negócio, orquestração, cache, lançar `AppError` | Conhecer `req`/`res`, usar Prisma diretamente |
| **Repository** | Consultas Prisma e transações de persistência | Lançar erros de negócio (**Hipótese:** hoje o `orderRepository` lança `Error` genérico) |
| **config/** | Criar e exportar clientes de infraestrutura | Ter lógica de domínio |
| **middlewares/** | Preocupações transversais de HTTP | Conhecer entidades de domínio |
| **utils/** | Funções puras/compartilhadas | Depender de módulos de domínio |

---

## 6. Fluxo de Comunicação entre Módulos

### 6.1 Pipeline HTTP (ordem real em `server.js`)

1. `helmet()` → `compression()` → `cors()` → `express.json()` → `express.urlencoded()`
2. `httpLogger` (morgan → winston; **ativo só em `development`**)
3. `GET /health`
4. Rotas `/api/v1/*` (o `cart` recebe `authMiddleware` aqui)
5. Handler 404 → `AppError('Rota não encontrada', 404, 'RESOURCE_NOT_FOUND')`
6. `errorHandler`

### 6.2 Tabela de rotas

| Método | Caminho | Auth | Papel | Validação |
|---|---|---|---|---|
| POST | `/api/v1/auth/register` | — | — | `registerValidator` |
| POST | `/api/v1/auth/login` | — | — | `loginValidator` |
| GET | `/api/v1/users/:id` | ✔ | dono ou ADMIN (controller) | — |
| PUT | `/api/v1/users/:id` | ✔ | dono ou ADMIN (service) | — |
| DELETE | `/api/v1/users/:id` | ✔ | dono ou ADMIN (service) | — |
| GET | `/api/v1/categories` · `/:id` | — | — | — |
| POST/PUT/DELETE | `/api/v1/categories[/:id]` | ✔ | ADMIN | — |
| GET | `/api/v1/products` · `/:id` | — | — | — |
| POST/PUT/DELETE | `/api/v1/products[/:id]` | ✔ | ADMIN | — |
| GET | `/api/v1/cart` | ✔ | — | — |
| POST | `/api/v1/cart/items` | ✔ | — | — |
| DELETE | `/api/v1/cart/items/:itemId` | ✔ | — | — |
| GET | `/api/v1/orders` | ✔ | — (filtra por `sub`) | — |
| POST | `/api/v1/orders` | ✔ | — | — |
| POST | `/api/v1/payments` | ✔ | **nenhuma checagem de dono** (DT-02) | — |
| POST | `/api/v1/payments/:id/confirm` | ✔ | **nenhuma checagem de dono** (DT-02) | header `Idempotency-Key` (só presença) |
| POST | `/api/v1/payments/:id/cancel` | ✔ | **nenhuma checagem de dono** (DT-02) | — |
| GET | `/health` | — | — | — |

### 6.3 Fluxo de compra ponta a ponta

```mermaid
sequenceDiagram
    actor U as Cliente
    participant A as auth
    participant C as cart
    participant O as orders
    participant P as products
    participant PY as payments
    participant R as Redis
    participant DB as PostgreSQL

    U->>A: POST /auth/login
    A->>DB: userRepository.findByEmail
    A->>R: SET refresh:{id} (7d)
    A-->>U: accessToken + refreshToken
    U->>C: POST /cart/items {productId, quantity}
    C->>DB: prisma.product.findUnique (valida estoque)
    C->>R: SET cart:default:{userId} (30d)
    U->>O: POST /orders (checkout)
    O->>C: cartService.getCart
    O->>P: productRepository.findById (por item: estoque, status, preço)
    O->>DB: $transaction: decrementa estoque, cria Order PENDING + OrderItems, cria Payment AWAITING_CONFIRMATION
    O->>R: DEL cart:default:{userId}
    O-->>U: 201 Order
    U->>PY: POST /payments/:id/confirm (Idempotency-Key)
    PY->>DB: $transaction: Payment=PAID, Order=PAID
    PY-->>U: Payment
```

### 6.4 Matriz de dependências internas

| Módulo → depende de | config/database | config/redis | config/logger | middlewares | utils | Outros módulos |
|---|:-:|:-:|:-:|---|---|---|
| `server.js` | | | ✔ | httpLogger, errorHandler, authMiddleware | AppError | todos os `*Routes` |
| `auth` | (via users) | ✔ | | validateRequest | AppError, token | **users/userRepository** |
| `users` | ✔ | | | authMiddleware | AppError | — |
| `categories` | ✔ | | | authMiddleware | AppError | — |
| `products` | ✔ | ✔ | | authMiddleware | AppError | — |
| `cart` | ✔ (direto no service) | ✔ | | (auth em server.js) | AppError | lê o modelo `Product` |
| `orders` | ✔ | ✔ (require inline) | ✔ | authMiddleware | AppError | **cart/cartService**, **products/productRepository**, escreve o modelo `Payment` |
| `payments` | ✔ (direto no service) | | ✔ | authMiddleware | AppError | escreve o modelo `Order` |
| `middlewares` | | | ✔ | — | AppError, token | — |

**Não há dependências circulares** entre arquivos.

---

## 7. Dependências Críticas

### 7.1 Externas (runtime)

| Pacote | Versão declarada | Uso | Criticidade |
|---|---|---|---|
| `express` | ^5.2.1 | Framework HTTP. O Express 5 propaga rejeições de handlers async ao error handler | Crítica |
| `@prisma/client` + `@prisma/adapter-pg` + `pg` | ^7.1.0 / ^8.16.3 | ORM + driver PostgreSQL. `pg` não é importado diretamente (**Hipótese:** é peer dependency do adapter) | Crítica |
| `redis` | ^5.10.0 | Carrinho, cache, refresh token | Crítica: o carrinho só existe no Redis |
| `jsonwebtoken` | ^9.0.3 | Tokens de acesso/refresh | Crítica (segurança) |
| `bcrypt` | ^6.0.0 | Hash de senha (cost 10) | Crítica (segurança) |
| `express-validator` | ^7.3.1 | Validação (só no `auth`) | Alta |
| `winston` / `morgan` | ^3.19 / ^1.10 | Logging | Média |
| `helmet` / `cors` / `compression` | — | Hardening e performance HTTP | Média |
| `dotenv` | ^17.2.3 | Carrega `.env` | Média |
| `swagger-ui-express`, `yamljs` | — | Importados em `server.js`, **sem uso** | Nenhuma (DT-46) |
| `uuid` | ^13.0.0 | **Nunca importado** | Nenhuma (DT-46) |

### 7.2 Dev

`prisma` (CLI), `nodemon`, `jest`, `supertest`. `jest` e `supertest` **não têm testes associados**: os testes foram removidos no commit `a9d5718` (DT-45).

### 7.3 Infraestrutura

- **PostgreSQL 15** e **Redis 7** via `docker-compose.yml`.
- A API sobe com `prisma generate && prisma migrate deploy && node src/server.js`.
- **Não existe o diretório `prisma/migrations` no repositório** (DT-40).

---

## 8. Riscos Técnicos e Acoplamentos Importantes

### 8.1 Riscos de segurança (prioridade máxima)

1. **Escalação de privilégio no cadastro** (DT-01): `POST /auth/register` aceita `role` do body. Qualquer pessoa pode criar uma conta `ADMIN`.
2. **Pagamentos sem controle de propriedade** (DT-02): qualquer usuário autenticado pode criar, confirmar ou cancelar o pagamento de **qualquer** pedido.
3. **Senha em texto puro** (DT-03): `PUT /users/:id` repassa `password` sem hash ao Prisma. O usuário também pode alterar `email` e `tenantId`.
4. **Mass assignment** (DT-03, DT-04): `req.body` vai direto para `prisma.*.create/update` em users, products e categories.

### 8.2 Acoplamentos

- **`orders` é o hub de acoplamento.** Conhece o Service do `cart`, o Repository de `products`, o formato da chave Redis do carrinho e o modelo `Payment`.
- **`payments` ↔ `orders` é bidirecional no nível de dados.** O `orders` cria `Payment`; o `payments` atualiza `Order.status`. Hoje não há um dono claro da máquina de estados do pedido (DT-13, DT-14, DT-20).
- **O `cart` depende do modelo `Product`** sem passar pelo módulo `products` (DT-10).

### 8.3 Riscos de integridade e operação

- O cancelamento não devolve estoque e permite cancelar um pagamento já `PAID` (DT-20).
- O decremento de estoque não é condicional no banco. A proteção depende de uma releitura dentro da transação, e qualquer falha vira `500` em vez de `409` (DT-24).
- O cache de produtos não é invalidado após escrita, o que deixa a listagem desatualizada por até 60 s (DT-23).
- Sem migrations versionadas, o `migrate deploy` do container não cria o schema (DT-40).
- Falha de conexão com o Redis na carga do módulo gera uma Promise rejeitada sem `catch` (DT-43).
- Não existem testes automatizados (DT-45).

---

## 9. Catálogo de Débitos Técnicos

> IDs estáveis. Os READMEs dos módulos citam estes IDs. **Ao resolver um débito, atualize este catálogo e o README local.**
> Severidade: 🔴 Crítico · 🟠 Alto · 🟡 Médio · ⚪ Baixo

### Segurança

| ID | Sev. | Descrição | Local |
|---|---|---|---|
| DT-01 | 🔴 | `role` aceito no registro, permitindo auto-promoção a ADMIN | `auth/authService.js` L9, L22 |
| DT-02 | 🔴 | Payments sem checagem de que o pedido pertence a `req.user.sub` | `payments/paymentService.js` |
| DT-03 | 🟠 | `updateUser` grava `password` sem hash; permite alterar `email`/`tenantId` | `users/userService.js` L27-30 |
| DT-04 | 🟡 | Mass assignment em products/categories (mitigado por `adminOnly`) | `products/*`, `categories/*` |
| DT-05 | 🟡 | Sem validação de entrada fora do `auth` (cart, products, categories, users, payments) | vários |
| DT-06 | 🟡 | Refresh token salvo, mas sem endpoints de refresh/logout; `verifyRefreshToken` órfão; TTL Redis fixo (7d) ignora `JWT_REFRESH_EXPIRATION` | `auth/authService.js`, `utils/token.js` |
| DT-07 | ⚪ | `cors()` aberto a qualquer origem | `server.js` |

### Violações arquiteturais

| ID | Sev. | Descrição | Local |
|---|---|---|---|
| DT-10 | 🟡 | `cart` sem repository; usa `prisma.product` direto (viola R2/R3) | `cart/cartService.js` L19 |
| DT-11 | 🟡 | `orderService` importa `productRepository` (viola R3) | `orders/orderService.js` L3 |
| DT-12 | 🟠 | `orderService` faz `require` inline do Redis e apaga `cart:default:{userId}` fixo, ignorando o tenant (viola R4) | `orders/orderService.js` L57-58 |
| DT-13 | 🟡 | `paymentService` usa `prisma` direto e atualiza `Order` (viola R2/R3) | `payments/paymentService.js` L2, L39, L65 |
| DT-14 | ⚪ | `orderRepository` cria `Payment` dentro da transação do pedido (viola R3) | `orders/orderRepository.js` L54 |
| DT-15 | ⚪ | `authService` consome `userRepository` (viola R3) | `auth/authService.js` L2 |
| DT-16 | ⚪ | `adminOnly` duplicado em 2 routers; `authMiddleware` do `cart` montado em `server.js` (viola R6) | `products/productRoutes.js`, `categories/categoryRoutes.js`, `server.js` |
| DT-17 | ⚪ | Autorização do `users` dividida: `getProfile` checa no controller, `update`/`delete` checam no service | `users/*` |
| DT-18 | ⚪ | Envelope de resposta inconsistente; respostas de erro montadas à mão fora do `errorHandler` (viola R5) | `cart/cartController.js`, `users/userController.js` |

### Regras de negócio e integridade

| ID | Sev. | Descrição | Local |
|---|---|---|---|
| DT-20 | 🟠 | Cancelamento não devolve estoque; permite cancelar `PAID`; sem máquina de estados para Order/Payment | `payments/paymentService.js` L51-72 |
| DT-21 | ⚪ | `Payment.status` é `String` livre; `OrderStatus` é enum | `prisma/schema.prisma` L108 |
| DT-22 | 🟡 | `Idempotency-Key` só tem a presença verificada, sem ser persistida nem comparada | `payments/paymentService.js` L19 |
| DT-23 | 🟡 | Cache de produtos sem invalidação; `redis.set` fora do `try` (Redis fora do ar quebra a listagem); `console.error` em vez do logger | `products/productService.js` L52-79 |
| DT-24 | 🟡 | Decremento de estoque sem condição atômica (filtro `gte` comentado); todo erro do checkout vira 500 | `orders/orderRepository.js` L21-34, `orders/orderService.js` L47-50 |
| DT-25 | 🟡 | `quantity` do carrinho não validada (string concatena em `+=`; zero/negativo aceitos); `:itemId` é na prática um `productId`; fallback `req.query.userId` é código morto | `cart/*` |
| DT-26 | 🟡 | Exclusões sem tratamento: categoria inexistente (P2025) e usuário com pedidos/inexistente geram 500; categoria com filhas retorna mensagem "produtos associados" | `categories/categoryService.js`, `users/userService.js` |
| DT-27 | 🟡 | Multi-tenancy só nominal: `tenantId` nunca é derivado da requisição (sempre `"default"`) | schema, `cart/cartService.js` |
| DT-28 | ⚪ | `GET /products/:id` retorna produtos `INACTIVE`, mas a listagem filtra `ACTIVE` | `products/productRepository.js` |
| DT-29 | ⚪ | `limit` da listagem de produtos sem teto | `products/productService.js` L45 |
| DT-30 | ⚪ | Eventos de domínio são só `logger.info` e somem fora de `development` (nível `warn`) | `orders/orderService.js`, `payments/paymentService.js`, `config/logger.js` |
| DT-31 | ⚪ | Valores `Decimal` convertidos com `Number()`, com risco de imprecisão de ponto flutuante nos totais | `cart/cartService.js`, `orders/orderService.js` |

### Infraestrutura, operação e higiene

| ID | Sev. | Descrição | Local |
|---|---|---|---|
| DT-40 | 🔴 | Sem `prisma/migrations` versionado; `migrate deploy` no compose não cria tabelas | `prisma/`, `docker-compose.yml` L59 |
| DT-41 | ⚪ | Healthcheck do Postgres fixo em `admin`/`api_ecommerce`, ignorando `DB_USER`/`DB_NAME` | `docker-compose.yml` L16 |
| DT-42 | ⚪ | `/health` não verifica DB nem Redis | `server.js` |
| DT-43 | 🟡 | `redisClient.connect()` em IIFE sem `catch` (unhandled rejection) | `config/redis.js` L12-16 |
| DT-44 | ⚪ | Logger em `warn` fora de dev (startup e eventos não aparecem); `httpLogger` desativado fora de dev; logs em `logs/` relativo ao CWD | `config/logger.js`, `middlewares/httpLogger.js` |
| DT-45 | 🟠 | Nenhum teste automatizado (removidos em `a9d5718`); script `test` é placeholder | `package.json` |
| DT-46 | ⚪ | Dependências sem uso: `uuid`, `swagger-ui-express`, `yamljs` (importados em `server.js` mas comentados), `path`; `"main": "index.js"` inexistente | `package.json`, `server.js` |
| DT-47 | ⚪ | Código órfão: `middlewares/requestLogger.js`, `userRepository.findAll`, `paymentRepository.updateStatus`, `token.verifyRefreshToken`; entrada `/src/generated/prisma` no `.gitignore` sem uso; `.claude/settings.local.json` com caminho de outra máquina | vários |
| DT-48 | ⚪ | `CMD` do Dockerfile diverge do `command` do compose; `npm install` em vez de `npm ci`; imagem inclui devDependencies | `Dockerfile` |
| DT-49 | ⚪ | Sem contrato de API publicado (Swagger comentado e sem `swagger.yaml`) | `server.js` |

---

## 10. Diretrizes para Futuras Implementações (SDD)

### 10.1 Fluxo de trabalho

1. **Spec primeiro.** Toda feature começa com uma especificação: rota, payload, respostas, códigos de erro da seção 4.2, regras de autorização e efeitos em estoque, pedido e pagamento.
2. **Atualize a documentação no mesmo PR:** o README do módulo afetado, a tabela de rotas (6.2), a matriz de dependências (6.4) e o catálogo de débitos (9).
3. **Testes acompanham a spec.** Cada regra da spec vira pelo menos um teste (`jest` + `supertest` já estão instalados).

### 10.2 Template para um novo módulo

```
src/modules/<dominio>/
├── README.md                # obrigatório (mesma estrutura dos existentes)
├── <entidade>Routes.js      # auth + validators + controller
├── <entidade>Validators.js  # express-validator
├── <entidade>Controller.js  # req → service → res (envelope { data })
├── <entidade>Service.js     # regras de negócio, AppError
└── <entidade>Repository.js  # único arquivo que importa config/database
```

Registre o router em `server.js` sob `/api/v1/<dominio>`.

### 10.3 Regras obrigatórias para código novo

- Seguir R1–R8 (seção 3).
- Nunca aceitar `role`, `tenantId`, `stock` ou `status` do body sem uma regra explícita na spec. Use **whitelist** de campos.
- Toda operação sobre um recurso de usuário precisa validar a propriedade (`resource.userId === req.user.sub`) ou o papel `ADMIN`.
- Escritas em entidades cacheadas precisam invalidar o cache correspondente.
- Use `logger` (nunca `console.*`).
- Mudanças de schema exigem migration versionada em `prisma/migrations`.

### 10.4 Ordem de remediação recomendada

1. **Segurança:** DT-01, DT-02, DT-03.
2. **Operação:** DT-40, DT-45, DT-43.
3. **Integridade:** DT-20, DT-24, DT-12, DT-22, DT-23.
4. **Arquitetura:** extrair `authorize(role)` compartilhado (DT-16); criar `cartService.clearCart` e `productService.getAvailableProduct` (DT-10, DT-11, DT-12); concentrar transições de status de pedido no módulo `orders` (DT-13, DT-14).
5. **Higiene:** DT-46, DT-47, DT-48.

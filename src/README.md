# `src` — Código-fonte da API

> Ver também: [Arquitetura](../docs/ARQUITETURA_DO_SISTEMA.md) · [Objetivo](../docs/OBJETIVO_DO_SISTEMA.md)

## Objetivo
Conter todo o código executável da API.

## Responsabilidade principal
O arquivo [`server.js`](./server.js) é o **composition root**: carrega o ambiente, monta o pipeline Express, registra os routers dos módulos e inicia o servidor HTTP.

## Estrutura
| Pasta / arquivo | Papel | README |
|---|---|---|
| `server.js` | Bootstrap e roteamento raiz | (este arquivo) |
| `config/` | Prisma, Redis, Logger | [README](./config/README.md) |
| `middlewares/` | Auth, validação, erros, logging | [README](./middlewares/README.md) |
| `utils/` | `AppError`, JWT | [README](./utils/README.md) |
| `modules/` | Domínios de negócio | [README](./modules/README.md) |

## Funcionalidades de `server.js`
1. `require('dotenv').config()`.
2. Middlewares globais, nesta ordem: `helmet`, `compression`, `cors`, `express.json`, `express.urlencoded`, `httpLogger`.
3. `GET /health` → `200 { status: 'UP', timestamp }` (estático).
4. Montagem dos routers em `/api/v1/{auth|cart|products|categories|orders|payments|users}`. O `cart` recebe `authMiddleware` aqui.
5. Handler 404 (`AppError` `RESOURCE_NOT_FOUND`) → `errorHandler`.
6. `app.listen(PORT)` só quando executado diretamente (`require.main === module`). O `app` é exportado para testes com `supertest`.

## Pontos de entrada
- `npm start` → `node src/server.js`
- `npm run dev` → `nodemon src/server.js`
- Docker: `node src/server.js` (ver [prisma/README.md](../prisma/README.md) para a sequência do compose)

## Dependências
**Internas:** `config/logger`, `middlewares/{httpLogger,errorHandler,authMiddleware}`, `utils/AppError`, todos os `modules/*/…Routes`. O `config/redis` é carregado **indiretamente** via `authRoutes → authService`.
**Externas:** `dotenv`, `express`, `cors`, `helmet`, `compression`, `swagger-ui-express`, `yamljs`, `path` (os três últimos importados **sem uso**).

## Arquivos críticos
- `server.js`: a ordem de registro dos middlewares e rotas define a segurança e o tratamento de erros.

## Observações técnicas e débitos
- ⚪ **DT-46 / DT-49:** `swaggerUi`, `YAML` e `path` são importados, mas o bloco do Swagger está comentado e não existe `swagger.yaml`.
- ⚪ **DT-42:** `/health` não verifica PostgreSQL nem Redis (comentário em L35 reconhece isso).
- ⚪ **DT-07:** `cors()` sem restrição de origem.
- ⚪ **DT-16:** o `cart` é o único módulo com autenticação montada aqui.
- ⚪ **DT-44:** logs de startup (`logger.info`) não aparecem fora de `development`.
- Não há rate limiting nem limite explícito de tamanho do body.

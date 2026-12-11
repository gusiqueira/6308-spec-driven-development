# `src/config` — Infraestrutura

> Ver também: [Arquitetura](../../docs/ARQUITETURA_DO_SISTEMA.md) · [Índice de módulos](../modules/README.md)

## Objetivo
Criar e expor clientes de infraestrutura compartilhados por toda a aplicação.

## Responsabilidade principal
Instanciar **uma única vez** (singleton via cache de `require`) o cliente Prisma, o cliente Redis e o logger Winston.

## Funcionalidades existentes
| Arquivo | Exporta | Detalhes |
|---|---|---|
| [`database.js`](./database.js) | `PrismaClient` | Usa o driver adapter `PrismaPg` com `DATABASE_URL` (exigência do Prisma 7) |
| [`redis.js`](./redis.js) | `RedisClient` (node-redis v5) | URL `redis://{REDIS_HOST\|localhost}:{REDIS_PORT\|6379}`. Conecta **na carga do módulo** por IIFE async. Registra `error`/`connect` no logger |
| [`logger.js`](./logger.js) | `winston.Logger` | Níveis `error, warn, info, http, debug`. Nível `debug` em `development`, `warn` nos demais ambientes. Transports: Console, `logs/error.log` (error) e `logs/all.log` |

## Pontos de entrada
Não expõe rotas. É consumido via `require('../../config/<arquivo>')`.

## Dependências
**Internas:** `redis.js` → `logger.js`.
**Externas:** `@prisma/client`, `@prisma/adapter-pg` (e `pg`, **Hipótese:** peer dependency), `redis`, `winston`.
**Ambiente:** `DATABASE_URL`, `REDIS_HOST`, `REDIS_PORT`, `NODE_ENV`.

## Módulos relacionados (consumidores)
| Arquivo | Consumidores |
|---|---|
| `database.js` | Todos os `*Repository.js`, **mais** `cart/cartService.js` e `payments/paymentService.js` (violações R2: DT-10, DT-13) |
| `redis.js` | `auth/authService`, `cart/cartService`, `products/productService`, `orders/orderService` (inline) |
| `logger.js` | `server.js`, `redis.js`, `middlewares/errorHandler`, `middlewares/httpLogger`, `orders/orderService`, `payments/paymentService` |

## Fluxos importantes
- **Inicialização:** o primeiro `require` de `redis.js` (via `authRoutes → authService`, durante a carga de `server.js`) dispara `connect()`. O Prisma conecta sob demanda na primeira consulta (**Hipótese**, comportamento padrão do Prisma).

## Arquivos críticos
Os três arquivos são críticos: uma falha neles indisponibiliza toda a API.

## Observações técnicas e débitos
- 🟡 **DT-43:** a IIFE `connect()` não tem `catch`. Se o Redis estiver fora do ar na subida, ocorre uma *unhandled rejection* (que encerra o processo por padrão no Node ≥ 15).
- ⚪ **DT-44:** com nível `warn` fora de `development`, logs `info` (startup, eventos `order.*`, "Redis Client Connected") não aparecem. Os arquivos de log são gravados em `logs/` relativo ao diretório de execução. O formato usa `colorize({ all: true })`, que também grava códigos ANSI nos arquivos (**Hipótese**, comportamento do Winston).
- O formato de timestamp `'YYYY-MM-DD HH:mm:ss:ms'` usa `ms` (milissegundos) com `:` como separador.
- Não há *graceful shutdown* (`prisma.$disconnect`, `redisClient.quit`).

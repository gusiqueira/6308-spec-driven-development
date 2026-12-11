# `src/middlewares` — Middlewares Transversais

> Ver também: [Arquitetura](../../docs/ARQUITETURA_DO_SISTEMA.md) · [Índice de módulos](../modules/README.md)

## Objetivo
Concentrar as preocupações HTTP comuns a todos os módulos: autenticação, validação, tratamento de erros e logging.

## Responsabilidade principal
Interceptar o ciclo request/response sem conhecer regras de domínio.

## Funcionalidades existentes
| Arquivo | Função | Comportamento |
|---|---|---|
| [`authMiddleware.js`](./authMiddleware.js) | Autenticação JWT | Lê `Authorization` (`401` se ausente), pega o 2º segmento após o espaço, valida com `verifyAccessToken` e popula `req.user` (`{ sub, role, iat, exp }`). Token inválido ou expirado retorna `401 UNAUTHORIZED` |
| [`validateRequest.js`](./validateRequest.js) | Validação | Coleta `validationResult` do `express-validator` e lança `AppError(400, 'INVALID_PAYLOAD', { campo: msg })` |
| [`errorHandler.js`](./errorHandler.js) | Erro global | Usa `statusCode`/`code`/`details` do erro (padrão 500). Faz log `error` + stack se ≥ 500, senão `warn`. Responde `{ error: { code, message, details, stack? } }`, com `stack` só em `development` |
| [`httpLogger.js`](./httpLogger.js) | Access log | Morgan (`:method :url :status :res[content-length] - :response-time ms`) → `logger.http`. **Desativado fora de `development`** |
| [`requestLogger.js`](./requestLogger.js) | Access log simples | `console.log` de método + URL. **Órfão: não é importado em lugar nenhum** |

## Pontos de entrada / onde são aplicados
| Middleware | Aplicado em |
|---|---|
| `httpLogger`, `errorHandler` | Globalmente em [`server.js`](../server.js) |
| `authMiddleware` | `server.js` (cart), `router.use` em users, orders e payments, e após as rotas públicas em products e categories |
| `validateRequest` | Só em `auth/authRoutes.js` |

## Dependências
**Internas:** [`utils/token`](../utils/token.js), [`utils/AppError`](../utils/AppError.js), [`config/logger`](../config/logger.js).
**Externas:** `express-validator`, `morgan`.

## Módulos relacionados
Todos os módulos de domínio. O formato `req.user.sub` / `req.user.role` é um **contrato implícito** usado por controllers e services de `cart`, `orders`, `users`, `products` (`adminOnly`) e `categories` (`adminOnly`).

## Fluxos importantes
```
Erro lançado em qualquer camada (sync ou async)
  → Express 5 encaminha para errorHandler
  → log (warn/error) → JSON { error: {...} }
```
O `authMiddleware` lança `AppError` de forma síncrona; o Express repassa ao `errorHandler`.

## Arquivos críticos
- `authMiddleware.js`: segurança de todas as rotas protegidas.
- `errorHandler.js`: contrato de erro da API.

## Observações técnicas e débitos
- ⚪ **DT-16:** não existe um middleware de **autorização** compartilhado. `adminOnly` está duplicado em `products/productRoutes.js` e `categories/categoryRoutes.js`. Recomendação: criar `middlewares/authorize.js` (ex.: `authorize('ADMIN')`).
- ⚪ **DT-47:** `requestLogger.js` é órfão e usa `console.log`.
- ⚪ **DT-44:** `httpLogger` só funciona em `development`.
- O `authMiddleware` não confere se o esquema do header é `Bearer`. Qualquer `"<x> <token>"` é aceito.
- O `errorHandler` não traduz erros do Prisma (P2002, P2003, P2025). Erros Prisma não capturados nos services viram `500` com a mensagem interna do Prisma exposta em `message`.

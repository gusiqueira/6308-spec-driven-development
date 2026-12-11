# `src/utils` — Utilitários Compartilhados

> Ver também: [Arquitetura](../../docs/ARQUITETURA_DO_SISTEMA.md) · [Índice de módulos](../modules/README.md)

## Objetivo
Oferecer primitivas reutilizáveis e sem dependência de domínio.

## Responsabilidade principal
Definir o tipo de erro operacional da API e encapsular a emissão e verificação de JWT.

## Funcionalidades existentes
| Arquivo | Exporta | Descrição |
|---|---|---|
| [`AppError.js`](./AppError.js) | `class AppError extends Error` | `new AppError(message, statusCode=500, code='INTERNAL_SERVER_ERROR', details={})`. Define `isOperational = true` e captura o stack |
| [`token.js`](./token.js) | `generateAccessToken(userId, role)` | Assina `{ sub, role }` com `JWT_ACCESS_SECRET`, expiração `JWT_ACCESS_EXPIRATION` |
| | `generateRefreshToken(userId)` | Assina `{ sub }` com `JWT_REFRESH_SECRET`, expiração `JWT_REFRESH_EXPIRATION` |
| | `verifyAccessToken(token)` | `jwt.verify` com o secret de acesso |
| | `verifyRefreshToken(token)` | `jwt.verify` com o secret de refresh. **Sem consumidores** |

## Pontos de entrada
Consumido via `require`. Não expõe rotas.

## Dependências
**Internas:** nenhuma.
**Externas:** `jsonwebtoken`.
**Ambiente:** `JWT_ACCESS_SECRET`, `JWT_ACCESS_EXPIRATION`, `JWT_REFRESH_SECRET`, `JWT_REFRESH_EXPIRATION`.

## Módulos relacionados (consumidores)
| Utilitário | Consumidores |
|---|---|
| `AppError` | `server.js`, `authMiddleware`, `validateRequest`, todos os services e os routers de `products`/`categories` |
| `token` | `auth/authService` (geração), `middlewares/authMiddleware` (verificação) |

## Fluxos importantes
O `AppError` é o **contrato de erro** entre os services e o [`errorHandler`](../middlewares/errorHandler.js). Os campos `statusCode`, `code` e `details` são serializados na resposta. Códigos em uso: ver [Arquitetura §4.2](../../docs/ARQUITETURA_DO_SISTEMA.md#42-códigos-de-erro-em-uso).

## Arquivos críticos
- `token.js`: alterar o payload (`sub`, `role`) quebra `authMiddleware` e todas as checagens `req.user.*`.

## Observações técnicas e débitos
- 🟡 **DT-06 / DT-47:** `verifyRefreshToken` não é usado (não há fluxo de refresh).
- `isOperational` é definido, mas não é lido em nenhum lugar (o `errorHandler` não diferencia erros operacionais de bugs).
- Se os secrets ou expirações não estiverem definidos, o `jsonwebtoken` lança erro em tempo de execução (**Hipótese**: não há validação de ambiente na inicialização).

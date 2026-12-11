# Módulo `users`

> Ver também: [Arquitetura](../../../docs/ARQUITETURA_DO_SISTEMA.md) · [Objetivo](../../../docs/OBJETIVO_DO_SISTEMA.md) · [Índice de módulos](../README.md)

## Objetivo
Gerenciar os dados cadastrais de usuários já registrados.

## Responsabilidade principal
Ser o dono do modelo `User` (via `userRepository`) e aplicar a regra de acesso "o próprio usuário ou um ADMIN" às operações de perfil.

## Funcionalidades existentes
| Função | Camada | Descrição |
|---|---|---|
| `getProfile(userId)` | service | Busca por id (`404` se não existir) e retorna o usuário **sem `password`** |
| `updateUser(userId, data, requestUser)` | service | Exige dono ou ADMIN (`403`), checa existência (`404`) e remove `role` do payload se o solicitante não for ADMIN |
| `deleteUser(userId, requestUser)` | service | Exige dono ou ADMIN (`403`) e faz exclusão física |
| `create`, `findByEmail`, `findById`, `findAll`, `update`, `delete` | repository | Wrappers Prisma do modelo `User` |

## Pontos de entrada
| Método | Rota | Auth | Regra de acesso |
|---|---|---|---|
| GET | `/api/v1/users/:id` | `authMiddleware` | Dono ou ADMIN (**checado no controller**) |
| PUT | `/api/v1/users/:id` | `authMiddleware` | Dono ou ADMIN (**checado no service**) |
| DELETE | `/api/v1/users/:id` | `authMiddleware` | Dono ou ADMIN (**checado no service**) |

## Dependências
**Internas:** [`config/database`](../../config/database.js), [`middlewares/authMiddleware`](../../middlewares/authMiddleware.js), [`utils/AppError`](../../utils/AppError.js).
**Externas:** `express`, `@prisma/client`.

## Módulos relacionados
- **auth**: consome `userRepository.findByEmail` e `userRepository.create` diretamente (DT-15).
- **orders**: `Order.userId` referencia `User`. Por causa disso, excluir um usuário com pedidos falha (DT-26).

## Fluxos importantes
```
PUT /users/:id → authMiddleware → userController.update
  → userService.updateUser(id, body, req.user)
     → checa dono/ADMIN → findById → remove role (se não-admin) → userRepository.update
     → retorna sem password
```

## Arquivos críticos
| Arquivo | Motivo |
|---|---|
| [`userService.js`](./userService.js) | Regras de autorização e sanitização da saída |
| [`userRepository.js`](./userRepository.js) | Compartilhado com o `auth`; mudanças afetam login/registro |
| [`userController.js`](./userController.js) | Contém regra de autorização (violação de camada) |

## Observações técnicas e débitos
- 🟠 **DT-03:** `updateUser` passa `data` direto ao Prisma. Se o payload tiver `password`, ela é gravada **sem hash** (o comentário em L27 reconhece isso), e `email` e `tenantId` também podem ser alterados. Não há validator.
- ⚪ **DT-17:** a regra de acesso de `getProfile` está no controller, e a de `update`/`delete`, no service. O controller também responde o `403` à mão, fora do `errorHandler` (DT-18).
- 🟡 **DT-26:** `deleteUser` não trata usuário inexistente (P2025) nem FK de `orders` (P2003). Ambos resultam em `500`.
- ⚪ **DT-47:** `userRepository.findAll` não tem consumidor (não há rota de listagem).
- No `getProfile` do controller, o fallback `req.params.id || req.user.sub` não tem efeito, porque a rota sempre exige `:id`. Não existe rota `/me`.
- O `deleteUser` retorna `{ message }`, mas o controller ignora o valor e responde `204`.

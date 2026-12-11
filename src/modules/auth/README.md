# Módulo `auth`

> Ver também: [Arquitetura](../../../docs/ARQUITETURA_DO_SISTEMA.md) · [Objetivo](../../../docs/OBJETIVO_DO_SISTEMA.md) · [Índice de módulos](../README.md)

## Objetivo
Autenticar usuários e emitir as credenciais (JWT) usadas pelo restante da API.

## Responsabilidade principal
Registrar novos usuários (com hash de senha) e validar credenciais de login, emitindo **access token** e **refresh token**.

## Funcionalidades existentes
| Função | Descrição |
|---|---|
| `register(data)` | Verifica se o e-mail já existe (`409 CONFLICT`), gera hash bcrypt (cost 10), cria o usuário, emite os tokens e grava o refresh no Redis |
| `login(email, password)` | Busca por e-mail e compara com bcrypt (`401 UNAUTHORIZED` se falhar), emite os tokens e grava o refresh no Redis |

Resposta de ambos: `{ data: { user: {id,name,email,role}, tokens: {accessToken, refreshToken} }, meta: { timestamp } }`.

## Pontos de entrada
| Método | Rota | Middlewares |
|---|---|---|
| POST | `/api/v1/auth/register` | `registerValidator` → `validateRequest` |
| POST | `/api/v1/auth/login` | `loginValidator` → `validateRequest` |

Montado em [`server.js`](../../server.js) sem `authMiddleware`.

## Dependências
**Internas**
- [`users/userRepository`](../users/userRepository.js): `findByEmail` e `create` (acesso direto ao repository de outro módulo, ver DT-15).
- [`utils/token`](../../utils/token.js): `generateAccessToken` e `generateRefreshToken`.
- [`utils/AppError`](../../utils/AppError.js).
- [`config/redis`](../../config/redis.js): chave `refresh:{userId}`.
- [`middlewares/validateRequest`](../../middlewares/validateRequest.js).

**Externas:** `bcrypt`, `express`, `express-validator`.

## Módulos relacionados
- **users**: dono do modelo `User`. O `auth` escreve nele via repository.
- **middlewares/authMiddleware**: valida os access tokens emitidos aqui.
- **Todos os módulos protegidos** dependem indiretamente do formato do token (`{ sub, role }`).

## Fluxos importantes
```
POST /register → validators → authController.register → authService.register
   → userRepository.findByEmail → bcrypt.hash → userRepository.create
   → generateAccessToken/RefreshToken → redis.SET refresh:{id} EX 604800
```

## Arquivos críticos
| Arquivo | Motivo |
|---|---|
| [`authService.js`](./authService.js) | Regras de registro e login; ponto de segurança |
| [`authValidators.js`](./authValidators.js) | Único conjunto de validators do sistema (`name` obrigatório, `email` válido, `password` ≥ 6) |
| [`authRoutes.js`](./authRoutes.js) | Exemplo de referência do padrão de validação (R7) |
| [`authController.js`](./authController.js) | Envelope `{data, meta}` |

## Observações técnicas e débitos
- 🔴 **DT-01:** `role` é extraído do body (`authService.js` L9) e usado em `create` (L22). O validator não restringe o campo, então qualquer pessoa pode se registrar como `ADMIN`.
- 🟡 **DT-06:** o refresh token é gravado em `refresh:{userId}`, mas não há endpoints `/refresh` ou `/logout`. `verifyRefreshToken` não é usado. O TTL do Redis é fixo em 7 dias, independente de `JWT_REFRESH_EXPIRATION`.
- ⚪ **DT-15:** usa `userRepository` em vez de um `userService`.
- O e-mail não é normalizado (minúsculas/trim) antes da checagem de unicidade. **Hipótese:** `A@x.com` e `a@x.com` podem coexistir.
- O envelope `{ data, meta }` difere do padrão `{ data }` dos outros módulos (DT-18).

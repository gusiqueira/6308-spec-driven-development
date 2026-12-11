# Módulo `cart`

> Ver também: [Arquitetura](../../../docs/ARQUITETURA_DO_SISTEMA.md) · [Objetivo](../../../docs/OBJETIVO_DO_SISTEMA.md) · [Índice de módulos](../README.md)

## Objetivo
Guardar temporariamente os itens que o cliente pretende comprar.

## Responsabilidade principal
Manter o carrinho do usuário autenticado **exclusivamente no Redis**, validando existência e estoque do produto no momento da inclusão.

## Funcionalidades existentes
| Função (service) | Descrição |
|---|---|
| `getCart(userId, tenantId='default')` | Lê `cart:{tenantId}:{userId}`. Se não existir, retorna `{ items: [], total: 0 }` |
| `addItem(userId, {productId, quantity}, tenantId)` | Busca o produto (`404`) e valida o estoque (`409 OUT_OF_STOCK`). Soma a quantidade se o item já existir (revalida o estoque total) ou adiciona `{productId, name, price, quantity}`. Recalcula `total` e grava com TTL de 30 dias |
| `removeItem(userId, productId, tenantId)` | Filtra o item, recalcula o total e grava |

Estrutura armazenada (JSON):
```json
{ "items": [{ "productId": "uuid", "name": "…", "price": 10.5, "quantity": 2 }], "total": 21 }
```

## Pontos de entrada
| Método | Rota | Auth |
|---|---|---|
| GET | `/api/v1/cart` | `authMiddleware` (montado em `server.js`) |
| POST | `/api/v1/cart/items` | idem |
| DELETE | `/api/v1/cart/items/:itemId` | idem. **`:itemId` é o `productId`** |

## Dependências
**Internas:** [`config/redis`](../../config/redis.js), [`config/database`](../../config/database.js) (**usado direto no service**), [`utils/AppError`](../../utils/AppError.js).
**Externas:** `express`, `redis`, `@prisma/client`.

## Módulos relacionados
- **products**: lê o modelo `Product` (`stock`, `price`, `name`) sem passar pelo módulo (DT-10).
- **orders**: consome `cartService.getCart` no checkout e **apaga a chave do carrinho diretamente** no Redis (DT-12).

> ⚠️ O formato da chave `cart:{tenantId}:{userId}` está duplicado em `orders/orderService.js` (L58). Mudar a chave aqui sem ajustar lá quebra a limpeza do carrinho após o checkout.

## Fluxos importantes
```
POST /cart/items → authMiddleware (server.js) → cartController.addItem
  → cartService.addItem → prisma.product.findUnique → valida estoque
  → getCart → merge item → recalcula total → redis.SET cart:default:{uid} EX 2592000
```

## Arquivos críticos
| Arquivo | Motivo |
|---|---|
| [`cartService.js`](./cartService.js) | Formato da chave Redis, cálculo do total, validação de estoque |
| [`cartController.js`](./cartController.js) | Extração do `userId` e respostas de erro fora do padrão |
| [`cartRoutes.js`](./cartRoutes.js) | Não aplica `authMiddleware` localmente (comentário em L3-4) |

## Observações técnicas e débitos
- 🟡 **DT-10:** não há `cartRepository`. O service acessa `prisma.product` e o Redis diretamente.
- 🟡 **DT-25:** `quantity` não é validada. Se chegar como string, `+=` concatena (ex.: `2 + "3"` = `"23"`). Valores zero ou negativos são aceitos. Não existe operação para alterar ou definir quantidade, nem para esvaziar o carrinho.
- ⚪ **DT-18:** o controller responde `400 { error: 'UserId required' }` à mão, fora do envelope padrão. Como o `authMiddleware` está sempre ativo, o fallback `req.query.userId` é **código morto**.
- ⚪ **DT-16:** a autenticação é montada em `server.js`, diferente dos outros módulos.
- 🟡 **DT-27:** `tenantId` é sempre `'default'`; o controller nunca o informa.
- ⚪ **DT-31:** `price` é guardado como `Number(product.price)`. O preço no carrinho é um snapshot do momento da inclusão, mas o checkout recalcula a partir do banco.
- A leitura-modificação-escrita no Redis não é atômica. **Hipótese:** requisições concorrentes do mesmo usuário podem perder itens.

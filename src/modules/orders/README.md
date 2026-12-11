# Módulo `orders`

> Ver também: [Arquitetura](../../../docs/ARQUITETURA_DO_SISTEMA.md) · [Objetivo](../../../docs/OBJETIVO_DO_SISTEMA.md) · [Índice de módulos](../README.md)

## Objetivo
Transformar o carrinho em pedido, garantindo a consistência entre estoque, pedido e pagamento.

## Responsabilidade principal
Orquestrar o **checkout** (validação, snapshot de preço, transação de estoque/pedido/pagamento, limpeza do carrinho) e expor o histórico de pedidos do cliente.

## Funcionalidades existentes
| Função | Camada | Descrição |
|---|---|---|
| `listOrders(userId)` | service | Pedidos do usuário com `items` e `payment`, `createdAt desc` |
| `checkout(userId)` | service | Ver fluxo abaixo |
| `findManyByUser(userId)` | repository | Consulta da listagem |
| `createOrderTransaction(userId, items, totalValue)` | repository | `$transaction`: decrementa o estoque, relê e aborta se `stock < 0`, cria `Order` `PENDING` + `OrderItem`s e cria `Payment` `AWAITING_CONFIRMATION` |

## Pontos de entrada
| Método | Rota | Auth | Resposta |
|---|---|---|---|
| GET | `/api/v1/orders` | `authMiddleware` | `{ data: Order[] }` |
| POST | `/api/v1/orders` | `authMiddleware` | `201 { data: Order, message }` |

O checkout não recebe body; usa o carrinho de `req.user.sub`.

## Dependências
**Internas**
- [`cart/cartService`](../cart/cartService.js): `getCart`.
- [`products/productRepository`](../products/productRepository.js): `findById` (DT-11).
- [`config/redis`](../../config/redis.js): `require` **inline** dentro de `checkout` para `DEL cart:default:{userId}` (DT-12).
- [`config/database`](../../config/database.js) (via repository), [`config/logger`](../../config/logger.js), [`middlewares/authMiddleware`](../../middlewares/authMiddleware.js), [`utils/AppError`](../../utils/AppError.js).

**Externas:** `express`, `@prisma/client`, `redis`.

## Módulos relacionados
- **cart**: fonte dos itens; o carrinho é apagado após o sucesso.
- **products**: validação, preço e decremento de `stock`.
- **payments**: o `Payment` é criado **aqui**, dentro da transação (DT-14). O `payments` depois altera `Order.status` (DT-13).
- **users**: `Order.userId`.

> Este é o módulo **mais acoplado** do sistema (ver [Arquitetura §8.2](../../../docs/ARQUITETURA_DO_SISTEMA.md#82-acoplamentos)).

## Fluxos importantes
```
POST /orders → authMiddleware → orderController.checkout → orderService.checkout
 1. cartService.getCart(uid)                    → vazio? 400 INVALID_PAYLOAD
 2. para cada item: productRepository.findById  → inexistente 409 | estoque 409 OUT_OF_STOCK | !ACTIVE 409
    totalValue += Number(price) * quantity
 3. orderRepository.createOrderTransaction      → qualquer erro → 500 INTERNAL_SERVER_ERROR
 4. redis.DEL cart:default:{uid}
 5. logger.info("Evento Emitido: order.created")
```

Status possíveis (`OrderStatus`): `PENDING` → `PAID` | `CANCELED` (transições feitas pelo módulo `payments`).

## Arquivos críticos
| Arquivo | Motivo |
|---|---|
| [`orderRepository.js`](./orderRepository.js) | Transação de estoque; invariantes de integridade |
| [`orderService.js`](./orderService.js) | Orquestração cross-module; validações de checkout |

## Observações técnicas e débitos
- 🟠 **DT-12:** chave do carrinho fixa (`cart:default:`) e `require` inline do Redis. A limpeza ignora o tenant e quebra se o `cart` mudar o formato da chave.
- 🟡 **DT-11:** acesso ao `productRepository` de outro módulo.
- 🟡 **DT-24:** o filtro atômico `stock: { gte }` está comentado (L21). A proteção depende da releitura pós-decremento dentro da transação, o que funciona por rollback. Porém o `catch` interno troca qualquer erro por `Error` genérico, e o service converte tudo em `500`, inclusive falta de estoque por concorrência (deveria ser `409`).
- ⚪ **DT-14:** cria `Payment` via `tx.payment` (fronteira do módulo `payments`).
- ⚪ **DT-31:** `totalValue` é calculado com `Number` (float).
- ⚪ **DT-30:** o evento `order.created` é só log de nível `info`, suprimido fora de `development`.
- Há N+1 consultas: um `findById` por item no service, mais `update` e `findUnique` por item na transação.
- Se o `DEL` no Redis (passo 4) falhar, o pedido já foi confirmado no banco, mas a requisição retorna erro. **Hipótese:** o cliente pode refazer o checkout e duplicar o pedido.
- Não existe `GET /orders/:id`, listagem administrativa nem cancelamento pelo módulo de pedidos.

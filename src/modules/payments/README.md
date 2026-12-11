# Módulo `payments`

> Ver também: [Arquitetura](../../../docs/ARQUITETURA_DO_SISTEMA.md) · [Objetivo](../../../docs/OBJETIVO_DO_SISTEMA.md) · [Índice de módulos](../README.md)

## Objetivo
Controlar o ciclo de vida do pagamento de um pedido.

## Responsabilidade principal
Criar, confirmar e cancelar registros `Payment`, propagando o resultado ao `Order` associado. **Não há integração com gateway real**: o módulo é um *stub* de domínio.

## Funcionalidades existentes
| Função (service) | Descrição |
|---|---|
| `createPaymentIntent(orderId)` | Retorna o `Payment` existente do pedido ou cria um com status `AWAITING_CONFIRMATION` |
| `confirmPayment(paymentId, idempotencyKey)` | Exige o header `Idempotency-Key` (`400`) e o pagamento existente (`404`). Se já estiver `PAID`, retorna o atual. Senão, roda `$transaction` que coloca `Payment` e `Order` em `PAID`. Registra em log `order.paid` |
| `cancelPayment(paymentId)` | `404` se não existir. `$transaction` que coloca `Payment` e `Order` em `CANCELED` e retorna `{ message }` |

| Função (repository) | Uso |
|---|---|
| `create`, `findByOrderId`, `findById` (inclui `order`) | Usadas |
| `updateStatus` | **Órfã** (DT-47) |

## Pontos de entrada
| Método | Rota | Auth | Observação |
|---|---|---|---|
| POST | `/api/v1/payments` | `authMiddleware` | body `{ orderId }` |
| POST | `/api/v1/payments/:id/confirm` | `authMiddleware` | header `Idempotency-Key` obrigatório |
| POST | `/api/v1/payments/:id/cancel` | `authMiddleware` | — |

## Dependências
**Internas:** [`config/database`](../../config/database.js) (**importado direto no service** para transações), [`config/logger`](../../config/logger.js), [`middlewares/authMiddleware`](../../middlewares/authMiddleware.js), [`utils/AppError`](../../utils/AppError.js).
**Externas:** `express`, `@prisma/client`.

## Módulos relacionados
- **orders**: cria o `Payment` no checkout (DT-14). Este módulo altera `Order.status` diretamente via `tx.order.update` (DT-13).

## Fluxos importantes
```
POST /payments/:id/confirm (Idempotency-Key)
  → paymentService.confirmPayment
     → findById (+order) → já PAID? retorna
     → $transaction { payment.status=PAID ; order.status=PAID }
     → logger.info("Evento Emitido: order.paid")
```

Valores de `Payment.status` usados no código: `AWAITING_CONFIRMATION`, `PAID`, `CANCELED` (campo `String`, não enum).

## Arquivos críticos
| Arquivo | Motivo |
|---|---|
| [`paymentService.js`](./paymentService.js) | Transições de status de pagamento **e** pedido; ponto de segurança |
| [`paymentRoutes.js`](./paymentRoutes.js) | Só autenticação, sem autorização |

## Observações técnicas e débitos
- 🔴 **DT-02:** nenhuma operação verifica se `payment.order.userId === req.user.sub`, então qualquer usuário autenticado pode confirmar ou cancelar pagamentos alheios. `createPaymentIntent` também não verifica se o pedido existe; um `orderId` inválido gera erro de FK (`500`).
- 🟠 **DT-20:** `cancelPayment` não devolve estoque (o comentário em L57 reconhece isso), permite cancelar um pagamento já `PAID` e não há validação de transição de estado.
- 🟡 **DT-22:** a `Idempotency-Key` só tem a presença verificada. A idempotência real se resume a "já está PAID".
- 🟡 **DT-13:** usa `prisma` direto e escreve em `Order`, fora da fronteira do módulo (o comentário em L2 reconhece isso).
- ⚪ **DT-21:** `status` como `String` livre.
- ⚪ **DT-30:** o evento `order.paid` é só log `info`.
- Nenhum controller valida body ou params (DT-05).

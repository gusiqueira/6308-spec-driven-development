# `src/modules` — Índice de Módulos de Domínio

> Ver também: [Arquitetura](../../docs/ARQUITETURA_DO_SISTEMA.md) · [Objetivo](../../docs/OBJETIVO_DO_SISTEMA.md)

## Objetivo
Agrupar a lógica de negócio da API em módulos por domínio, cada um com as camadas `Routes → Controller → Service → Repository`.

## Módulos

| Módulo | Prefixo | Modelos Prisma (dono) | Camadas presentes | Depende de (módulos) | README |
|---|---|---|---|---|---|
| auth | `/api/v1/auth` | — | Routes, Validators, Controller, Service | users | [README](./auth/README.md) |
| users | `/api/v1/users` | `User` | Routes, Controller, Service, Repository | — | [README](./users/README.md) |
| categories | `/api/v1/categories` | `Category` | Routes, Controller, Service, Repository | — | [README](./categories/README.md) |
| products | `/api/v1/products` | `Product` | Routes, Controller, Service, Repository | — | [README](./products/README.md) |
| cart | `/api/v1/cart` | — (Redis) | Routes, Controller, Service (**sem Repository**) | products (modelo) | [README](./cart/README.md) |
| orders | `/api/v1/orders` | `Order`, `OrderItem` | Routes, Controller, Service, Repository | cart, products, payments (modelo) | [README](./orders/README.md) |
| payments | `/api/v1/payments` | `Payment` | Routes, Controller, Service, Repository | orders (modelo) | [README](./payments/README.md) |

## Grafo de dependências entre módulos

```mermaid
flowchart TD
    auth -->|userRepository| users
    orders -->|cartService| cart
    orders -->|productRepository| products
    orders -. "redis DEL cart:*" .-> cart
    orders -. "tx.payment.create" .-> payments
    payments -. "tx.order.update" .-> orders
    cart -. "prisma.product" .-> products
```

Setas sólidas: import de arquivo de outro módulo. Setas tracejadas: acesso a dados de outro módulo sem passar por ele. Ver as regras R2–R4 da [Arquitetura](../../docs/ARQUITETURA_DO_SISTEMA.md#3-regras-arquiteturais).

## Convenções obrigatórias
- Toda pasta de módulo tem um `README.md` com estas seções: Objetivo, Responsabilidade, Funcionalidades, Pontos de entrada, Dependências, Módulos relacionados, Fluxos, Arquivos críticos e Débitos.
- Os débitos são citados pelos IDs `DT-xx` do [catálogo global](../../docs/ARQUITETURA_DO_SISTEMA.md#9-catálogo-de-débitos-técnicos).
- Template de novo módulo: [Arquitetura §10.2](../../docs/ARQUITETURA_DO_SISTEMA.md#102-template-para-um-novo-módulo).

## Módulos órfãos
Nenhum módulo de domínio é órfão: todos os routers são registrados em [`server.js`](../server.js). Há **funções** órfãs dentro dos módulos (`userRepository.findAll`, `paymentRepository.updateStatus`), listadas em DT-47.

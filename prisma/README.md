# `prisma` — Modelo de Dados

> Ver também: [Arquitetura](../docs/ARQUITETURA_DO_SISTEMA.md) · [Objetivo](../docs/OBJETIVO_DO_SISTEMA.md) · [Índice de módulos](../src/modules/README.md)

## Objetivo
Definir o schema relacional (PostgreSQL) da aplicação.

## Responsabilidade principal
Ser a fonte da verdade dos modelos, enums e relações usados pelo `@prisma/client` em [`src/config/database.js`](../src/config/database.js).

## Conteúdo
| Arquivo | Descrição |
|---|---|
| [`schema.prisma`](./schema.prisma) | Generator `prisma-client-js`, datasource `postgresql` (a URL vem de [`prisma.config.ts`](../prisma.config.ts) → `DATABASE_URL`) |
| `migrations/` | **Não existe no repositório** (configurado em `prisma.config.ts`, ver DT-40) |

## Modelos

| Modelo | Tabela | Campos-chave | Relações | Módulo dono |
|---|---|---|---|---|
| `User` | `users` | `id` uuid, `email` unique, `password`, `role` (`Role`), `tenantId` = "default" | 1:N `Order` | users |
| `Category` | `categories` | `id`, `name`, `parentId?` | auto-relação `CategoryHierarchy`; 1:N `Product` | categories |
| `Product` | `products` | `sku` unique, `price` Decimal(10,2), `stock` Int = 0, `status` (`ProductStatus`), `tenantId`, `categoryId` | N:1 `Category`; 1:N `OrderItem`; `@@index([name])` | products |
| `Order` | `orders` | `userId`, `status` (`OrderStatus`) = PENDING, `totalValue` Decimal(10,2), `tenantId` | N:1 `User`; 1:N `OrderItem`; 1:1 `Payment?` | orders |
| `OrderItem` | `order_items` | `orderId`, `productId`, `quantity`, `price` (snapshot) | N:1 `Order`, N:1 `Product` | orders |
| `Payment` | `payments` | `orderId` unique, `status` **String** = "AWAITING_CONFIRMATION", `externalId?` | 1:1 `Order` | payments |

**Enums:** `Role { USER, ADMIN }` · `ProductStatus { ACTIVE, INACTIVE }` · `OrderStatus { PENDING, PAID, CANCELED }`

```mermaid
erDiagram
    User ||--o{ Order : places
    Category ||--o{ Category : parent
    Category ||--o{ Product : contains
    Product ||--o{ OrderItem : "sold as"
    Order ||--|{ OrderItem : has
    Order ||--o| Payment : "paid by"
```

## Pontos de entrada (comandos)
| Comando | Efeito |
|---|---|
| `npm run migrate` | `prisma migrate dev`: cria/aplica migrations em desenvolvimento |
| `npm run studio` | `prisma studio` |
| Compose (`api`) | `prisma generate && prisma migrate deploy && node src/server.js` |

## Dependências
**Externas:** `prisma` (CLI, devDependency), `@prisma/client`, `@prisma/adapter-pg`, `dotenv` (em `prisma.config.ts`).

## Módulos relacionados
Todos os repositories, mais `cart/cartService` e `payments/paymentService`, que acessam o Prisma diretamente.

## Arquivos críticos
- `schema.prisma`: qualquer alteração exige migration e regeneração do client.
- `prisma.config.ts`: define os caminhos de schema e migrations e a URL do banco.

## Observações técnicas e débitos
- 🔴 **DT-40:** não há migrations versionadas. Em um banco novo, `prisma migrate deploy` (Docker) não cria tabelas. É preciso rodar `npm run migrate` localmente e **commitar** `prisma/migrations/`.
- ⚪ **DT-21:** `Payment.status` é `String`; os valores usados são `AWAITING_CONFIRMATION`, `PAID` e `CANCELED`. Recomendado criar um enum `PaymentStatus`.
- 🟡 **DT-27:** `tenantId` existe em `User`, `Product` e `Order`, mas sempre com o default `"default"`. `Category`, `OrderItem` e `Payment` não têm `tenantId`, e não há índice nem unicidade composta por tenant (`email` e `sku` são únicos globalmente).
- Nenhuma relação define `onDelete`, então valem os padrões do Prisma (Restrict em relações obrigatórias). Isso explica os erros P2003 ao excluir categorias, usuários ou produtos referenciados (DT-26).
- Não há `CHECK (stock >= 0)`. A garantia de estoque não negativo depende da aplicação (DT-24).
- O `.gitignore` ignora `/src/generated/prisma`, mas o generator usa a saída padrão (`node_modules`). É um resquício (DT-47).

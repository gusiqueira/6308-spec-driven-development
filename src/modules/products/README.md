# Módulo `products`

> Ver também: [Arquitetura](../../../docs/ARQUITETURA_DO_SISTEMA.md) · [Objetivo](../../../docs/OBJETIVO_DO_SISTEMA.md) · [Índice de módulos](../README.md)

## Objetivo
Manter o catálogo de produtos vendáveis e expô-lo de forma performática.

## Responsabilidade principal
Ser o dono do modelo `Product`: CRUD administrativo, unicidade de SKU, listagem paginada com filtros e cache Redis.

## Funcionalidades existentes
| Função (service) | Descrição |
|---|---|
| `createProduct(data)` | Rejeita SKU duplicado (`409`) e cria |
| `updateProduct(id, data)` | `404` se não existir; se o SKU mudar, checa duplicidade (`409`); atualiza |
| `deleteProduct(id)` | Exclusão física. P2025 vira `404` |
| `getProductById(id)` | Retorna com `category` (`404` se não existir). **Não filtra por status** |
| `listProducts(query)` | `page` (padrão 1) e `limit` (padrão 20), filtros `categoryId` e `search` (contains insensitive em `name`/`description`), só `ACTIVE`, `createdAt desc`. Cache-aside em `products:list:{json}` com TTL de 60 s |

Resposta da listagem: `{ data: Product[], pagination: { page, limit, totalItems, totalPages } }`.

## Pontos de entrada
| Método | Rota | Auth | Papel |
|---|---|---|---|
| GET | `/api/v1/products` | — | — |
| GET | `/api/v1/products/:id` | — | — |
| POST | `/api/v1/products` | `authMiddleware` | `adminOnly` |
| PUT | `/api/v1/products/:id` | `authMiddleware` | `adminOnly` |
| DELETE | `/api/v1/products/:id` | `authMiddleware` | `adminOnly` → `204` |

## Dependências
**Internas:** [`config/database`](../../config/database.js) (via repository), [`config/redis`](../../config/redis.js) (cache no service), [`middlewares/authMiddleware`](../../middlewares/authMiddleware.js), [`utils/AppError`](../../utils/AppError.js).
**Externas:** `express`, `@prisma/client`, `redis`.

## Módulos relacionados
- **categories**: `categoryId` obrigatório; a listagem inclui `category`.
- **orders**: importa `productRepository.findById` diretamente no checkout (DT-11) e decrementa `stock` via `tx.product.update`.
- **cart**: lê `prisma.product` diretamente, sem passar por este módulo (DT-10).

> ⚠️ Mudanças nos campos `stock`, `status` ou `price` afetam diretamente `cart` e `orders`.

## Fluxos importantes
```
GET /products?page=1&limit=20&search=x
  → productService.listProducts
     → redis.GET products:list:{...}  ── hit → retorna
     → miss → productRepository.findAll (findMany + count em paralelo)
     → redis.SET ... EX 60 → retorna
```

## Arquivos críticos
| Arquivo | Motivo |
|---|---|
| [`productService.js`](./productService.js) | Cache e regras de SKU |
| [`productRepository.js`](./productRepository.js) | Usado também por `orders`; o filtro `status: 'ACTIVE'` vale só para `findAll` |
| [`productRoutes.js`](./productRoutes.js) | `adminOnly` local |

## Observações técnicas e débitos
- 🟡 **DT-23:** o cache não é invalidado em create/update/delete (dados desatualizados por até 60 s). O `redis.set` fica **fora** do `try`, então uma falha do Redis na escrita derruba a listagem. Usa `console.error` em vez de `logger`.
- 🟡 **DT-04 / DT-05:** o body vai direto ao Prisma (`stock`, `status`, `tenantId` editáveis), sem validators. Um `price` ou `categoryId` inválido resulta em erro Prisma não tratado (`500`).
- ⚪ **DT-16:** `adminOnly` duplicado com `categories`.
- ⚪ **DT-28:** `GET /:id` expõe produtos `INACTIVE`.
- ⚪ **DT-29:** `limit` sem valor máximo.
- `deleteProduct` não trata P2003 (produto referenciado por `OrderItem`), o que gera `500`. **Hipótese:** "soft delete" via `status: INACTIVE` seria a abordagem pretendida, dado o enum `ProductStatus`.
- `findBySku` é usado só internamente para unicidade.

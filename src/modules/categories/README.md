# Módulo `categories`

> Ver também: [Arquitetura](../../../docs/ARQUITETURA_DO_SISTEMA.md) · [Objetivo](../../../docs/OBJETIVO_DO_SISTEMA.md) · [Índice de módulos](../README.md)

## Objetivo
Organizar o catálogo em categorias hierárquicas.

## Responsabilidade principal
Fornecer o CRUD do modelo `Category` (auto-relacionamento `parentId` / `children`), com leitura pública e escrita restrita a ADMIN.

## Funcionalidades existentes
| Função (service) | Descrição |
|---|---|
| `listCategories()` | Lista todas as categorias com `children` de 1º nível. Inclui raízes e subcategorias em lista plana |
| `getCategoryById(id)` | Busca com `children` (`404` se não existir) |
| `createCategory(data)` | Cria a partir do body (`name`, `parentId?`) |
| `updateCategory(id, data)` | Checa existência e atualiza. Comentário: "Webhook: category.updated → Simulado" (**não implementado**) |
| `deleteCategory(id)` | Exclui. Converte FK P2003 em `409 CONFLICT` ("categoria com produtos associados") |

## Pontos de entrada
| Método | Rota | Auth | Papel |
|---|---|---|---|
| GET | `/api/v1/categories` | — | — |
| GET | `/api/v1/categories/:id` | — | — |
| POST | `/api/v1/categories` | `authMiddleware` | `adminOnly` |
| PUT | `/api/v1/categories/:id` | `authMiddleware` | `adminOnly` |
| DELETE | `/api/v1/categories/:id` | `authMiddleware` | `adminOnly` → `204` |

## Dependências
**Internas:** [`config/database`](../../config/database.js), [`middlewares/authMiddleware`](../../middlewares/authMiddleware.js), [`utils/AppError`](../../utils/AppError.js).
**Externas:** `express`, `@prisma/client`.

## Módulos relacionados
- **products**: `Product.categoryId` (obrigatório) referencia `Category`. A listagem de produtos aceita filtro `categoryId`.

## Fluxos importantes
```
DELETE /categories/:id → authMiddleware → adminOnly → categoryController.delete
  → categoryService.deleteCategory → categoryRepository.delete
     └─ Prisma P2003 → AppError 409 CONFLICT
```

## Arquivos críticos
| Arquivo | Motivo |
|---|---|
| [`categoryRoutes.js`](./categoryRoutes.js) | Define `adminOnly` local (duplicado em products) |
| [`categoryService.js`](./categoryService.js) | Tradução de erros Prisma |
| [`categoryRepository.js`](./categoryRepository.js) | Profundidade da árvore retornada (`include: { children: true }`) |

## Observações técnicas e débitos
- ⚪ **DT-16:** `adminOnly` é idêntico ao de `productRoutes.js`. Deve virar um middleware compartilhado.
- 🟡 **DT-04 / DT-05:** o body vai direto ao Prisma, sem validação nem whitelist.
- 🟡 **DT-26:** excluir uma categoria inexistente gera P2025, que não é tratado (`500`). Excluir uma categoria com **subcategorias** também dispara P2003, mas a mensagem fala em "produtos associados".
- A hierarquia só é carregada até 1 nível. Não há validação contra ciclos (`parentId` apontando para a própria categoria ou para um descendente). **Hipótese:** ciclos são possíveis via `PUT`.
- `createCategory` e `updateCategory` não validam se o `parentId` existe. O erro de FK resultante não é tratado.

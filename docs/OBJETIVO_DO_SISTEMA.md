# Objetivo do Sistema

> **Base da análise:** código-fonte, schema Prisma, README raiz e histórico Git.
> Afirmações sem evidência direta no código estão marcadas como **Hipótese**.
> **Documentos relacionados:** [Arquitetura do Sistema](./ARQUITETURA_DO_SISTEMA.md) · [READMEs de módulos](../src/modules/README.md)

---

## 1. Propósito Principal

Ser o **backend (API REST) de uma loja virtual (e-commerce)**. A API cobre o ciclo completo: cadastro e autenticação do cliente, catálogo de produtos organizado por categorias, carrinho de compras, fechamento do pedido (checkout) com baixa de estoque e o ciclo de vida do pagamento.

O README raiz descreve o sistema como *"API RESTful modular construída com Node.js, Express, Prisma (PostgreSQL) e Redis"*, e o banco padrão se chama `api_ecommerce`.

**Hipótese:** pelo nome do repositório (`6308-spec-driven-development`) e pelos caminhos do `.claude/settings.local.json` (`Alura\6308 - Spec Driven`), o projeto também serve como **base didática** para praticar Spec-Driven Development.

---

## 2. Problemas que o Sistema Resolve

| Problema | Como é resolvido (no código) |
|---|---|
| Identificar clientes e administradores | Cadastro/login com senha em hash bcrypt e JWT com o papel (`USER`/`ADMIN`) |
| Organizar o catálogo | Categorias hierárquicas (`parentId`) e produtos com SKU único, preço, estoque e status |
| Buscar produtos com desempenho | Listagem paginada com filtro por categoria e busca textual *case-insensitive* em nome/descrição, com cache Redis de 60 s |
| Guardar a intenção de compra sem poluir o banco | Carrinho no Redis com TTL de 30 dias |
| Evitar venda sem estoque | Validação de estoque ao adicionar ao carrinho, de novo no checkout e dentro da transação de baixa |
| Preservar o preço praticado | Snapshot de preço em `OrderItem.price`, recalculado a partir do banco no checkout |
| Controlar o status do pagamento | Entidade `Payment` (1:1 com `Order`) com confirmação/cancelamento que propaga o status ao pedido |

---

## 3. Atores

| Ator | Identificação no código | Capacidades |
|---|---|---|
| **Visitante (anônimo)** | Sem header `Authorization` | Registrar-se, fazer login, listar/consultar produtos e categorias, `GET /health` |
| **Cliente (`USER`)** | JWT com `role: USER` | Tudo do visitante + gerenciar o próprio carrinho, fazer checkout, listar os próprios pedidos, ver/editar/excluir o próprio perfil, operar pagamentos |
| **Administrador (`ADMIN`)** | JWT com `role: ADMIN` | Tudo do cliente + CRUD de produtos e categorias, ver/editar/excluir qualquer usuário, alterar `role` de usuários |
| **Gateway de pagamento** | Só citado em comentários (`externalId // clientSecret ou id do gateway`) | **Não integrado.** **Hipótese:** ator externo previsto para o futuro |
| **Consumidores de eventos** | Logs `Evento Emitido: order.created / order.paid` | **Inexistentes.** **Hipótese:** previsão de arquitetura orientada a eventos |

> ⚠️ Hoje qualquer visitante pode se registrar como `ADMIN` (DT-01), e qualquer cliente pode confirmar ou cancelar pagamentos de outros clientes (DT-02). Os papéis acima descrevem a **intenção** visível no código, e não uma garantia efetiva de segurança.

---

## 4. Principais Fluxos de Negócio

### 4.1 Onboarding e autenticação
1. `POST /auth/register` com `name`, `email` e `password` (mín. 6 caracteres). O e-mail precisa ser único (`409 CONFLICT`).
2. A senha recebe hash bcrypt e o usuário é criado.
3. O sistema retorna `accessToken` e `refreshToken`; o refresh fica guardado no Redis.
4. `POST /auth/login` repete a emissão dos tokens. Credenciais inválidas retornam `401`.

### 4.2 Gestão de catálogo (ADMIN)
- Criar, editar e excluir **categorias**. Não é possível excluir uma categoria com produtos (`409`).
- Criar, editar e excluir **produtos**. O SKU é único (`409`). A exclusão é física (`DELETE`).

### 4.3 Navegação no catálogo (público)
- `GET /products?page&limit&categoryId&search` retorna só produtos `ACTIVE`, ordenados por `createdAt desc`, com a categoria incluída.
- `GET /categories` retorna as categorias com as filhas de 1º nível.

### 4.4 Carrinho
1. `POST /cart/items {productId, quantity}` valida a existência do produto e o estoque. Se o item já estiver no carrinho, a quantidade é somada e o estoque total é revalidado.
2. O total é recalculado (`price × quantity`) e o carrinho é salvo no Redis.
3. `DELETE /cart/items/:productId` remove o item.

### 4.5 Checkout
1. `POST /orders` lê o carrinho. Carrinho vazio retorna `400`.
2. Para cada item, valida no banco: o produto existe, há estoque e o status é `ACTIVE`. O preço atual é recapturado.
3. Em uma transação:
   - decrementa o estoque;
   - cria `Order` (`PENDING`) com os `OrderItem`s;
   - cria `Payment` (`AWAITING_CONFIRMATION`).
4. Apaga o carrinho e registra em log o evento `order.created`.

### 4.6 Pagamento
- **Confirmar:** `POST /payments/:id/confirm` com o header `Idempotency-Key`. Coloca `Payment` e `Order` em `PAID` em uma transação. Se já estiver `PAID`, devolve o registro atual.
- **Cancelar:** `POST /payments/:id/cancel` coloca `Payment` e `Order` em `CANCELED`. **Não devolve estoque** (DT-20).
- **Criar intenção:** `POST /payments {orderId}` devolve o pagamento existente ou cria um novo. Como o checkout já cria o pagamento, essa rota é redundante no fluxo padrão. O comentário no código diz "rota pedida na spec".

```mermaid
stateDiagram-v2
    [*] --> PENDING: checkout (Order)
    PENDING --> PAID: payments/:id/confirm
    PENDING --> CANCELED: payments/:id/cancel
    PAID --> CANCELED: payments/:id/cancel (permitido hoje, DT-20)
```

### 4.7 Perfil
- `GET/PUT/DELETE /users/:id`: o próprio usuário ou um ADMIN. Só ADMIN pode alterar `role`. A senha nunca é retornada.

---

## 5. Funcionalidades Centrais

| # | Funcionalidade | Módulo | Estado |
|---|---|---|---|
| F1 | Registro e login com JWT | `auth` | ✅ Implementado |
| F2 | Renovação de token / logout | `auth` | ❌ Não implementado (token salvo, sem endpoint) |
| F3 | Perfil de usuário (ler/editar/excluir) | `users` | ✅ Implementado (com DT-03) |
| F4 | Listagem de usuários (admin) | `users` | ❌ Só existe `userRepository.findAll`, sem rota |
| F5 | Categorias hierárquicas | `categories` | ✅ Implementado (árvore de 1 nível na leitura) |
| F6 | CRUD de produtos | `products` | ✅ Implementado |
| F7 | Busca, filtro e paginação de produtos com cache | `products` | ✅ Implementado |
| F8 | Carrinho persistente (Redis) | `cart` | ✅ Implementado (sem alterar quantidade nem esvaziar) |
| F9 | Checkout com baixa de estoque transacional | `orders` | ✅ Implementado |
| F10 | Histórico de pedidos do cliente | `orders` | ✅ Implementado (sem detalhe por id) |
| F11 | Confirmação/cancelamento de pagamento | `payments` | ⚠️ Stub: sem gateway real e sem controle de dono |
| F12 | Multi-tenancy | transversal | ⚠️ Só nominal (`tenantId = "default"`) |
| F13 | Eventos de domínio | transversal | ⚠️ Simulados via log |
| F14 | Documentação OpenAPI | transversal | ❌ Comentada |

---

## 6. Visão de Produto

**O que existe:** um MVP de backend de e-commerce B2C com catálogo, carrinho, pedido e pagamento simulado, com as preocupações de produção essenciais já endereçadas: hardening HTTP (helmet), compressão, logging estruturado, tratamento centralizado de erros, cache e transações.

**Direções sinalizadas no próprio código** (todas **Hipóteses** de roadmap, baseadas em comentários e campos sem uso):
- Integração com um gateway de pagamento real (`externalId`, `createPaymentIntent`, `Idempotency-Key`).
- Multi-tenancy, com uma loja por tenant (campos `tenantId` e comentário "Configurável por tenant futuramente" no CORS).
- Arquitetura orientada a eventos (`order.created`, `order.paid`, "Webhook: category.updated → Simulado").
- Documentação Swagger (`swagger.yaml` previsto em `server.js`).
- Healthcheck com verificação real de dependências.

---

## 7. Contexto Operacional

| Aspecto | Situação |
|---|---|
| **Runtime** | Node.js 20 (imagem `node:20-alpine`); o README pede Node 18+ |
| **Execução local** | `docker compose up -d` (Postgres + Redis) → `npm run migrate` → `npm run dev` (nodemon) |
| **Execução containerizada** | O serviço `api` no compose roda `prisma generate`, `prisma migrate deploy` e `node src/server.js` (ver DT-40) |
| **Porta** | `PORT`, padrão `3000` |
| **Dependências de runtime** | PostgreSQL 15 (dados transacionais) e Redis 7 (carrinho, cache, refresh token). **Sem o Redis, carrinho, login e listagem de produtos param de funcionar** |
| **Configuração** | Arquivo `.env` (ignorado pelo Git) com as variáveis da [seção 4.5 da Arquitetura](./ARQUITETURA_DO_SISTEMA.md#45-variáveis-de-ambiente) |
| **Observabilidade** | Winston: console + `logs/error.log` + `logs/all.log`. Fora de `development`, só `warn`/`error` |
| **Testes** | Nenhum no estado atual (DT-45) |
| **CI/CD** | Nenhum pipeline no repositório |

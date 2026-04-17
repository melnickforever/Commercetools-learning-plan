# Commercetools Learning Plan

> **For:** Experienced e-commerce developer (20+ yrs B2B/B2C enterprise, Magento background) with JS/TS and basic Node.js knowledge.  
> **Duration:** ~10 weeks · **Goal:** Production-ready Commercetools proficiency.

---

## Prerequisites

- [ ] Node.js ≥ 18 & pnpm installed (`npm install -g pnpm`)
- [ ] TypeScript basics (you already have this ✔)
- [ ] **Commercetools free trial** — sign up at <https://commercetools.com/free-trial> (60-day sandbox project)
- [ ] Install [Merchant Center](https://mc.commercetools.com/) bookmark
- [ ] Recommended IDE: VS Code with REST Client extension (or Postman)

---

## Phase 1 — Foundations (Weeks 1–2)

### Goals
Understand the platform philosophy, core data model, and how it differs from Magento.

### Topics

| Concept | Magento Equivalent | Notes |
|---|---|---|
| **MACH Architecture** (Microservices, API-first, Cloud-native, Headless) | Monolithic MVC | No theme layer, no server-rendered pages |
| **Project** | Magento Instance / Website | Top-level container; holds all resources |
| **ProductType** | Attribute Set | Defines product attributes (schema) |
| **Product / ProductVariant** | Configurable + Simple Products | Product = container, Variants = purchasable SKUs |
| **Category** | Category Tree | Supports nested trees, localized names |
| **Customer / CustomerGroup** | Customer / Customer Group | Similar concept, API-managed |
| **Cart → Order** | Quote → Order | Cart is mutable, Order is immutable snapshot |
| **Channel** | Store View / Source | Used for inventory, pricing, distribution |
| **Store** | Store View | Scopes products, carts, orders for multi-site |
| **Business Unit** | B2B Company Account | Hierarchical company structures for B2B |

### Actions
1. Read the [Commercetools documentation overview](https://docs.commercetools.com/)
2. Explore Merchant Center — create a test product manually
3. Read [API design principles](https://docs.commercetools.com/api/general-concepts) (CTP versioning, optimistic concurrency, eventual consistency)

### 🏋️ Exercise
> Open Merchant Center → create a ProductType with 3 custom attributes → add a Product with 2 variants → assign it to a Category. Observe the JSON in the API playground.

---

## Phase 2 — SDK & Project Setup (Weeks 3–4)

### Goals
Set up a local Node.js/TypeScript project, authenticate with the API, and perform CRUD operations programmatically.

### Project Bootstrap

```bash
# In the current repository directory
pnpm init
pnpm add @commercetools/ts-client @commercetools/platform-sdk dotenv
pnpm add -D typescript ts-node @types/node
pnpm exec tsc --init
```

### Authentication Setup

```typescript
// src/client.ts
import { ClientBuilder } from '@commercetools/ts-client';
import { createApiBuilderFromCtpClient } from '@commercetools/platform-sdk';
import * as dotenv from 'dotenv';
dotenv.config();

const projectKey = process.env.CTP_PROJECT_KEY!;

const ctpClient = new ClientBuilder()
  .withProjectKey(projectKey)
  .withClientCredentialsFlow({
    host: 'https://auth.europe-west1.gcp.commercetools.com',
    credentials: {
      clientId: process.env.CTP_CLIENT_ID!,
      clientSecret: process.env.CTP_CLIENT_SECRET!,
    },
  })
  .withHttpMiddleware({
    host: 'https://api.europe-west1.gcp.commercetools.com',
  })
  .build();

export const apiRoot = createApiBuilderFromCtpClient(ctpClient)
  .withProjectKey({ projectKey });
```

### Topics
- Client credentials vs password flow vs anonymous flow
- `where` predicates & query parameters (pagination, sorting, expansion)
- Update actions pattern (optimistic concurrency with `version`)

### 🏋️ Exercises
1. **Query** — Fetch all categories and print their tree structure
2. **Create** — Programmatically create a ProductType, then a Product with 2 variants
3. **Update** — Publish the product, then change its price using update actions
4. **Delete** — Unpublish and delete the product

---

## Phase 3 — Core Commerce Flows (Weeks 5–6)

### Goals
Implement the full purchase lifecycle and customer management via API.

### 3A: Cart & Order Flow

```typescript
// Create a cart
const cart = await apiRoot.carts().post({
  body: { currency: 'EUR', country: 'DE' }
}).execute();

// Add a line item
await apiRoot.carts().withId({ ID: cart.body.id }).post({
  body: {
    version: cart.body.version,
    actions: [{ action: 'addLineItem', sku: 'my-sku-001', quantity: 2 }],
  }
}).execute();

// Create order from cart
await apiRoot.orders().post({
  body: { cart: { id: cart.body.id }, version: updatedCart.body.version }
}).execute();
```

### 3B: Customer Management
- Sign-up (`customers().post(...)`)
- Sign-in (`login().post(...)`)
- Password reset flow (token creation → confirmation)
- Customer Groups for B2B tiered pricing

### 3C: Pricing & Inventory
| Feature | Description | Magento Comparison |
|---|---|---|
| **Embedded Prices** | Prices live inside ProductVariant | Catalog price |
| **Standalone Prices** | Decoupled price entity | Tier/group pricing |
| **Price Selection** | By currency, country, customerGroup, channel | Price scope per store view |
| **Inventory (InventoryEntry)** | Per-SKU per-channel stock | Source / Stock |

### 🏋️ Exercises
1. Build a CLI script: `create customer → create cart → add items → set shipping address → create order`
2. Set up channel-based pricing: same SKU, different prices for "B2B" vs "B2C" channels
3. Track inventory: reduce stock on order creation

---

## Phase 4 — Extensibility & Customization (Weeks 7–8)

### Goals
Extend the platform without forking — the composable commerce way.

### 4A: Custom Types & Custom Fields

```typescript
// Define a custom type for Orders
await apiRoot.types().post({
  body: {
    key: 'order-internal-notes',
    name: { en: 'Internal Notes' },
    resourceTypeIds: ['order'],
    fieldDefinitions: [
      {
        name: 'erp-reference',
        label: { en: 'ERP Reference' },
        required: false,
        type: { name: 'String' },
      },
    ],
  },
}).execute();
```

> **Magento parallel:** Custom Attributes on entities. In CT, "Custom Fields" can be attached to Orders, Line Items, Customers, Payments, etc.

### 4B: API Extensions (Synchronous)
- HTTP-triggered functions that intercept API calls (like Magento's `before`/`around` plugins)
- Use cases: validate cart before order, enrich data, call external tax service
- Destination: AWS Lambda, GCP Function, or any HTTPS endpoint

### 4C: Subscriptions (Asynchronous)
- Event notifications pushed to a message queue (like Magento's event/observer)
- Destinations: AWS SQS/SNS, GCP Pub/Sub, Azure Service Bus
- Use cases: sync orders to ERP, send emails, update search index

### 4D: Comparison Table

| Magento | Commercetools | Type |
|---|---|---|
| Plugin (before/after/around) | **API Extension** | Synchronous |
| Observer / Event | **Subscription** | Asynchronous |
| Custom Module | **Connect Connector** | Deployment unit |
| EAV Attribute | **Custom Type + Field** | Data extension |

### 🏋️ Exercises
1. Create a Custom Type for `line-item` with a "gift-message" field
2. Build an API Extension (Node.js HTTP endpoint) that rejects carts with > 10 items
3. Set up a Subscription that logs order-created events to a local endpoint (use `ngrok` for local testing)

---

## Phase 5 — Deployment, Migration & Advanced (Weeks 9–10)

### Goals
Understand production deployment patterns and plan a Magento-to-CT migration.

### 5A: Commercetools Connect
- Official deployment platform for connectors (like Magento Marketplace apps)
- Standardized project structure, CI/CD built-in
- [Connect docs](https://docs.commercetools.com/connect/)

### 5B: Import API
- Bulk import for Products, Prices, Inventory, Customers, Orders
- Designed for migration & ongoing data feeds
- Handles large volumes with async processing + status tracking

### 5C: Stores & Business Units (Multi-site B2B/B2C)
- **Store**: scopes carts, orders, products per channel (= Magento Store View)
- **Business Unit**: models company hierarchies with roles (= Magento Company Account in B2B)
- **Associate Roles**: buyer, admin, approver (approval flows)

### 5D: Magento → Commercetools Migration Checklist

| Area | Strategy |
|---|---|
| **Catalog** | Map Attribute Sets → ProductTypes; Products → Products+Variants; Use Import API for bulk load |
| **Categories** | Flatten/restructure if needed; import via API |
| **Customers** | Migrate profiles; passwords cannot transfer (force reset); map Customer Groups |
| **Orders** | Historical orders: import via Import API or keep in Magento as read-only archive |
| **Pricing** | Map tier prices → Standalone Prices with customerGroup; map store-level prices → channel prices |
| **Customizations** | Audit all Magento modules; rebuild as API Extensions, Subscriptions, or Connect connectors |
| **Integrations** | ERP/PIM/CMS — reconnect to CT APIs (usually simpler since everything is API-first) |
| **Frontend** | Headless: build new frontend (Next.js, Nuxt, etc.) consuming CT APIs |

### 🏋️ Exercises
1. Write an Import API script that bulk-loads 100 products from a CSV
2. Set up 2 Stores ("B2B" and "B2C") with different product selections and pricing
3. Create a Business Unit with 2 Associates (admin + buyer) and test scoped cart creation

---

## Recommended Resources

| Resource | Link |
|---|---|
| Official Docs | <https://docs.commercetools.com/> |
| API Reference | <https://docs.commercetools.com/api/> |
| TypeScript SDK | <https://github.com/commercetools/commercetools-sdk-typescript> |
| Merchant Center | <https://mc.commercetools.com/> |
| Connect Docs | <https://docs.commercetools.com/connect/> |
| Import API | <https://docs.commercetools.com/import-api/> |
| Commercetools YouTube | <https://www.youtube.com/@commercetools> |
| MACH Alliance | <https://machalliance.org/> |

---

## Progress Tracker

- [ ] **Phase 1** — Foundations
- [ ] **Phase 2** — SDK & Project Setup
- [ ] **Phase 3** — Core Commerce Flows
- [ ] **Phase 4** — Extensibility & Customization
- [ ] **Phase 5** — Deployment, Migration & Advanced

---

*Good luck! With your Magento and e-commerce background, many concepts will map directly — the biggest shift is embracing API-first and composable architecture.* 🚀

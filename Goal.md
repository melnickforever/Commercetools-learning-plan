# Commercetools Learning

> **Framework:** OKR (Objectives & Key Results) aligned with 10-week learning plan

---

## 🎯 Primary Goal: Achieve Production-Ready Commercetools Proficiency

**Timeframe:** 10 weeks  
**Objective:** Master Commercetools API-first architecture and build production-ready e-commerce solutions comparable to Magento capabilities.

---

## Phase 1 Goals (Weeks 1–2): Foundations & Architecture

### Goal 1.1 — Understand MACH & API-First Paradigm

**Description:**  
Bridge your Magento monolithic experience to composable commerce architecture. Establish mental models of how Commercetools differs fundamentally from Magento.

**Key Results:**
- [ ] Complete official Commercetools documentation overview (target: 6 hours)
- [ ] Create a **10-point comparison matrix** (Magento vs. Commercetools) covering at least: data model, deployment, extensibility, and headless approach
- [ ] Pass Merchant Center tutorial: manually create ProductType, Product with 2 variants, and Category
- [ ] Write a **1-page summary** explaining MACH architecture and why it matters for B2B enterprise

### Goal 1.2 — Master Core Data Model

**Description:**  
Understand how Commercetools organizes e-commerce entities and how they map to Magento concepts.

**Key Results:**
- [ ] Identify and document 8+ core resources (Project, ProductType, Product, Category, Customer, Cart, Order, Channel)
- [ ] Create visual diagrams showing relationships between Product ↔ ProductVariant, Cart ↔ Order, Pricing strategies
- [ ] Explain 3 key differences in Commercetools data model vs. Magento (immutability, versioning, eventual consistency)
- [ ] Review API design principles documentation (versioning, CTP endpoints, update actions)

---

## Phase 2 Goals (Weeks 3–4): SDK & Project Setup

### Goal 2.1 — Set Up Development Environment & Authentication

**Description:**  
Establish a local TypeScript/Node.js project and successfully authenticate against the Commercetools API.

**Key Results:**
- [ ] Bootstrap project with pnpm, TypeScript, and required SDKs
- [ ] Create `.env` with valid CTP credentials (Project Key, Client ID, Client Secret)
- [ ] Write `src/client.ts` that initializes API client with **ClientBuilder pattern**
- [ ] Successfully execute **at least 1 API request** (e.g., fetch categories)
- [ ] Document setup steps in a local `SETUP.md` file for reproducibility

### Goal 2.2 — Perform Basic CRUD Operations

**Description:**  
Demonstrate proficiency with Query, Create, Update, Delete (CRUD) patterns using the TypeScript SDK.

**Key Results:**
- [ ] **Query:** Write script to fetch all categories and pretty-print tree structure
- [ ] **Create:** Programmatically create a ProductType with 3 attributes
- [ ] **Create:** Add a Product with 2 SKU variants using created ProductType
- [ ] **Update:** Publish the product, then modify its price via update actions
- [ ] **Delete:** Unpublish and delete the product
- [ ] Submit **5 working script files** demonstrating each operation

---

## Phase 3 Goals (Weeks 5–6): Core Commerce Flows

### Goal 3.1 — Implement Cart & Order Lifecycle

**Description:**  
Build end-to-end e-commerce purchase flow: cart creation → line items → shipping → order creation.

**Key Results:**
- [ ] Create CLI script: `create empty cart`
- [ ] Extend script: `add line item to cart` (by SKU & quantity)
- [ ] Add logic: `set shipping address and country`
- [ ] Complete flow: `convert cart to order`
- [ ] Test scenario: add 3 items, apply discounts (if available), create order
- [ ] Document flow with **sequence diagram or pseudocode**

### Goal 3.2 — Master Customer Management & Authentication

**Description:**  
Implement customer lifecycle: sign-up, sign-in, password reset, and customer group assignment.

**Key Results:**
- [ ] Build customer sign-up script (`customers().post(...)`)
- [ ] Implement customer login with password verification
- [ ] Build password reset flow (token generation → confirmation endpoint)
- [ ] Assign customer to CustomerGroup for B2B tiered pricing
- [ ] Create **integration test** covering full customer journey (signup → login → cart → order)

### Goal 3.3 — Implement Pricing & Inventory Strategy

**Description:**  
Understand and implement Commercetools pricing model including embedded prices, standalone prices, and channel-based scoping.

**Key Results:**
- [ ] Set up **2 Channels**: "B2B" and "B2C"
- [ ] Create Standalone Prices for same SKU with different prices per channel
- [ ] Implement CustomerGroup-based pricing (e.g., "Wholesale" gets 20% discount)
- [ ] Set up inventory tracking: reduce stock on order creation
- [ ] Write scripts demonstrating: embedded prices, standalone prices, and price selection logic

---

## Phase 4 Goals (Weeks 7–8): Extensibility & Customization

### Goal 4.1 — Define Custom Types & Fields

**Description:**  
Extend Commercetools resources with custom fields without modifying the platform core.

**Key Results:**
- [ ] Create Custom Type for Orders with 2 fields: `erp-reference` (String) and `internal-notes` (Text)
- [ ] Create Custom Type for LineItems with `gift-message` (String) and `gift-wrap` (Boolean)
- [ ] Create Custom Type for Customers with `company-id` (String) and `department` (String)
- [ ] Write scripts to: define types, add custom fields to resources, query custom fields
- [ ] Document 3 use cases where custom fields replace Magento custom attributes

### Goal 4.2 — Build API Extensions (Synchronous Hooks)

**Description:**  
Create synchronous extensions to validate, enrich, or intercept API calls (like Magento plugins).

**Key Results:**
- [ ] Build Node.js HTTP endpoint that intercepts cart operations
- [ ] Implement **cart validation rule**: reject carts with >10 line items
- [ ] Implement **data enrichment**: auto-set shipping address based on customer history
- [ ] Register API Extension in Commercetools platform
- [ ] Test extension: verify it fires on cart creation/update
- [ ] Document differences from Magento `around` plugins

### Goal 4.3 — Set Up Event Subscriptions (Asynchronous Events)

**Description:**  
Handle asynchronous business events via Subscriptions (like Magento observers/events).

**Key Results:**
- [ ] Create local HTTP endpoint that logs incoming events
- [ ] Register Subscription for `order.created` events
- [ ] Use `ngrok` to expose local endpoint to Commercetools
- [ ] Trigger order creation and verify event is received
- [ ] Build real subscription destination: SNS/SQS (or log to file for development)
- [ ] Document 3 event types: `order.created`, `product.updated`, `customer.created`

---


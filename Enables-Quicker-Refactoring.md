# CRUD Template Strategy in a Strangler Fig Migration

When migrating a legacy system using the **strangler fig pattern**, you have two main options for templating:

---

## 🛠️ Option 1: Fork the CRUD Template
- **Pros**
  - Bake in strangler-specific features (proxying, feature toggles, dual persistence adapters).
  - Keeps migration-specific scaffolding separate from your “clean” greenfield template.
- **Cons**
  - You now maintain two templates: one for legacy migration, one for new projects.
  - Risk of divergence if you update one but forget the other.

---

## 🧩 Option 2: Self-Contained Strangler Layer
- **Idea**: Keep your CRUD template pristine, and implement strangler mechanics in a **dedicated infrastructure layer** (or adapter).
- **Examples**
  - **Routing Gateway**: YARP/Kong/NGINX layer forwards calls either to legacy or new app.
  - **Feature Toggles**: A “routing service” decides which code path to use.
  - **Dual Persistence**: Temporary adapters sync writes between legacy DB and new DB, while reads slowly shift over.
- **Pros**
  - One canonical CRUD template for all projects.
  - Strangler logic is encapsulated — easier to rip out later.
- **Cons**
  - Slightly more moving parts to design early (routing, session sharing, data sync).

---

## ⚖️ Which Strategy to Choose?
- **If refactoring multiple legacy apps over time** → build a **self-contained strangler layer**.  
  Keeps the CRUD template clean, reusable, and long-lived.
- **If this is a one-off refactor** → a **migration fork** may be more pragmatic.  
  You’ll move faster, and once the legacy system is gone, you can retire the fork.

---

## ✅ Rule of Thumb
- **Product mindset (long term)** → isolate strangler concerns in an infrastructure layer.  
- **Project mindset (short term)** → fork your CRUD template and tailor it for migration.

---

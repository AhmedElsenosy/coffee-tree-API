# ☕ Coffee Tree — Database Schema (v2 — Post-Review)

**Project:** Coffee Shop Backend (Beans, Drinks & Machines)
**Database:** PostgreSQL
**Status:** Updated after a design review round — see "What Changed" below

---

## 📌 Overview

This schema supports 4 product-facing features under one flexible design:
- **Coffee Beans** (Turkish / French / Espresso) → weight + roast level variants
- **Ready Drinks** (Latte, Cappuccino...) → single price
- **Coffee Machines** → single price + technical specs
- **Reviews, Cart & Wishlist** → customer engagement features (registered users only)

Design pattern: **Class Table Inheritance** — one shared `products` table (Supertype) + specialized extension tables (`product_variants`, `machine_details`) for type-specific attributes.

---

## 🔧 What Changed in This Version (Review Fixes)

| # | Issue | Fix Applied |
|---|---|---|
| 1 | `saved_address_id` in `orders` was a loose reference, not a real FK | Now a real **FK → addresses.id** with `onDelete: SetNull`. Snapshot fields (`delivery_street`, `delivery_city`...) are untouched — this only stops orphaned/invalid IDs from being stored. |
| 2 | `stock_quantity` was `Float` in `products` and `product_variants` | Changed to **Int** in both. Drinks, machines, and bean packets are all sold by whole unit — a `Float` allowed nonsensical values like "2.5 bags". |
| 3 | No safe way to delete a `Product` that has order history | Added **`is_active`** (Boolean, soft delete) to `products`, separate from `in_stock` (which just means "sold out right now"). `order_items.product_id` now uses **`onDelete: Restrict`** — the database physically refuses to delete a product with existing orders. Admins deactivate via `is_active = false` instead. |
| 4 | `product_variants` had no working uniqueness check for (product, weight, roast) | A plain composite `UNIQUE` constraint breaks when `roast_level` is `NULL` (Postgres treats every `NULL` as distinct). Fixed with a **partial/expression unique index** that normalizes `NULL` before comparing — see the `product_variants` section below. |
| 5 | `coffee_category` on `products` duplicates `categories.type` | Kept intentionally (avoids a JOIN on every catalog filter query — this matters at scale), but must be **kept in sync at the application level** (e.g. a Django `pre_save` signal that overwrites `coffee_category` from `category.type` whenever `category_id` changes). |
| 6 | No way to review products, save a cart, or save favorites | Added **`reviews`**, **`cart_items`**, **`wishlist_items`** tables (details below). |

---

## 🔹 Enums

| Enum | Values |
|---|---|
| `UserRole` | CUSTOMER, ADMIN |
| `CoffeeCategory` | TURKISH, FRENCH, ESPRESSO, DRINKS, MACHINES |
| `CoffeeType` | PLAIN, CARDAMOM, HAZELNUT, HAZELNUT_PIECES, CARAMEL, MOCHA, APPLE_SHISHA, CLASSIC_ESPRESSO, DRINK |
| `RoastLevel` | LIGHT, MEDIUM, DARK |
| `CoffeeWeight` | EIGHTH_KG (125g), QUARTER_KG (250g), HALF_KG (500g), ONE_KG (1000g) |
| `OrderStatus` | PENDING, CONFIRMED, PREPARING, READY, OUT_FOR_DELIVERY, DELIVERED, CANCELLED, REFUNDED |
| `PaymentStatus` | PENDING, PAID, FAILED, REFUNDED |
| `PaymentMethod` | CASH_ON_DELIVERY, CREDIT_CARD, WHATSAPP_TRANSFER |

---

## 🔹 Table: `users`

| Column | Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| email | String | Unique |
| email_verified | Timestamp | Nullable |
| password | String | Hashed (bcrypt) |
| name | String | Nullable |
| phone | String | Unique |
| role | UserRole | Default: CUSTOMER |
| created_at / updated_at | Timestamp | — |
| last_login_at | Timestamp | Nullable |

**Relations:** 1 User → many Address · 1 User → many Order · 1 User → many Review · 1 User → many CartItem · 1 User → many WishlistItem

---

## 🔹 Table: `addresses`

| Column | Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| user_id | UUID | FK → users.id (Cascade delete) |
| label | String | Required (e.g "Home") |
| street | String | Required |
| city | String | Required |
| state | String | Nullable |
| country | String | Default: "Egypt" |
| postal_code | String | Nullable |
| is_default | Boolean | Default: false |
| created_at / updated_at | Timestamp | — |

**Relations:** 1 Address → many Order *(via `saved_address_id`, optional reference)*

---

## 🔹 Table: `categories`

| Column | Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| name | String | Unique |
| name_ar | String | Required |
| slug | String | Unique (URL-friendly) |
| type | CoffeeCategory | — |
| description / description_ar | String | Nullable |
| image | String | Nullable |
| display_order | Int | Default: 0 |
| is_active | Boolean | Default: true |

**Relations:** 1 Category → many Product

---

## 🔹 Table: `products` ⭐ (Shared base table for all product types)

| Column | Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| name / name_ar | String | Required |
| slug | String | Unique |
| description / description_ar | String | Nullable |
| category_id | UUID | FK → categories.id |
| coffee_category | CoffeeCategory | Duplicated from `category.type` — see fix #5 above |
| coffee_type | CoffeeType | Nullable (not used for machines) |
| base_price | Decimal(10,2) | Used directly for DRINKS & MACHINES |
| in_stock | Boolean | Default: true — "sold out right now" |
| **is_active** | **Boolean** | **Default: true — soft-delete flag, see fix #3** |
| stock_quantity | **Int** | Default: 0 *(was Float — fix #2)* |
| low_stock_alert | Int | Default: 5 |
| images | String[] | Array of image URLs |
| thumbnail | String | Nullable |
| featured | Boolean | Default: false |
| display_order | Int | Default: 0 |
| created_at / updated_at | Timestamp | — |

**Relations:**
- 1 Product → many ProductVariant *(beans only)*
- 1 Product → 1 MachineDetails *(machines only)*
- 1 Product → many OrderItem
- 1 Product → many Review, CartItem, WishlistItem

---

## 🔹 Table: `product_variants` (Extension — Beans only, 1-to-Many)

| Column | Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| product_id | UUID | FK → products.id (Cascade delete) |
| roast_level | RoastLevel | Nullable (French/Espresso = NULL) |
| weight | CoffeeWeight | Required |
| price | Decimal(10,2) | Required |
| stock_quantity | **Int** | Default: 0 *(was Float — fix #2)* |
| image | String | Nullable |
| sku | String | Unique product code |
| is_available | Boolean | Default: true |
| created_at / updated_at | Timestamp | — |

**Uniqueness (fix #4):** a plain `UNIQUE(product_id, weight, roast_level)` does NOT work because Postgres treats every `NULL` as distinct — a French coffee variant could be duplicated by mistake. Use a **partial/expression unique index** instead:
```sql
CREATE UNIQUE INDEX idx_variant_unique
ON product_variants (product_id, weight, COALESCE(roast_level, 'NONE'));
```
In Django this maps to a `UniqueConstraint` using `Coalesce` in the expression (Django 4.2+ supports this natively).

**Relations:** 1 ProductVariant → many OrderItem *(optional)* · 1 ProductVariant → many CartItem

---

## 🔹 Table: `machine_details` (Extension — Machines only, 1-to-1)

| Column | Type | Constraints |
|---|---|---|
| **product_id** | UUID | **Primary Key + FK → products.id** (Cascade delete) |
| brand | String | Required |
| model | String | Nullable |
| power_watts | Int | Nullable |
| capacity_liters | Float | Nullable |
| capacity_cups | Int | Nullable |
| color | String | Nullable |
| warranty_months | Int | Default: 12 |
| country_of_origin | String | Nullable |
| additional_specs | JSON | Flexible extra specs |
| created_at / updated_at | Timestamp | — |

---

## 🔹 Table: `orders`

| Column | Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| order_number | String | Unique (e.g "ORD-2026-0001") |
| user_id | UUID | FK → users.id (SetNull) — NULL if guest |
| guest_name | String | Required |
| guest_email | String | Nullable |
| guest_phone | String | Required |
| delivery_street | String | Snapshot, required |
| delivery_city | String | Snapshot, required |
| delivery_state / delivery_notes | String | Nullable |
| **saved_address_id** | **UUID** | **FK → addresses.id (SetNull), nullable — now a real FK (fix #1)** |
| subtotal / delivery_fee / discount / total | Decimal(10,2) | — |
| status | OrderStatus | Default: PENDING |
| payment_status | PaymentStatus | Default: PENDING |
| payment_method | PaymentMethod | Default: CASH_ON_DELIVERY |
| customer_notes / admin_notes | String | Nullable |
| created_at / updated_at | Timestamp | — |
| confirmed_at / delivered_at / cancelled_at | Timestamp | Nullable |

**Relations:** 1 Order → many OrderItem · 1 Order → many OrderStatusHistory · 1 Order → many Review *(optional, for verified-purchase badge)*

---

## 🔹 Table: `order_items`

| Column | Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| order_id | UUID | FK → orders.id (Cascade delete) |
| product_id | UUID | **FK → products.id (`onDelete: Restrict`) — fix #3, blocks deleting products with order history** |
| variant_id | UUID | FK → product_variants.id (SetNull), nullable |
| name / name_ar | String | Snapshot at order time |
| weight | String | Snapshot text |
| quantity | Int | Required |
| unit_price / total_price | Decimal(10,2) | Snapshot pricing |
| coffee_type / roast_level | String | Snapshot text |
| notes | String | Nullable |
| created_at | Timestamp | — |

---

## 🔹 Table: `order_status_history`

| Column | Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| order_id | UUID | FK → orders.id (Cascade delete) |
| status | OrderStatus | Required |
| notes | String | Nullable |
| changed_by | UUID | FK → users.id |
| created_at | Timestamp | — |

---

## 🔹 Table: `reviews` 🆕

| Column | Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| product_id | UUID | FK → products.id (Cascade delete) |
| user_id | UUID | FK → users.id (Cascade delete) — reviews require an account |
| order_id | UUID | FK → orders.id (SetNull), nullable — links to a specific order for a "Verified Purchase" badge |
| rating | Int | Required, 1–5 |
| comment | Text | Nullable |
| is_verified_purchase | Boolean | Default: false |
| created_at / updated_at | Timestamp | — |

**Constraints:** `UNIQUE(product_id, user_id)` — one review per user per product.

---

## 🔹 Table: `cart_items` 🆕

| Column | Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| user_id | UUID | FK → users.id (Cascade delete) — cart persistence requires an account; guests use a client-side/session cart until they check out |
| product_id | UUID | FK → products.id (Cascade delete) |
| variant_id | UUID | FK → product_variants.id (Cascade delete), nullable |
| quantity | Int | Required, default 1 |
| created_at / updated_at | Timestamp | — |

**Constraints:** `UNIQUE(user_id, product_id, variant_id)` — adding the same item again increments quantity instead of duplicating the row.

---

## 🔹 Table: `wishlist_items` 🆕

| Column | Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| user_id | UUID | FK → users.id (Cascade delete) |
| product_id | UUID | FK → products.id (Cascade delete) |
| created_at | Timestamp | — |

**Constraints:** `UNIQUE(user_id, product_id)` — a product can only appear once per user's wishlist.

---

## 🔹 Table: `settings`

| Column | Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| key | String | Unique (e.g "delivery_fee") |
| value | String | Required |
| type | String | Default: "string" |

**Purpose:** Key-value store for site-wide config (delivery fee, min order amount, store open/closed...) editable by admin without a code deploy.

---

## 🔗 Relationship Map (Updated)

```
User (1) ──< (N) Address
User (1) ──< (N) Order              [optional - guest checkout]
User (1) ──< (N) OrderStatusHistory [changed_by]
User (1) ──< (N) Review
User (1) ──< (N) CartItem
User (1) ──< (N) WishlistItem

Category (1) ──< (N) Product

Product (1) ──< (N) ProductVariant      [beans only]
Product (1) ──── (1) MachineDetails     [machines only - shared PK]
Product (1) ──< (N) OrderItem
Product (1) ──< (N) Review
Product (1) ──< (N) CartItem
Product (1) ──< (N) WishlistItem
                     [drinks: no extension table, uses base_price directly]

ProductVariant (1) ──< (N) OrderItem    [optional]
ProductVariant (1) ──< (N) CartItem     [optional]

Address (1) ──< (N) Order  [saved_address_id, SetNull]

Order (1) ──< (N) OrderItem
Order (1) ──< (N) OrderStatusHistory
Order (1) ──< (N) Review  [optional, verified purchase]
```

---

## 📎 Future Considerations (discussed, not built yet)

These came up during the review but are intentionally deferred until they're actually needed:

| Table | When to add it |
|---|---|
| `payments` | Once `CREDIT_CARD` is backed by a real payment gateway (transaction_id, gateway reference, amount, gateway_response) |
| `coupons` | Once discount codes need tracking (code, value, expiry, usage count) — `orders.discount` alone isn't traceable |
| `delivery_zones` | Once delivery fees vary by city/area instead of a flat rate |

**On indexing:** every foreign key column (`product_id`, `order_id`, `category_id`, `variant_id`, `user_id`...) should be indexed for join performance at scale. In raw PostgreSQL this needs an explicit `CREATE INDEX`; Django's ORM adds this automatically for `ForeignKey` fields by default, so this is mostly a non-issue as long as the models stay as plain Django `ForeignKey`s.

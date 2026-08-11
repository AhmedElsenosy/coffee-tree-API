# AI Agent Prompt — Coffee Tree Backend (Django + DRF)

You are helping build the backend for **Coffee Tree**, a coffee shop e-commerce platform. Read this entire document before writing any code — it contains the finalized architecture, tech stack, and database design decisions, including fixes applied after a design review round. Follow them exactly; do not introduce a different structure, ORM pattern, or package manager without asking first.

---

## 1. Project Overview

Coffee Tree sells three distinct product families through one online store:
1. **Coffee beans** (Turkish / French / Espresso) — sold in weight variants (125g–1kg), with roast level options for Turkish coffee.
2. **Ready-made drinks** (latte, cappuccino, etc.) — single price, no variants.
3. **Coffee machines** — single price, tracked with brand/model/specs, stock tracked by unit quantity.

Customers can order as **guests** (no account required) or as **registered users** (optional accounts with saved addresses, order history, reviews, cart, and wishlist). Admins manage the full catalog and order lifecycle through Django Admin.

This is currently a solo/portfolio-style project built to demonstrate solid backend architecture, not yet running in production at scale — prioritize clean, correct, idiomatic Django/DRF code over premature optimization.

---

## 2. Tech Stack (Decided — do not change)

- **Framework:** Django + Django REST Framework (DRF)
- **Database:** PostgreSQL
- **Auth:** Token-based (JWT via `djangorestframework-simplejwt`)
- **Admin:** Django Admin (used as the real internal admin panel — register all catalog/order models properly with list_display, filters, search_fields, and inlines where useful)
- **API Docs:** `drf-spectacular` for OpenAPI/Swagger docs
- **Migrations:** Django's built-in migration system (`makemigrations` / `migrate`)
- **Package/Environment Manager:** Standard `pip` + `venv`. Dependencies are tracked in `requirements.txt` (generated via `pip freeze > requirements.txt`). Do **not** use `uv`, `poetry`, or `pipenv` — this project intentionally uses the plain pip workflow.

**Note on future AI features:** If AI/LLM features (chatbot, recommendations, etc.) are added later, they will live in a **separate FastAPI microservice**, not inside this Django project. Do not add AI/LLM dependencies here.

---

## 3. Database Schema Design Pattern

We use **Class Table Inheritance** for the product catalog because we have 3 product types with very different attributes (beans need weight/roast variants, machines need brand/power/warranty, drinks need neither). A single flat `Product` table with nullable columns for every type was rejected as bad design (nullable column explosion).

**Pattern:**
- `Product` = shared base table (Supertype) — used directly for drinks and machines via `base_price`
- `ProductVariant` = extension table, 1-to-Many, **beans only** (weight + roast level + price per variant)
- `MachineDetails` = extension table, 1-to-1, **machines only**, using `product_id` as its own Primary Key (shared PK pattern — guarantees true 1:1 at the DB level, not just a unique constraint)

**Order snapshot pattern:** `Order` stores delivery address as a snapshot (not a live FK to `Address` for the actual delivery fields), and `OrderItem` stores product name/price/weight/roast as a snapshot at order time. This protects historical order data if a product's price changes or an address is deleted later.

---

## 4. Critical Fixes From Design Review (must be implemented exactly as described)

These were caught in a review round and are **not optional** — implement all of them:

1. **`orders.saved_address_id` is a real Foreign Key** → `Address`, `on_delete=models.SET_NULL`, `null=True`. It is a reference only (not a source of truth — the actual delivery data lives in the snapshot fields `delivery_street`, `delivery_city`, etc.), but it must be a real FK so the database enforces referential integrity instead of allowing an orphaned/invalid ID.

2. **`stock_quantity` is an `IntegerField`**, not `FloatField`, on both `Product` and `ProductVariant`. Everything in this store (bean bags, drinks, machines) is sold as whole units — fractional stock values like 2.5 are meaningless here.

3. **Soft delete for `Product`:**
   - Add `is_active = models.BooleanField(default=True)` to `Product`, separate from `in_stock` (`in_stock` = "sold out right now", `is_active` = "not shown on the site at all / effectively deleted").
   - `OrderItem.product` must use `on_delete=models.PROTECT` (Django's equivalent of SQL `RESTRICT`) — this makes it a hard database-level error to delete a `Product` that has order history. Admins deactivate products via `is_active=False` instead of deleting them.
   - `OrderItem.variant` uses `on_delete=models.SET_NULL, null=True` (it's already optional since machines/drinks have no variant).

4. **`ProductVariant` uniqueness must handle NULL `roast_level` correctly.** A plain `unique_together = ("product", "weight", "roast_level")` silently fails to prevent duplicates when `roast_level` is `NULL` (Postgres treats every `NULL` as distinct from every other `NULL`). Implement this instead as a `UniqueConstraint` using `Coalesce` on `roast_level` (Django 4.2+):
   ```python
   from django.db.models import UniqueConstraint
   from django.db.models.functions import Coalesce
   from django.db.models import Value

   class Meta:
       constraints = [
           UniqueConstraint(
               "product", "weight",
               Coalesce("roast_level", Value("NONE")),
               name="unique_variant_per_product_weight_roast",
           )
       ]
   ```

5. **`Product.coffee_category` intentionally duplicates `Product.category.type`** (kept for fast filtering without a JOIN on every catalog query). This redundancy must be kept in sync at the application level: override `Product.save()` (or use a `pre_save` signal) to always set `self.coffee_category = self.category.type` before saving, so the two values can never drift apart. Do not let the API accept `coffee_category` as independently settable — derive it, don't trust client input for it.

6. **Every foreign key column should be indexed.** Django adds an index automatically for standard `ForeignKey` fields by default — do not disable this with `db_index=False`. Double check this holds true for every FK across all apps once models are written.

---

## 5. Full Database Schema

### Enums (implement as Django `TextChoices`)
- `UserRole`: CUSTOMER, ADMIN
- `CoffeeCategory`: TURKISH, FRENCH, ESPRESSO, DRINKS, MACHINES
- `CoffeeType`: PLAIN, CARDAMOM, HAZELNUT, HAZELNUT_PIECES, CARAMEL, MOCHA, APPLE_SHISHA, CLASSIC_ESPRESSO, DRINK
- `RoastLevel`: LIGHT, MEDIUM, DARK
- `CoffeeWeight`: EIGHTH_KG (125g), QUARTER_KG (250g), HALF_KG (500g), ONE_KG (1000g)
- `OrderStatus`: PENDING, CONFIRMED, PREPARING, READY, OUT_FOR_DELIVERY, DELIVERED, CANCELLED, REFUNDED
- `PaymentStatus`: PENDING, PAID, FAILED, REFUNDED
- `PaymentMethod`: CASH_ON_DELIVERY, CREDIT_CARD, WHATSAPP_TRANSFER

### `users`
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| email | String | unique |
| email_verified | DateTime | nullable |
| password | String | hashed |
| name | String | nullable |
| phone | String | unique |
| role | UserRole | default CUSTOMER |
| created_at / updated_at | DateTime | |
| last_login_at | DateTime | nullable |

Relations: 1 User → N Address, N Order, N Review, N CartItem, N WishlistItem

### `addresses`
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| user_id | FK → users.id | on_delete=CASCADE |
| label | String | e.g. "Home" |
| street / city | String | required |
| state / postal_code | String | nullable |
| country | String | default "Egypt" |
| is_default | Boolean | default false |
| created_at / updated_at | DateTime | |

### `categories`
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| name | String | unique |
| name_ar | String | required |
| slug | String | unique, URL-friendly |
| type | CoffeeCategory | |
| description / description_ar | String | nullable |
| image | String | nullable |
| display_order | Int | default 0 |
| is_active | Boolean | default true |

Relations: 1 Category → N Product

### `products` (Supertype — shared base table)
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| name / name_ar | String | required |
| slug | String | unique |
| description / description_ar | String | nullable |
| category_id | FK → categories.id | |
| coffee_category | CoffeeCategory | derived/synced from category.type — see fix #5 |
| coffee_type | CoffeeType | nullable |
| base_price | Decimal(10,2) | used directly for DRINKS & MACHINES |
| in_stock | Boolean | default true — sold out flag |
| **is_active** | **Boolean** | **default true — soft delete flag, fix #3** |
| stock_quantity | **Int** | default 0 — fix #2 |
| low_stock_alert | Int | default 5 |
| images | Array of String | |
| thumbnail | String | nullable |
| featured | Boolean | default false |
| display_order | Int | default 0 |
| created_at / updated_at | DateTime | |

Relations: 1 Product → N ProductVariant (beans only) · 1 Product → 1 MachineDetails (machines only) · 1 Product → N OrderItem, N Review, N CartItem, N WishlistItem

### `product_variants` (Extension — beans only, 1:N)
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| product_id | FK → products.id | on_delete=CASCADE |
| roast_level | RoastLevel | nullable (French/Espresso = NULL) |
| weight | CoffeeWeight | required |
| price | Decimal(10,2) | required |
| stock_quantity | **Int** | default 0 — fix #2 |
| image | String | nullable |
| sku | String | unique |
| is_available | Boolean | default true |
| created_at / updated_at | DateTime | |

**Constraint (fix #4):** `UniqueConstraint` on `(product, weight, Coalesce(roast_level, Value("NONE")))` — see code snippet in section 4.

### `machine_details` (Extension — machines only, 1:1, shared PK)
| Column | Type | Notes |
|---|---|---|
| product_id | UUID PK + FK → products.id | on_delete=CASCADE — this is the PK, no separate id column (use `primary_key=True` on the OneToOneField) |
| brand | String | required |
| model | String | nullable |
| power_watts | Int | nullable |
| capacity_liters | Float | nullable |
| capacity_cups | Int | nullable |
| color | String | nullable |
| warranty_months | Int | default 12 |
| country_of_origin | String | nullable |
| additional_specs | JSON | nullable, flexible extra specs |
| created_at / updated_at | DateTime | |

### `orders`
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| order_number | String | unique, e.g. "ORD-2026-0001" |
| user_id | FK → users.id, nullable | on_delete=SET_NULL — null if guest |
| guest_name | String | required |
| guest_email | String | nullable |
| guest_phone | String | required |
| delivery_street / delivery_city | String | snapshot, required |
| delivery_state / delivery_notes | String | nullable |
| **saved_address_id** | **FK → addresses.id, nullable** | **on_delete=SET_NULL — real FK, fix #1** |
| subtotal / delivery_fee / discount / total | Decimal(10,2) | |
| status | OrderStatus | default PENDING |
| payment_status | PaymentStatus | default PENDING |
| payment_method | PaymentMethod | default CASH_ON_DELIVERY |
| customer_notes | String | nullable |
| admin_notes | String | nullable, internal only |
| created_at / updated_at | DateTime | |
| confirmed_at / delivered_at / cancelled_at | DateTime | nullable |

Relations: 1 Order → N OrderItem · 1 Order → N OrderStatusHistory · 1 Order → N Review (optional)

### `order_items`
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| order_id | FK → orders.id | on_delete=CASCADE |
| product_id | FK → products.id | **on_delete=PROTECT — fix #3** |
| variant_id | FK → product_variants.id, nullable | on_delete=SET_NULL |
| name / name_ar | String | snapshot at order time |
| weight | String | snapshot text |
| quantity | Int | required |
| unit_price / total_price | Decimal(10,2) | snapshot pricing |
| coffee_type / roast_level | String | snapshot text |
| notes | String | nullable |
| created_at | DateTime | |

### `order_status_history`
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| order_id | FK → orders.id | on_delete=CASCADE |
| status | OrderStatus | required |
| notes | String | nullable |
| changed_by | FK → users.id, nullable | |
| created_at | DateTime | |

### `reviews` (new)
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| product_id | FK → products.id | on_delete=CASCADE |
| user_id | FK → users.id | on_delete=CASCADE — reviews require an account |
| order_id | FK → orders.id, nullable | on_delete=SET_NULL — links to the order for a "Verified Purchase" badge |
| rating | Int | required, 1–5, enforce with a `CheckConstraint` |
| comment | Text | nullable |
| is_verified_purchase | Boolean | default false |
| created_at / updated_at | DateTime | |

Constraint: `UniqueConstraint(product, user)` — one review per user per product.

### `cart_items` (new)
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| user_id | FK → users.id | on_delete=CASCADE — cart persistence requires an account; guest checkout does not use this table |
| product_id | FK → products.id | on_delete=CASCADE |
| variant_id | FK → product_variants.id, nullable | on_delete=CASCADE |
| quantity | Int | required, default 1 |
| created_at / updated_at | DateTime | |

Constraint: `UniqueConstraint(user, product, variant)` — adding an already-present item should increment `quantity` in the view/service layer, not create a duplicate row.

### `wishlist_items` (new)
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| user_id | FK → users.id | on_delete=CASCADE |
| product_id | FK → products.id | on_delete=CASCADE |
| created_at | DateTime | |

Constraint: `UniqueConstraint(user, product)`.

### `settings`
| Column | Type | Notes |
|---|---|---|
| id | UUID PK | |
| key | String | unique, e.g. "delivery_fee" |
| value | String | required |
| type | String | default "string" |

Purpose: site-wide config (delivery fee, min order amount, store open/closed...) editable by admin without a code deploy.

---

## 6. Project Structure (apps-based)

```
coffee_tree/
├── manage.py
├── requirements.txt
├── .env
├── coffee_tree/
│   ├── settings/
│   │   ├── base.py
│   │   ├── development.py
│   │   └── production.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
├── apps/
│   ├── users/          # User, Address
│   ├── catalog/        # Category, Product, ProductVariant, MachineDetails
│   ├── orders/         # Order, OrderItem, OrderStatusHistory
│   ├── reviews/         # Review
│   ├── cart/            # CartItem
│   ├── wishlist/        # WishlistItem
│   ├── site_settings/  # Settings (key-value)
│   └── core/            # shared permissions, pagination, exceptions
└── tests/
    ├── test_catalog.py
    ├── test_orders.py
    ├── test_users.py
    ├── test_reviews.py
    └── test_cart.py
```

Each Django app maps 1:1 to a domain area. Keep `settings` renamed to `site_settings` as an app to avoid clashing with Django's own `settings` module.

---

## 7. Development Guidelines

- Use `ModelViewSet` + DRF Routers for standard CRUD (categories, products, variants, machine_details, reviews, cart_items, wishlist_items).
- Use custom `APIView` or `@action` methods for non-CRUD operations (e.g., order status transitions, guest checkout flow, "add to cart" incrementing quantity instead of duplicating rows).
- Every model needs a corresponding `Serializer`; keep serializers thin — put business logic (totals calculation, stock decrement, snapshot creation, coffee_category sync) in a `services.py` per app, not in views or serializers.
- Register every model in Django Admin with sensible `list_display`, `list_filter`, and `search_fields` — this Admin panel is the real internal tool for managing the store, so make it genuinely usable, not a bare default registration.
- Use `select_related` / `prefetch_related` wherever a serializer touches related objects (e.g., listing products with category + variants + review count) to avoid N+1 queries.
- Guest checkout must not require authentication; registered-user checkout should auto-fill from saved `Address` but still write a snapshot to `Order`.
- `cart_items` and `wishlist_items` are for authenticated users only — do not build guest-cart persistence in the database; that stays client-side until checkout.
- Order status changes must always create an `OrderStatusHistory` row — never update `Order.status` directly without logging the transition.
- Reviews can only be created by users who are authenticated; consider requiring `order_id` to set `is_verified_purchase=True` automatically when the user actually ordered that product.
- Use UUID primary keys everywhere, matching the schema above.
- Write tests per app under `tests/`, covering at least: catalog CRUD + permissions, order creation + status transitions, guest vs authenticated checkout, the partial unique constraint on `product_variants`, and the `PROTECT` behavior on `order_items.product`.

---

## 8. Your Task

Implement this project step by step, starting with:
1. Django project + apps scaffolding matching the structure above, bootstrapped with `pip` + `venv` (not uv, not poetry)
2. Models for all tables (with the Class Table Inheritance pattern for `catalog`, and all 6 critical fixes from section 4 applied exactly as described)
3. Migrations
4. Django Admin registration
5. Serializers + ViewSets + URLs for each app
6. JWT auth setup
7. drf-spectacular for API docs

Ask before deviating from any decision documented above.

## 9. Reference: Project Bootstrap Commands (pip + venv)

```bash
# 1) Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # Linux/macOS
venv\Scripts\activate           # Windows

# 2) Install dependencies
pip install django djangorestframework djangorestframework-simplejwt drf-spectacular psycopg2-binary python-dotenv

# 3) Freeze dependencies for the team/deployment
pip freeze > requirements.txt

# 4) Create the Django project in the current directory
django-admin startproject coffee_tree .

# 5) Create each app inside apps/
python manage.py startapp users apps/users
python manage.py startapp catalog apps/catalog
python manage.py startapp orders apps/orders
python manage.py startapp reviews apps/reviews
python manage.py startapp cart apps/cart
python manage.py startapp wishlist apps/wishlist
python manage.py startapp site_settings apps/site_settings

# 6) Run migrations and start the dev server
python manage.py migrate
python manage.py runserver
```

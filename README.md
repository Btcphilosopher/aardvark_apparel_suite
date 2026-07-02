# Aardvark Apparel Suite

A production-grade Enterprise Resource Planning / Product Lifecycle Management platform for the fashion and apparel industry — from design through manufacturing, warehousing, sales, procurement, and shipping.

Built in Python 3.12+, with a PySide6 desktop client, a FastAPI REST API, and a PostgreSQL-ready SQLAlchemy data layer (SQLite out of the box for zero-setup local use).

## Modules

| Module | What it does |
|---|---|
| **Design Studio** | Designs, full version history, artwork layers (SVG/AI/PDF/EPS/DXF), Pantone-referenced colour palettes, submit → review → approve/reject workflow |
| **Mock-up Studio** | Places artwork onto garment templates (tee, hoodie, sweatshirt, jacket, polo, hat, tote, sportswear), front/back/sleeve views, colour swap, rendered PNG previews |
| **Print Production** | Print-ready PDFs, cutting SVGs, high-res PNGs for screen print, DTG, embroidery, heat transfer, vinyl, sublimation |
| **Product Catalogue** | SKUs, variant matrix generation (colour × size), pricing & margin |
| **Inventory** | Raw materials → blanks → printed → finished stock, immutable stock-movement ledger, batch tracking, low-stock alerts |
| **Procurement** | Suppliers, purchase orders, delivery receipt, automatic reorder-PO generation |
| **Manufacturing** | Production job queue, machine/staff assignment, QC, Design → Approval → Production → QC → Warehouse workflow |
| **Warehouse** | Locations, pick lists, packing slips, dispatch, returns |
| **Shipping** | Royal Mail / DHL / UPS / FedEx / DPD labels, tracking, dispatch confirmation |
| **Sales** | Quotes, retail/wholesale/online orders, invoices, payments (card, bank transfer, **Bitcoin Lightning**, on-chain BTC, cash) |
| **Customers** | Contacts, addresses, wholesale accounts, loyalty points |
| **Reporting & Analytics** | Daily sales, monthly revenue, margins, stock levels, production efficiency, supplier performance, inventory turnover — exportable as PDF/Excel/CSV |
| **AI Design Assistant** | Colour-theory suggestions, layout recommendations, print-quality checks, cost estimation, stock forecasting, reorder suggestions, sales-trend analysis — a deterministic, explainable heuristics engine (see [Technical Docs](TECHNICAL_DOCS.md#ai-design-assistant)) |

## Quick start

```bash
pip install -r requirements.txt
python -m scripts.seed_sample_data     # optional: sample data + full workflow demo
python -m aardvark.desktop.app         # desktop app
# or
uvicorn aardvark.api.main:app --reload --port 8420   # REST API + interactive docs at /docs
```

See [INSTALL.md](INSTALL.md) for full setup (including PostgreSQL) and [USER_MANUAL.md](USER_MANUAL.md) for how to use each module. [TECHNICAL_DOCS.md](TECHNICAL_DOCS.md) covers architecture, data model, and extension points.

## Architecture

```
aardvark/
├── config.py              # Settings (env-driven; SQLite by default, Postgres in one line)
├── database/
│   ├── base.py             # Declarative base + UUID/timestamp mixins
│   ├── session.py          # Engine, session factory, get_db() / session_scope()
│   └── models/              # 36 SQLAlchemy ORM models across every module
├── services/                # Business logic — one service per module, framework-agnostic
├── api/                     # FastAPI app + routers (thin — delegates to services/)
├── desktop/                 # PySide6 app — Anglo-Futurist dark theme, one page per module
├── generators/               # PDF/SVG/barcode/QR/report export
└── utils/
scripts/
├── seed_sample_data.py      # Realistic sample data + full order-lifecycle smoke test
migrations/                  # Alembic — versioned schema migrations for Postgres
tests/                       # pytest — 26 tests across every service module
```

The **service layer is the single source of business logic**. Both the REST API and the desktop app call the exact same service functions — nothing is duplicated between them, so a rule enforced in one is enforced everywhere (e.g. "you cannot start production on a design that isn't approved" lives in `ManufacturingService.create_job`, not in a router or a button handler).

## Design language

Anglo-Futurist dark theme throughout: near-black (`#0A0A0C`) backgrounds, sovereign gold (`#C9A84C`) and electric cyan (`#00E5FF`) accents, Bebas Neue display type over DM Mono body/data type. Applied consistently across the desktop app and every generated PDF (print-ready files, shipping labels, reports).

## Status

This is a complete, runnable reference implementation: every module has real business logic (not stubs), a working desktop UI, a working REST API, and passes an end-to-end order-lifecycle test (design → approval → mock-up → product → inventory → PO → manufacturing → QC → sales → invoice → payment → pick/pack/dispatch → shipping → reporting). See [TECHNICAL_DOCS.md](TECHNICAL_DOCS.md#known-limitations--next-steps) for what a production rollout would still need to add (auth/RBAC enforcement, live carrier APIs, real Adobe-format artwork import, etc).

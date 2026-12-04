# DATABASE_SCHEMA.md — PayaGostar Market MVP

**Platform**: PayaGostar Market (پایاگستر مارکت)  
**Company**: پایاگستر آریا هوشمند  
**Document Date**: 2026-12-03  
**Status**: DRAFT — Pending human review and approval  
**Predecessor**: ARCHITECTURE.md

---

## Executive Summary

This document defines the database schema for **PayaGostar Market**, a quotation-based construction materials marketplace. The schema supports:

- Product catalog with Persian RTL metadata
- Daily price ingestion from multiple sources with confidence scoring
- Quotation (RFQ) workflow without payment processing
- Supplier management and partnership tracking
- Audit trails for all price changes
- Compatibility with PostgreSQL/Tiger Cloud free tier

---

## 1. Schema Design Principles

| Principle | Application |
|-----------|-------------|
| **Minimal Normalization** | Avoid over-normalization; denormalize where query performance matters |
| **Immutable Price History** | Every price observation is stored; never updated, only appended |
| **Soft Deletes** | All entities support `deleted_at` instead of hard deletes |
| **JSONB Flexibility** | Use JSONB for semi-structured data (specs, attributes, audit trails) |
| **Timezone Awareness** | All timestamps stored in UTC; display converted to Asia/Tehran |
| **Persian First** | Primary text fields use `fa` locale; secondary English fields optional |

---

## 2. Entity Relationship Diagram

```
┌──────────────┐     ┌─────────────────┐     ┌──────────────┐
│   Category   │────▶│    Product      │◀────│  Supplier    │
└──────────────┘     └────────┬────────┘     └──────────────┘
                              │
                     ┌────────┼────────┐
                     │        │        │
              ┌──────┴──┐ ┌──┴──────┐ ┌┴──────────┐
              │SpecItem │ │PriceObsev│ │  RFQ      │
              └─────────┘ └─────┬────┘ └────┬──────┘
                                 │          │
                            ┌────┴────┐  ┌──┴─────────┐
                            │Source    │  │  RFQItem    │
                            │Mapping   │  │             │
                            └─────────┘  └─────┬───────┘
                                                 │
                                          ┌──────┴──────┐
                                          │   User      │
                                          └─────────────┘

┌─────────────────────────────────────────────────────┐
│              IngestionRun (audit trail)              │
│  ├─ SourceResult (per-source status)                │
│  └─ ErrorLog (ingestion failures)                   │
└─────────────────────────────────────────────────────┘
```

---

## 3. Table Definitions

### 3.1 core.categories

Product categorization tree (single parent per category for simplicity).

```sql
CREATE TABLE core.categories (
    id            SERIAL PRIMARY KEY,
    name_fa       VARCHAR(100) NOT NULL,           -- "فولاد", "سیمان", "آهن‌آلات"
    name_en       VARCHAR(100),                    -- Optional English name
    slug          VARCHAR(100) UNIQUE NOT NULL,    -- URL-friendly identifier
    parent_id     INT REFERENCES core.categories(id) ON DELETE SET NULL,
    description_fa TEXT,
    sort_order    INT DEFAULT 0,
    is_active     BOOLEAN DEFAULT TRUE,
    created_at    TIMESTAMPTZ DEFAULT NOW(),
    updated_at    TIMESTAMPTZ DEFAULT NOW(),
    deleted_at    TIMESTAMPTZ
);

-- Indexes
CREATE INDEX idx_categories_parent ON core.categories(parent_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_categories_slug ON core.categories(slug) WHERE deleted_at IS NULL;
```

### 3.2 core.suppliers

External price sources and their partnership status.

```sql
CREATE TABLE core.suppliers (
    id                  SERIAL PRIMARY KEY,
    name_fa             VARCHAR(150) NOT NULL,
    name_en             VARCHAR(150),
    domain              VARCHAR(255) UNIQUE NOT NULL,  -- e.g., "ahanonline.com"
    contact_phone       VARCHAR(20),
    contact_email       VARCHAR(255),
    partnership_status  VARCHAR(20) DEFAULT 'none' CHECK (partnership_status IN (
        'none', 'contacted', 'negotiating', 'active', 'blocked'
    )),
    ingestion_method    VARCHAR(20) DEFAULT 'manual' CHECK (ingestion_method IN (
        'api', 'scrape', 'csv', 'manual', 'hybrid'
    )),
    last_contact_date   DATE,
    notes               TEXT,
    is_active           BOOLEAN DEFAULT TRUE,
    created_at          TIMESTAMPTZ DEFAULT NOW(),
    updated_at          TIMESTAMPTZ DEFAULT NOW(),
    deleted_at          TIMESTAMPTZ
);

-- Seed data
INSERT INTO core.suppliers (name_fa, domain, partnership_status, ingestion_method)
VALUES
    ('آهن آنلاین', 'ahanonline.com', 'none', 'scrape'),
    ('پیشتاز مصالحه', 'pishtazmasaleh.com', 'none', 'manual'),
    ('هایپرساز', 'hypersaz.com', 'none', 'scrape');
```

### 3.3 core.products

Main product catalog.

```sql
CREATE TABLE core.products (
    id                  SERIAL PRIMARY KEY,
    sku                 VARCHAR(50) UNIQUE,             -- Internal SKU
    name_fa             VARCHAR(255) NOT NULL,
    name_en             VARCHAR(255),
    brand               VARCHAR(100),
    category_id         INT REFERENCES core.categories(id) ON DELETE SET NULL,
    specifications      JSONB,                          -- Key-value specs: {"grade": "SD400", "diameter_mm": "12"}
    unit_type           VARCHAR(20) DEFAULT 'ton' CHECK (unit_type IN (
        'ton', 'kg', 'piece', 'meter', 'bag', 'sheet'
    )),
    description_fa      TEXT,
    search_vector       tsvector GENERATED ALWAYS AS (
        to_tsvector('persian', COALESCE(name_fa, '') || ' ' || COALESCE(brand, ''))
    ) STORED,
    lowest_price_rial   BIGINT,                         -- Denormalized for fast queries
    lowest_price_source_id INT REFERENCES core.suppliers(id),
    lowest_price_updated_at TIMESTAMPTZ,
    is_featured         BOOLEAN DEFAULT FALSE,
    is_active           BOOLEAN DEFAULT TRUE,
    created_at          TIMESTAMPTZ DEFAULT NOW(),
    updated_at          TIMESTAMPTZ DEFAULT NOW(),
    deleted_at          TIMESTAMPTZ
);

-- Indexes
CREATE INDEX idx_products_category ON core.products(category_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_products_search ON core.products USING GIN(search_vector) WHERE deleted_at IS NULL;
CREATE INDEX idx_products_sku ON core.products(sku) WHERE deleted_at IS NULL;
CREATE INDEX idx_products_lowest_price ON core.products(lowest_price_rial) WHERE deleted_at IS NULL;
```

### 3.4 core.price_observations

Immutable record of every price fetched from any source. This table grows continuously.

```sql
CREATE TABLE core.price_observations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id          INT NOT NULL REFERENCES core.products(id) ON DELETE CASCADE,
    supplier_id         INT NOT NULL REFERENCES core.suppliers(id),
    source_product_id   VARCHAR(100),                   -- External SKU/ID
    price_rial          BIGINT NOT NULL,
    unit                VARCHAR(20) NOT NULL,           -- Should match product.unit_type
    currency            VARCHAR(3) DEFAULT 'IRR',
    confidence_score    FLOAT NOT NULL CHECK (confidence_score >= 0 AND confidence_score <= 1),
    match_method        VARCHAR(50) DEFAULT 'unknown',  -- 'sku_exact', 'fuzzy_name', 'manual_mapping'
    raw_html_hash       CHAR(64),                       -- SHA-256 of scraped HTML for deduplication
    ingestion_run_id    UUID REFERENCES core.ingestion_runs(id),
    observed_at         TIMESTAMPTZ NOT NULL,
    created_at          TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes (critical for performance on time-range queries)
CREATE INDEX idx_price_observations_product ON core.price_observations(product_id);
CREATE INDEX idx_price_observations_supplier ON core.price_observations(supplier_id);
CREATE INDEX idx_price_observations_observed_at ON core.price_observations(observed_at DESC);
CREATE INDEX idx_price_observations_run ON core.price_observations(ingestion_run_id);

-- Partial index for latest price per product-supplier pair
CREATE UNIQUE INDEX idx_latest_price_per_source
    ON core.price_observations(product_id, supplier_id)
    WHERE observed_at = (
        SELECT MAX(observed_at)
        FROM core.price_observations p2
        WHERE p2.product_id = core.price_observations.product_id
          AND p2.supplier_id = core.price_observations.supplier_id
    );
```

### 3.5 core.ingestion_runs

Tracks each daily ingestion cycle for auditability.

```sql
CREATE TABLE core.ingestion_runs (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    scheduled_for       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    started_at          TIMESTAMPTZ,
    completed_at        TIMESTAMPTZ,
    status              VARCHAR(20) NOT NULL DEFAULT 'pending' CHECK (status IN (
        'pending', 'running', 'completed', 'partial', 'failed'
    )),
    total_sources       INT DEFAULT 0,
    successful_sources  INT DEFAULT 0,
    failed_sources      INT DEFAULT 0,
    total_observations  INT DEFAULT 0,
    error_log           JSONB,                          -- Per-source error details
    metadata            JSONB,                          -- Additional context
    created_at          TIMESTAMPTZ DEFAULT NOW()
);

-- Index
CREATE INDEX idx_ingestion_runs_scheduled ON core.ingestion_runs(scheduled_for DESC);
CREATE INDEX idx_ingestion_runs_status ON core.ingestion_runs(status) WHERE status != 'completed';
```

### 3.6 core.ingestion_source_results

Per-source results within each ingestion run.

```sql
CREATE TABLE core.ingestion_source_results (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    ingestion_run_id    UUID NOT NULL REFERENCES core.ingestion_runs(id) ON DELETE CASCADE,
    supplier_id         INT NOT NULL REFERENCES core.suppliers(id),
    status              VARCHAR(20) NOT NULL CHECK (status IN (
        'success', 'partial', 'failed', 'skipped'
    )),
    observations_fetched INT DEFAULT 0,
    observations_matched INT DEFAULT 0,
    observations_failed INT DEFAULT 0,
    duration_seconds    FLOAT,
    error_message       TEXT,
    created_at          TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_source_results_run ON core.ingestion_source_results(ingestion_run_id);
```

### 3.7 core.product_source_mappings

Explicit mapping rules when auto-matching fails or needs override.

```sql
CREATE TABLE core.product_source_mappings (
    id                  SERIAL PRIMARY KEY,
    product_id          INT NOT NULL REFERENCES core.products(id) ON DELETE CASCADE,
    supplier_id         INT NOT NULL REFERENCES core.suppliers(id),
    source_product_id   VARCHAR(100) NOT NULL,          -- External SKU
    source_url          VARCHAR(500),
    manual_confidence   FLOAT CHECK (manual_confidence >= 0 AND manual_confidence <= 1),
    is_manual_override  BOOLEAN DEFAULT FALSE,
    created_by          INT REFERENCES auth.users(id),
    created_at          TIMESTAMPTZ DEFAULT NOW(),
    updated_at          TIMESTAMPTZ DEFAULT NOW()
);

CREATE UNIQUE INDEX idx_mapping_unique ON core.product_source_mappings(product_id, supplier_id)
    WHERE is_manual_override = TRUE;
```

### 3.8 core.rfq_statuses

Lookup table for RFQ lifecycle states.

```sql
CREATE TABLE core.rfq_statuses (
    id              SERIAL PRIMARY KEY,
    code            VARCHAR(50) UNIQUE NOT NULL,
    label_fa        VARCHAR(100) NOT NULL,
    label_en        VARCHAR(100),
    is_final        BOOLEAN DEFAULT FALSE
);

-- Seed
INSERT INTO core.rfq_statuses (code, label_fa, label_en, is_final) VALUES
    ('draft', 'پیش‌نویس', 'Draft', FALSE),
    ('submitted', 'ارسال شده', 'Submitted', FALSE),
    ('in_review', 'در بررسی', 'In Review', FALSE),
    ('quoted', 'استعلام ارسال شد', 'Quoted Sent', FALSE),
    ('accepted', 'پذیرفته شده', 'Accepted', TRUE),
    ('rejected', 'رد شده', 'Rejected', TRUE),
    ('expired', 'منقضی', 'Expired', TRUE);
```

### 3.9 core.rfq_s

Customer quotation requests.

```sql
CREATE TABLE core.rfqs (
    id                  SERIAL PRIMARY KEY,
    user_id             INT NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
    status_id           INT NOT NULL REFERENCES core.rfq_statuses(id) DEFAULT 1,
    subject_fa          VARCHAR(255),
    message_fa          TEXT,
    estimated_quantity_unit VARCHAR(20),
    urgency_level       VARCHAR(20) DEFAULT 'normal' CHECK (urgency_level IN (
        'low', 'normal', 'high', 'urgent'
    )),
    valid_until         DATE,
    internal_notes      TEXT,
    responded_at        TIMESTAMPTZ,
    created_at          TIMESTAMPTZ DEFAULT NOW(),
    updated_at          TIMESTAMPTZ DEFAULT NOW(),
    deleted_at          TIMESTAMPTZ
);

CREATE INDEX idx_rfqs_user ON core.rfqs(user_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_rfqs_status ON core.rfqs(status_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_rfqs_created ON core.rfqs(created_at DESC) WHERE deleted_at IS NULL;
```

### 3.10 core.rfq_items

Line items within an RFQ.

```sql
CREATE TABLE core.rfq_items (
    id                  SERIAL PRIMARY KEY,
    rfq_id              INT NOT NULL REFERENCES core.rfqs(id) ON DELETE CASCADE,
    product_id          INT REFERENCES core.products(id) ON DELETE SET NULL,
    product_name_fa     VARCHAR(255) NOT NULL,          -- Snapshot at creation
    requested_quantity  NUMERIC(15, 3) NOT NULL,
    unit                VARCHAR(20),
    notes_fa            TEXT,
    quoted_price_rial   BIGINT,
    quoted_supplier_id  INT REFERENCES core.suppliers(id),
    quoted_at           TIMESTAMPTZ,
    created_at          TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_rfq_items_rfq ON core.rfq_items(rfq_id);
```

### 3.11 auth.users

User accounts (extends public schema if using Supabase-style auth, otherwise standalone).

```sql
CREATE TABLE auth.users (
    id                  SERIAL PRIMARY KEY,
    email               VARCHAR(255) UNIQUE,
    phone               VARCHAR(20) UNIQUE,
    password_hash       VARCHAR(255),
    role                VARCHAR(20) DEFAULT 'customer' CHECK (role IN (
        'customer', 'supplier', 'admin'
    )),
    is_verified         BOOLEAN DEFAULT FALSE,
    first_name_fa       VARCHAR(100),
    last_name_fa        VARCHAR(100),
    company_name_fa     VARCHAR(255),
    national_code       VARCHAR(20),                    -- Encrypted
    address_json        JSONB,
    preferences_json    JSONB DEFAULT '{"language": "fa", "currency": "IRR"}',
    last_login_at       TIMESTAMPTZ,
    created_at          TIMESTAMPTZ DEFAULT NOW(),
    updated_at          TIMESTAMPTZ DEFAULT NOW(),
    deleted_at          TIMESTAMPTZ
);

-- Index for phone login (common in Iran)
CREATE INDEX idx_users_phone ON auth.users(phone) WHERE deleted_at IS NULL;
CREATE INDEX idx_users_email ON auth.users(email) WHERE deleted_at IS NULL;
```

### 3.12 audit.price_change_log

Immutable audit log for price modifications (especially manual overrides).

```sql
CREATE TABLE audit.price_change_log (
    id                  BIGSERIAL PRIMARY KEY,
    product_id          INT NOT NULL REFERENCES core.products(id),
    changed_by          INT REFERENCES auth.users(id),
    change_type         VARCHAR(20) NOT NULL CHECK (change_type IN (
        'auto_ingestion', 'manual_override', 'system_correction'
    )),
    old_price_rial      BIGINT,
    new_price_rial      BIGINT,
    reason_fa           TEXT,
    metadata            JSONB,
    created_at          TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_price_change_product ON audit.price_change_log(product_id);
CREATE INDEX idx_price_change_created ON audit.price_change_log(created_at DESC);
```

---

## 4. Views

### 4.1 v_product_current_prices

Fast lookup of current best price per product.

```sql
CREATE OR REPLACE VIEW core.v_product_current_prices AS
SELECT DISTINCT ON (p.id)
    p.id AS product_id,
    p.sku,
    p.name_fa,
    p.brand,
    p.unit_type,
    po.price_rial,
    po.supplier_id,
    s.name_fa AS supplier_name_fa,
    po.observed_at,
    po.confidence_score,
    po.match_method
FROM core.products p
JOIN core.price_observations po ON po.product_id = p.id
JOIN core.suppliers s ON s.id = po.supplier_id
WHERE p.deleted_at IS NULL
  AND po.observed_at = (
      SELECT MAX(observed_at)
      FROM core.price_observations p2
      WHERE p2.product_id = p.id
        AND p2.deleted_at IS NULL
  )
ORDER BY p.id, po.confidence_score DESC;
```

### 4.2 v_daily_price_summary

Daily aggregation for dashboard.

```sql
CREATE OR REPLACE VIEW core.v_daily_price_summary AS
SELECT
    DATE(observed_at) AS price_date,
    p.id AS product_id,
    p.name_fa,
    MIN(po.price_rial) AS min_price,
    MAX(po.price_rial) AS max_price,
    COUNT(DISTINCT po.supplier_id) AS source_count,
    AVG(po.confidence_score) AS avg_confidence
FROM core.products p
JOIN core.price_observations po ON po.product_id = p.id
WHERE p.deleted_at IS NULL
GROUP BY DATE(observed_at), p.id, p.name_fa;
```

---

## 5. Migration Strategy

Use **Alembic** for migrations with the following conventions:

```
migrations/
├── versions/
│   ├── 001_init.sql              -- Base schema
│   ├── 002_add_rfq_tables.sql
│   ├── 003_add_audit_log.sql
│   └── ...
├── env.py
└── script.py.mako
```

**Migration 001** includes:
- Schema creation (`core`, `auth`, `audit`)
- All tables listed above
- Seed data for suppliers and RFQ statuses
- Indexes

---

## 6. Data Retention Policy

| Table | Retention | Notes |
|-------|-----------|-------|
| `price_observations` | Indefinite | Immutable historical record |
| `ingestion_runs` | 2 years | Rotate older runs to archive |
| `rfqs` | 3 years | Legal compliance |
| `users` | Account closure + 1 year | Right to erasure after 1 year |
| `price_change_log` | Indefinite | Audit requirement |

Implement partitioning on `price_observations` by month once table exceeds 10M rows.

---

## 7. Next Steps

1. ✅ Schema designed for PostgreSQL
2. ⏳ Create Alembic migration files
3. ⏳ Populate seed data (suppliers, categories)
4. ⏳ Review with legal counsel for data retention requirements
5. ⏳ Proceed to MVP_SPECIFICATION.md

---

**Document Status**: DRAFT — Pending human review and approval  
**Next Document**: MVP_SPECIFICATION.md (depends on schema finalization)

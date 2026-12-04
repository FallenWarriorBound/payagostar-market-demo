# ARCHITECTURE.md — PayaGostar Market MVP

**Platform**: PayaGostar Market (پایاگستر مارکت)  
**Company**: پایاگستر آریا هوشمند  
**Document Date**: 2026-12-03  
**Status**: DRAFT — Pending human review and approval  
**Predecessor**: PRICE_SOURCE_AUDIT.md

---

## Executive Summary

This document defines the system architecture for **PayaGostar Market**, a quotation-based construction materials e-commerce platform targeting the Iranian market. The architecture prioritizes:

- **Zero-cost initial deployment** (free-tier cloud services only)
- **Persian RTL-first** user interface
- **Quotation-based model** (no direct payment processing in MVP)
- **Daily 09:00 Asia/Tehran price ingestion** from three verified sources
- **Graceful degradation** when automated ingestion fails

---

## 1. System Overview

### 1.1 Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          CLIENT LAYER                                   │
│                                                                         │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐              │
│  │   Web App    │    │  Admin Panel │    │  Supplier    │              │
│  │  (RTL/Persian)│   │  (RTL/Persian)│   │  Portal      │              │
│  └──────┬───────┘    └──────┬───────┘    └──────┬───────┘              │
│         │                   │                    │                      │
│         └───────────────────┼────────────────────┘                      │
│                             │                                           │
└─────────────────────────────┼───────────────────────────────────────────┘
                              │
┌─────────────────────────────┼───────────────────────────────────────────┐
│                         API GATEWAY                                     │
│                     (FastAPI / LiteRPC)                                 │
│                                                                         │
│  ┌──────────────────┴───────────────────────────────────────────────┐   │
│  │                        CORE SERVICES                              │   │
│  │                                                                  │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌────────┐ │   │
│  │  │  Product    │  │  Price      │  │  Supplier   │  │  User  │ │   │
│  │  │  Service    │  │  Service    │  │  Service    │  │Service │ │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └────────┘ │   │
│  │                                                                  │   │
│  └──────────────────┬───────────────────────────────────────────────┘   │
│                     │                                                   │
│  ┌──────────────────┴───────────────────────────────────────────────┐   │
│  │                     BACKGROUND SERVICES                           │   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐     │   │
│  │  │              PRICE INGESTION PIPELINE                    │     │   │
│  │  │                                                          │     │   │
│  │  │  ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐  │     │   │
│  │  │  │ Scheduler│──▶│ Adapter │──▶│ Matcher │──▶│ Validator│  │     │   │
│  │  │  │ (cron)  │   │ (per    │   │ (fuzzy  │   │ (quality │  │     │   │
│  │  │  │ 09:00   │   │  source)│   │ match)  │   │ gates)  │  │     │   │
│  │  │  └─────────┘   └─────────┘   └─────────┘   └─────────┘  │     │   │
│  │  └─────────────────────────────────────────────────────────┘     │   │
│  │                                                                  │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────┼───────────────────────────────────────────┐
│                         DATA LAYER                                      │
│                                                                         │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐     │
│  │   PostgreSQL    │    │    Redis        │    │   Blob Storage  │     │
│  │   (Tiger Cloud  │    │    (Cache +     │    │   (Price CSV    │     │
│  │    Free Tier)   │    │     Sessions)   │    │    Exports)     │     │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────┼───────────────────────────────────────────┐
│                     EXTERNAL INTEGRATIONS                               │
│                                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                  │
│  │  Ahanonline  │  │Pishtaz       │  │  Hypersaz    │                  │
│  │  (scraping)  │  │Masaleh       │  │  (scraping)  │                  │
│  │              │  │(partnership) │  │              │                  │
│  └──────────────┘  └──────────────┘  └──────────────┘                  │
│                                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                  │
│  │  Telegram    │  │  Email/SMTP  │  │  Browser     │                  │
│  │  Bot         │  │  (Alerts)    │  │  (Playwright)│                  │
│  └──────────────┘  └──────────────┘  └──────────────┘                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Design Principles

| Principle | Application |
|-----------|-------------|
| **Free-First** | All infrastructure must run on free tiers (Tiger Cloud dev DB, Vercel/Railway free, GitHub Actions cron) |
| **RTL-First** | Persian language as primary; all UI components support right-to-left natively |
| **Graceful Degradation** | If automated ingestion fails, manual fallback preserves data freshness |
| **Quotation Model** | No payment gateway integration in MVP; RFQ (Request for Quote) workflow only |
| **Auditability** | Every price observation is traceable to source, timestamp, and confidence score |
| **Modular Adapters** | Each price source has an isolated adapter; failures don't cascade |

---

## 2. Component Architecture

### 2.1 Frontend Layer

| Component | Technology | Responsibility |
|-----------|------------|----------------|
| **Customer Portal** | React + Vite + Tailwind CSS | Browsing products, submitting RFQs, tracking quotations |
| **Admin Dashboard** | React + shadcn/ui + TanStack Table | Price management, supplier coordination, audit logs |
| **Supplier Portal** (Phase 2) | Same as Admin | Direct price upload by partners |

**Key UI Requirements:**
- `dir="rtl"` on `<html>` element
- Persian numeral support (۰۱۲۳۴۵۶۷۸۹)
- Jalaali calendar display (jalaali-js or similar)
- Currency display in Tomans (divide Rial by 10) with option to show Rials

### 2.2 Backend Services

#### 2.2.1 Core Services (Monolith, Phase 1)

All backend logic starts as a single FastAPI application for simplicity:

```python
# app/
├── api/
│   ├── v1/
│   │   ├── endpoints/
│   │   │   ├── products.py      # Product catalog CRUD
│   │   │   ├── prices.py        # Price queries, historical trends
│   │   │   ├── suppliers.py     # Supplier management
│   │   │   ├── rfq.py           # Request for Quote workflow
│   │   │   ├── users.py         # Authentication & profiles
│   │   │   └── admin.py         # Admin operations
│   │   └── router.py
│   └── deps.py                  # Dependency injection
├── core/
│   ├── config.py                # Settings (env vars)
│   ├── security.py              # Auth utilities
│   └── events.py                # Event bus (if needed)
├── db/
│   ├── session.py               # Database connection
│   └── models.py                # SQLAlchemy ORM models
├── services/
│   ├── product_service.py
│   ├── price_service.py
│   ├── supplier_service.py
│   └── rfq_service.py
├── adapters/                    # Price source adapters
│   ├── base.py                  # Abstract PriceSourceAdapter
│   ├── ahanonline_adapter.py
│   ├── pishtazmasaleh_adapter.py
│   └── hypersaz_adapter.py
└── tasks/
    ├── scheduler.py             # APScheduler or Celery Beat
    └── ingestion_job.py         # Orchestration logic
```

#### 2.2.2 Background Job Pipeline

```
┌─────────────────────────────────────────────────────────────────┐
│                    DAILY INGESTION WORKFLOW                      │
│                                                                 │
│  08:30 ──▶ Health Checks                                        │
│            ├─ Source reachability test                          │
│            ├─ Session/token validity check                      │
│            └─ Database connectivity                             │
│                                                                 │
│  09:00 ──▶ Fetch Prices (Parallel per Source)                   │
│            ├─ AhanOnlineAdapter.fetch() ──▶ Playwright scrape   │
│            ├─ PishtazMasalehAdapter.fetch() ──▶ Manual entry    │
│            │                        OR ──▶ Partnership CSV      │
│            └─ HypersazAdapter.fetch() ──▶ Playwright + auth     │
│                                                                 │
│  09:15 ──▶ Match & Store                                       │
│            ├─ Fuzzy match source SKUs → PayaGostar SKUs        │
│            ├─ Calculate confidence scores                       │
│            └─ Write PriceObservation records                    │
│                                                                 │
│  09:30 ──▶ Validate & Report                                   │
│            ├─ Quality gate checks (completeness, freshness)     │
│            ├─ Alert on anomalies (>50% price variance)          │
│            ├─ Update product price_cache table                  │
│            └─ Send summary via Telegram bot                     │
│                                                                 │
│  09:35 ──▶ Audit Log                                          │
│            └─ Record ingestion run metadata for traceability    │
└─────────────────────────────────────────────────────────────────┘
```

### 2.3 Price Ingestion Adapters

Each adapter implements the `PriceSourceAdapter` abstract class:

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass
from enum import Enum

class SourceHealth(str, Enum):
    HEALTHY = "healthy"
    DEGRADED = "degraded"
    DOWN = "down"
    UNREACHABLE = "unreachable"

@dataclass
class HealthStatus:
    status: SourceHealth
    message: str
    last_check: datetime

@dataclass
class PriceObservation:
    source_id: str
    source_product_id: str
    observed_at: datetime
    price_rial: int
    unit: str  # "ton", "kg", "piece", "meter"
    currency: str  # "IRR"
    confidence: float
    match_method: str  # "sku_exact", "fuzzy_name", "manual_mapping"
    raw_html_hash: str
    ingestion_run_id: str

class PriceSourceAdapter(ABC):
    @abstractmethod
    async def fetch_prices(self, date: jdatetime.date) -> list[PriceObservation]
    
    @abstractmethod
    async def health_check(self) -> HealthStatus
    
    @abstractmethod
    def get_confidence(self, product_match) -> float
    
    def supports_auto_ingestion(self) -> bool:
        """Returns False for sources requiring manual intervention"""
        return True
```

**Adapter Implementations:**

| Adapter | Implementation | Status | Notes |
|---------|---------------|--------|-------|
| `AhanOnlineAdapter` | Playwright scraper | ⚠️ PARTIAL | Unauthenticated scraping; may hit rate limits |
| `PishtazMasalehAdapter` | Manual input form + partnership CSV | 🟢 MANUAL | Partnerships required for automation |
| `HypersazAdapter` | Playwright + credential auth | ⚠️ PARTIAL | Requires dedicated scraper account |

### 2.4 Data Models (High-Level)

See [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) for complete schema. Key entities:

```
Product (category, name_fa, name_en, specs_json)
├── PriceObservation (source_id, price_rial, unit, confidence)
├── Supplier (name, contact_info, partnership_status)
└── RFQ (customer_id, status, items[], quoted_price_total)

User (role: customer/supplier/admin)
├── Profile (company_name, national_code, address)
├── Address (shipping/billing)
└── Message (RFQ correspondence)

IngestionRun (date, status, source_results[], error_log)
```

---

## 3. Deployment Topology

### 3.1 Free-Tier Strategy

| Component | Provider | Free Tier | Notes |
|-----------|----------|-----------|-------|
| **Backend API** | Railway.app / Fly.io | $5/mo credit | Minimal usage expected |
| **Frontend** | Vercel / Netlify | Unlimited | Static SSR build |
| **Database** | Tiger Cloud (TimescaleDB) | DEV free tier | PostgreSQL-compatible |
| **Cache/Sessions** | Upstash Redis | 10K ops/day | Sufficient for MVP |
| **Job Scheduler** | GitHub Actions cron | Free | Runs daily at 09:00 Iran time |
| **File Storage** | Backblaze B2 / RabbitCSS | $5 free credits | For price exports |
| **Monitoring** | UptimeRobot | 50 monitors free | Alert on ingestion failure |

### 3.2 Infrastructure as Code (Optional Phase 2)

```yaml
# docker-compose.yml (local development)
version: '3.8'
services:
  db:
    image: postgres:15
    environment:
      POSTGRES_DB: payagostar
      POSTGRES_USER: dev
      POSTGRES_PASSWORD: dev
  
  redis:
    image: redis:7-alpine
  
  api:
    build: .
    ports:
      - "8000:8000"
    depends_on:
      - db
      - redis
  
  worker:
    build: .
    command: celery -A tasks worker --loglevel=info
    depends_on:
      - db
      - redis
```

### 3.3 Production Architecture

```
                    ┌─────────────┐
                    │   Cloudflare │
                    │   (DNS+CDN) │
                    └──────┬──────┘
                           │
                    ┌──────┴──────┐
                    │  Vercel /   │
                    │  Frontend   │
                    └──────┬──────┘
                           │
                    ┌──────┴──────┐
                    │  Railway /  │
                    │  Backend    │
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
        ┌─────┴─────┐ ┌───┴────┐ ┌────┴─────┐
        │ Tiger DB  │ │Redis   │ │Backblaze │
        │ (Postgres)│ │(Cache) │ │  (B2)    │
        └───────────┘ └────────┘ └──────────┘
```

---

## 4. Technology Stack

### 4.1 Frontend

| Layer | Technology | Version | Purpose |
|-------|------------|---------|---------|
| Framework | React | 18.x | UI library |
| Build Tool | Vite | 5.x | Fast HMR + bundling |
| Styling | Tailwind CSS | 3.x | Utility-first CSS |
| Components | shadcn/ui | Latest | Accessible, RTL-compatible primitives |
| State | TanStack Query + Zustand | - | Server state + client state |
| Forms | React Hook Form + Zod | - | Validation |
| Calendar | jalaali-js | - | Persian date conversion |
| i18n | react-intl (fa locale) | - | Internationalization |
| Charts | Recharts | - | Price trend visualization |

### 4.2 Backend

| Layer | Technology | Version | Purpose |
|-------|------------|---------|---------|
| Runtime | Python | 3.11+ | Primary language |
| Framework | FastAPI | 0.109+ | Async API framework |
| ORM | SQLAlchemy | 2.0+ | Database abstraction |
| Migrations | Alembic | - | Schema versioning |
| Task Queue | Celery + Redis | - | Async job processing |
| HTTP Client | httpx | - | Async API calls |
| Scraping | Playwright | - | JavaScript-heavy sites |
| Parsing | BeautifulSoup4 | - | HTML parsing |
| Validation | Pydantic v2 | - | Data validation |
| Testing | pytest + pytest-asyncio | - | Test suite |

### 4.3 DevOps & Tooling

| Tool | Purpose |
|------|---------|
| Git | Version control |
| pre-commit | Hook management |
| ruff | Linting |
| mypy | Type checking |
| GitHub Actions | CI/CD + cron jobs |
| Docker | Containerization (optional) |

---

## 5. API Contract

### 5.1 Public Endpoints

```http
GET    /api/v1/products              # List products (with filters)
GET    /api/v1/products/{id}         # Product details + price history
GET    /api/v1/categories            # Category tree
GET    /api/v1/prices/trends         # Historical price trends
POST   /api/v1/rfq                   # Submit request for quote
GET    /api/v1/rfq/{id}              # RFQ status
```

### 5.2 Protected Endpoints (Admin/Supplier)

```http
GET    /api/v1/admin/pricing/runs    # Ingestion run history
GET    /api/v1/admin/sources/health  # Source health dashboard
POST   /api/v1/admin/manual-prices   # Manual price entry form
PUT    /api/v1/suppliers/{id}        # Update supplier info
```

### 5.3 Response Format

```json
{
  "success": true,
  "data": { ... },
  "meta": {
    "page": 1,
    "per_page": 20,
    "total": 150,
    "last_updated": "2026-12-03T09:15:00+03:30"
  }
}
```

---

## 6. Security Architecture

### 6.1 Authentication & Authorization

| Mechanism | Implementation |
|-----------|----------------|
| Password hashing | bcrypt (2^12 rounds) |
| Session management | JWT tokens with Redis blacklist |
| Role-based access | Customer / Supplier / Admin roles |
| CSRF protection | Double-submit cookie pattern |

### 6.2 Data Protection

| Concern | Mitigation |
|---------|------------|
| PII encryption | AES-256-GCM for national IDs, phone numbers |
| Rate limiting | Token bucket (100 req/min per IP) |
| Input sanitization | HTML Purifier for user-generated text |
| Audit logging | Immutable log of all price modifications |

### 6.3 Compliance Considerations

| Regulation | Status | Action Required |
|------------|--------|-----------------|
| Enamad | ❌ Not obtained | Required before public launch |
| Iranian E-Commerce Law | ⚠️ Partial | Terms of service, return policy |
| Data Localization | ⚠️ Unclear | May require Iran-hosted servers |

---

## 7. Risk & Dependency Map

### 7.1 Critical Dependencies

| Dependency | Impact if Failed | Fallback |
|------------|------------------|----------|
| Database connectivity | Platform offline | Manual mode (read-only) |
| Source availability | Stale prices | Display last-known + warning |
| Telegram bot | No alerts | Email fallback |
| Playwright headless browser | Scraper fails | Manual price entry |

### 7.2 Known Risks

| ID | Risk | Mitigation |
|----|------|------------|
| R-001 | Source websites block scrapers | Rotate residential proxies; B2B partnerships |
| R-002 | Price mismatch between sources | Multi-source consensus algorithm |
| R-003 | Legal exposure from scraping | Partnership agreements; legal counsel review |
| R-004 | Internet disruption in Iran | Multi-region runner; manual override capability |

---

## 8. Future Scalability Considerations

### 8.1 Microservice Migration Path (Phase 2+)

```
Current: Monolithic FastAPI
         ↓
Future:  Distributed Services
         ├── Product Service (port 8001)
         ├── Pricing Service (port 8002)
         ├── RFQ Service (port 8003)
         ├── Notification Service (port 8004)
         └── Gateway (NGINX / Kong)
```

### 8.2 Advanced Features (Post-MVP)

- Real-time price push via WebSocket
- AI-powered price prediction (time series forecasting)
- Mobile app (React Native)
- Advanced supplier analytics dashboard
- Integration with Iranian payment gateways (ZarinPal, etc.)

---

## 9. Next Steps

1. **Review this architecture** with technical team
2. **Decide on hosting provider** (Railway vs Fly.io vs local Iran VPS)
3. **Finalize technology choices** (confirm React + FastAPI direction)
4. **Proceed to DATABASE_SCHEMA.md** (next deliverable)
5. **Initiate Pishtaz Masaleh partnership contact** (critical blocker)

---

## Appendix A: Glossary

| Term | Definition |
|------|------------|
| RFQ | Request for Quote — customer inquiry about product pricing |
| Price Observation | Single price point recorded from a source at a specific time |
| Confidence Score | 0.0–1.0 metric indicating reliability of matched price |
| Ingestion Run | One complete cycle of fetching prices from all sources |
| Jalaali | Persian solar calendar system |

---

**Document Status**: DRAFT — Pending human review and approval  
**Next Document**: DATABASE_SCHEMA.md (depends on technology stack finalization)

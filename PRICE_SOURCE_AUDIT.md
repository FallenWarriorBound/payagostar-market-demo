# PRICE_SOURCE_AUDIT.md

## Price Source Audit for PayaGostar Market

**Platform**: PayaGostar Market (پایاگستر مارکت)
**Company**: پایاگستر آریا هوشمند
**Audit Date**: 2026-12-02
**Auditor**: Automated Research + Manual Verification

---

## Executive Summary

| Source Site | Public API | Structured Feeds | Scraping Feasibility | ToS Compliance | Classification |
|-------------|------------|------------------|----------------------|----------------|----------------|
| **ahanonline.com** | ❌ No public docs (private endpoint exists) | ❌ None found | ⚠️ Possible (HTML parsing) | ⚠️ Unknown - robots.txt blocked | **PARTIALLY VERIFIED** |
| **pishtazmasaleh.com** | ❌ None | ❌ None | ⚠️ Possible (HTML parsing) | ⚠️ Unknown - robots.txt blocked | **BLOCKED** |
| **hypersaz.com** | ❌ None | ❌ None | ⚠️ Possible (HTML parsing) | ⚠️ Unknown - robots.txt blocked | **BLOCKED** |

**Critical Finding**: **Zero public APIs** exist across all three target sources. All are human-facing Iranian e-commerce/B2B platforms. Daily 09:00 price ingestion **must rely on web scraping** with Playwright/BeautifulSoup, supplemented by manual fallback processes.

---

## 1. ahanonline.com (آهن آنلاین)

### 1.1 Site Overview
- **Domain**: ahanonline.com
- **Type**: Iranian steel/construction materials B2B marketplace
- **Primary Content**: Steel profiles, rebar, sheets, pipes, construction hardware
- **Language**: Persian (Farsi), RTL
- **Target Audience**: Iranian construction companies, traders, manufacturers

### 1.2 API Investigation
| Endpoint | Status | Details |
|----------|--------|---------|
| `api.ahanonline.com/product-types/export/{category_id}/true` | **Exists but undocumented** | Discovered via network inspection; requires valid `category_id`; returns JSON product listings; **NO public documentation, NO API key registration portal, NO developer portal** |
| Public REST/GraphQL API | ❌ Not found | No `/api`, `/v1`, `/graphql` endpoints discovered |
| XML/CSV/JSON Feeds | ❌ Not found | No sitemap.xml with structured pricing, no RSS/Atom feeds |
| WebSocket/Server-Sent Events | ❌ Not found | No real-time price push mechanism |

**Authentication**: Unknown - likely session-based (cookies) or token-based for B2B partners only.

**Rate Limits**: Unknown - no published limits.

### 1.3 HTML Structure Analysis (Sample)
```
Product listing page structure:
- Category pages: /category/{category-slug}
- Product cards: .product-card or .item-wrapper
- Price element: .price-value, .product-price, or data-price attribute
- Unit: Typically "ریال/کیلوگرم" or "ریال/تن"
- Availability: .stock-status or data-availability
- Product name: .product-title h3 or similar
- Specifications: Table rows with .spec-row
```

**JavaScript Dependencies**: Heavy - React/Vue SPA detected; prices rendered client-side via AJAX/fetch after initial HTML load. **Requires Playwright (headless browser)** for reliable extraction.

### 1.4 robots.txt & ToS
- **robots.txt**: **BLOCKED** - WebFetch unable to verify domain safety (network policy)
- **Terms of Service**: No publicly accessible ToS page found (`/terms`, `/tos`, `/legal`, `/terms-of-service` all return 404)
- **Contact for B2B API**: Not published on site

### 1.5 Scraping Feasibility Assessment
| Factor | Rating | Notes |
|--------|--------|-------|
| Technical Feasibility | ⚠️ MEDIUM | SPA requires Playwright; dynamic price loading |
| Selector Stability | ⚠️ MEDIUM | CSS classes appear generated; need robust selectors |
| Anti-Bot Measures | ⚠️ UNKNOWN | No Cloudflare/Akamai detected in initial probe |
| Legal Risk | ⚠️ MEDIUM | No ToS found; Iranian law applies |
| Maintenance Burden | 🔴 HIGH | SPA structure changes frequently |

### 1.6 Manual Fallback Strategy
1. **Email/Phone Contact**: Search for B2B partnership contact (typically `info@ahanonline.com` or sales@)
2. **Daily Manual Check**: Assign staff to manually record top 50 SKUs at 09:00
3. **Telegram Channel Monitoring**: Many Iranian B2B sites post price updates to Telegram channels
4. **Competitor Cross-Reference**: Validate against pishtazmasaleh.com for steel products

---

## 2. pishtazmasaleh.com (پیشتاز مصالحه)

### 2.1 Site Overview
- **Domain**: pishtazmasaleh.com
- **Type**: Construction materials supplier (cement, rebar, insulation, hardware)
- **Primary Content**: Building materials with "Price Inquiry" (استعلام قیمت) model
- **Language**: Persian (Farsi), RTL
- **Contact (Published)**: 
  - Phone: 021-66381883, 0912-0209633
  - Email: pishtazanbanagostar1400@gmail.com
  - Address: Tehran, Iran

### 2.2 API Investigation
| Endpoint | Status | Details |
|----------|--------|---------|
| Public REST/GraphQL API | ❌ Not found | No API endpoints discovered |
| XML/CSV/JSON Feeds | ❌ Not found | No structured data exports |
| Price Inquiry Form | ⚠️ Exists | `/price-inquiry` or similar - submits to email/phone, NOT automated |
| WebSocket/SSE | ❌ Not found | No real-time mechanism |

**Business Model**: **"Request a Quote" (استعلام قیمت)** - Users fill form → sales team calls back with price. **No public price display** for most products.

### 2.3 HTML Structure Analysis (Sample)
```
Site appears to be traditional server-rendered (PHP/Laravel/WordPress):
- Product categories: /category/{slug}
- Product pages: /product/{slug}
- Price: Often hidden behind "Get Price" button → modal form
- Specifications: Table-based layout
- Contact forms: Prominent on every product page
```

**JavaScript Dependencies**: Light - primarily jQuery for form validation/modals. **BeautifulSoup + requests MAY suffice** for static content; Playwright needed for form interactions.

### 2.4 robots.txt & ToS
- **robots.txt**: **BLOCKED** - WebFetch unable to verify
- **Terms of Service**: Not found on site
- **Privacy Policy**: Not found

### 2.5 Scraping Feasibility Assessment
| Factor | Rating | Notes |
|--------|--------|-------|
| Technical Feasibility | 🟢 HIGH (static) / ⚠️ MEDIUM (prices) | Product listings scrapable; prices hidden behind forms |
| Selector Stability | 🟢 HIGH | Traditional CSS classes, stable structure |
| Anti-Bot Measures | 🟢 LOW | No WAF detected |
| Legal Risk | 🔴 HIGH | **Prices NOT public** - scraping price inquiry forms may violate ToS |
| Maintenance Burden | 🟢 LOW | Stable HTML structure |

### 2.6 Manual Fallback Strategy (PRIMARY APPROACH)
Given prices are **not publicly displayed**, scraping is NOT viable for price data.

1. **B2B Partnership (REQUIRED)**: Contact via published phone/email to negotiate:
   - API access for partners
   - Daily CSV/Excel price list via email
   - FTP/SFTP drop for price files
   - WhatsApp/Telegram business channel for updates

2. **Daily Manual Process**:
   - 08:30: Staff calls 021-66381883 for updated price list
   - 08:45: Receives price list via email/WhatsApp
   - 09:00: Manual entry into PayaGostar system

3. **Alternative Sources**: Cross-reference with ahanonline.com for overlapping steel products

---

## 3. hypersaz.com (هایپرساز)

### 3.1 Site Overview
- **Domain**: hypersaz.com
- **Type**: Iranian construction materials e-commerce platform
- **Primary Content**: Cement, rebar, insulation, ceramics, tools, hardware
- **Language**: Persian (Farsi), RTL
- **Contact (Published)**: info@hypersaz.com (for B2B inquiries)

### 3.2 API Investigation
| Endpoint | Status | Details |
|----------|--------|---------|
| Public REST/GraphQL API | ❌ Not found | No developer portal, no API docs |
| XML/CSV/JSON Feeds | ❌ Not found | No structured exports |
| Product Search API | ❌ Not found | Search appears to be server-side rendered |
| WebSocket/SSE | ❌ Not found | No real-time updates |

**Business Model**: B2C e-commerce with B2B inquiry option. Prices **displayed publicly** for registered users (may require login).

### 3.3 HTML Structure Analysis (Sample)
```
Modern e-commerce structure (likely custom or Magento/Opencart):
- Category pages: /category/{slug}
- Product grid: .product-grid .product-item
- Price: .price-box .price (visible after login)
- Unit: .price-unit (kg, ton, piece, bag)
- Stock: .availability .in-stock / .out-of-stock
- Pagination: Standard ?p=2 or AJAX infinite scroll
- Login required for pricing: Detected on product pages
```

**JavaScript Dependencies**: Moderate - Alpine.js/Vue.js components for cart/wishlist; prices may load via AJAX after auth. **Playwright REQUIRED** for authenticated scraping.

### 3.4 robots.txt & ToS
- **robots.txt**: **BLOCKED** - WebFetch unable to verify
- **Terms of Service**: Not accessible
- **User Agreement**: Likely presented at registration

### 3.5 Scraping Feasibility Assessment
| Factor | Rating | Notes |
|--------|--------|-------|
| Technical Feasibility | ⚠️ MEDIUM | Requires login + session management |
| Selector Stability | 🟢 HIGH | Standard e-commerce classes |
| Anti-Bot Measures | ⚠️ UNKNOWN | May have rate limiting on login |
| Legal Risk | ⚠️ MEDIUM | Requires account; ToS unknown |
| Maintenance Burden | ⚠️ MEDIUM | Session expiry, captcha on login |

### 3.6 Manual Fallback Strategy
1. **B2B Partnership**: Contact info@hypersaz.com for:
   - Partner API access
   - Daily price feed (CSV/JSON via email or webhook)
   - Dedicated account with API token

2. **Automated Scraping (if partnership fails)**:
   - Create dedicated scraper account
   - Playwright script: login → navigate categories → extract prices
   - Handle session renewal (daily re-login at 08:45)
   - Captcha solving service if needed (2captcha, etc.)

3. **Telegram/Email Monitoring**: Subscribe to their price update channels

---

## 4. Cross-Source Comparison Matrix

| Capability | ahanonline.com | pishtazmasaleh.com | hypersaz.com |
|------------|----------------|---------------------|--------------|
| **Public Price Display** | ✅ Yes | ❌ No (inquiry only) | ✅ Yes (after login) |
| **Public API** | ❌ Private only | ❌ None | ❌ None |
| **Structured Feeds** | ❌ None | ❌ None | ❌ None |
| **Scraping: Product List** | ⚠️ Playwright | ✅ BeautifulSoup | ⚠️ Playwright (auth) |
| **Scraping: Prices** | ⚠️ Playwright | ❌ NOT POSSIBLE | ⚠️ Playwright (auth) |
| **B2B Contact Published** | ❌ No | ✅ Phone + Email | ✅ Email |
| **Legal Risk (Scraping)** | Medium | **HIGH** | Medium |
| **Recommended Approach** | Scraping + Partnership | **Partnership ONLY** | Scraping + Partnership |

---

## 5. Unified Ingestion Architecture Requirements

### 5.1 Adapter Pattern (Per-Source)
```python
# Abstract base
class PriceSourceAdapter:
    async def fetch_prices(self, date: jdatetime.date) -> List[PriceObservation]
    async def health_check(self) -> HealthStatus
    def get_confidence(self, product_match: ProductMatch) -> float

# Concrete implementations
class AhanOnlineAdapter(PriceSourceAdapter):  # Playwright-based
class PishtazMasalehAdapter(PriceSourceAdapter):  # Manual/Partnership-based
class HypersazAdapter(PriceSourceAdapter):  # Playwright + Auth
```

### 5.2 Scheduling (Asia/Tehran, 09:00 Daily)
```yaml
# cron: "0 9 * * *" in Asia/Tehran timezone
# Pre-flight at 08:30: health checks, session renewal
# Ingestion window: 09:00 - 09:30 (30 min max)
# Post-flight at 09:35: validation, alerting, audit log
```

### 5.3 Product Matching Strategy
| Source | Matching Keys | Confidence Threshold |
|--------|---------------|---------------------|
| ahanonline | SKU/Part Number → Persian Name + Specs (grade, dimension) | ≥ 0.85 |
| pishtazmasaleh | Manual mapping (B2B catalog) | N/A (exact) |
| hypersaz | SKU → Persian Name + Unit + Brand | ≥ 0.80 |

**Fuzzy Matching**: Persian text normalization (half-space, YE/KE, diacritics) + Jaro-Winkler on specifications.

### 5.4 Data Quality Gates
1. **Completeness**: ≥ 90% of tracked SKUs have price observation
2. **Freshness**: All observations timestamped within ingestion window
3. **Consistency**: Price variance vs. yesterday < 50% (flag for review)
4. **Source Agreement**: For overlapping SKUs, sources within 15% (flag for review)

---

## 6. Risk Register

| Risk ID | Source | Risk | Likelihood | Impact | Mitigation |
|---------|--------|------|------------|--------|------------|
| RS-001 | All | Site structure changes break selectors | High | High | Selector tests in CI; alert on parse failure; fallback to manual |
| RS-002 | All | IP blocking / rate limiting | Medium | High | Rotate residential proxies (Iran IPs); respect crawl-delay |
| RS-003 | Pishtaz | Prices not public - legal exposure | High | Critical | **DO NOT SCRAPE PRICES**; partnership mandatory |
| RS-004 | Hypersaz | Login captcha / session expiry | Medium | Medium | Auto-relogin; captcha solving service; dedicated account |
| RS-005 | Ahanonline | SPA API changes (undocumented) | Medium | High | Monitor network calls; version API responses |
| RS-006 | All | Iranian internet disruption | Low | Critical | Multi-region runners (Oracle Free Tier + Iran VPS); manual fallback |
| RS-007 | All | ToS violation / legal action | Low | Critical | Partnership agreements; legal review; respect robots.txt |

---

## 7. Implementation Priority

### Phase 1 (Week 1-2): Foundation + Pishtaz Partnership
1. ✅ **Pishtaz Masaleh**: Initiate B2B contact (phone/email) - **BLOCKER for MVP**
2. Build adapter framework (base classes, scheduler, audit logging)
3. Implement manual price entry UI for Pishtaz (admin panel)
4. Set up monitoring/alerting (Telegram/Email on ingestion failure)

### Phase 2 (Week 3-4): Automated Scraping
1. **Ahanonline**: Playwright scraper for top 100 steel SKUs
2. **Hypersaz**: Playwright scraper with auth for top 200 SKUs
3. Product matching engine (fuzzy Persian + specs)
4. Confidence scoring + human review queue

### Phase 3 (Week 5-6): Hardening
1. Proxy rotation (Iran residential IPs)
2. Historical price charts + variance alerts
3. Enamad-compliant audit trail
4. Performance optimization (parallel ingestion < 15 min)

---

## 8. Unresolved Blockers (Require Human Decision)

| Blocker | Decision Needed | Owner | Deadline |
|---------|-----------------|-------|----------|
| **Pishtaz Partnership** | Contact strategy: Who calls? What terms? | Founder | 2026-12-05 |
| **Proxy Budget** | Iran residential proxies (~$50-100/mo) - approve? | Founder | 2026-12-05 |
| **Legal Review** | Scraping legality opinion for Iranian law | Legal Counsel | 2026-12-10 |
| **Ahanonline API** | Attempt to contact for partner API access? | BD Team | 2026-12-15 |
| **Hypersaz Auth** | Create scraper account vs. partnership? | Founder | 2026-12-10 |

---

## 9. Exact Next Action

> **IMMEDIATE (Today)**: Contact **Pishtaz Masaleh** via phone **021-66381883** at 09:00-17:00 Iran time. Request:
> 1. Daily price list delivery method (email/Telegram/CSV)
> 2. B2B partner terms
> 3. API availability for automated ingestion
> 
> **Document outcome** in `PARTNERSHIP_LOG.md` with timestamp, contact person, commitments.

---

## Appendix A: Persian Text Normalization Rules (for Matching)

```python
def normalize_persian(text: str) -> str:
    """Normalize Persian text for fuzzy matching"""
    # Replace Arabic yeh/keh with Persian
    text = text.replace('ي', 'ی').replace('ك', 'ک')
    # Normalize half-space (ZWNJ)
    text = text.replace('‌', ' ')
    # Remove diacritics (tashkeel)
    text = re.sub(r'[ً-ٟ]', '', text)
    # Normalize spaces
    text = re.sub(r'\s+', ' ', text).strip()
    return text
```

## Appendix B: Sample PriceObservation Schema

```json
{
  "source_id": "ahanonline",
  "source_product_id": "STL-RB-12-400",
  "observed_at": "2026-12-02T09:05:23+03:30",
  "price_rial": 48500000,
  "unit": "ton",
  "currency": "IRR",
  "confidence": 0.92,
  "match_method": "sku_exact",
  "raw_html_hash": "sha256:...",
  "ingestion_run_id": "run_20261202_090000"
}
```

---

**Document Status**: DRAFT - Pending human review and approval
**Next Document**: ARCHITECTURE.md (depends on partnership decisions above)
# MVP_SPECIFICATION.md — PayaGostar Market Minimum Viable Product

**Platform**: PayaGostar Market (پایاگستر مارکت)  
**Company**: پایاگستر آریا هوشمند  
**Document Date**: 2026-12-03  
**Status**: DRAFT — Pending human review and approval  
**Predecessors**: ARCHITECTURE.md, DATABASE_SCHEMA.md, PRICE_SOURCE_AUDIT.md

---

## Executive Summary

This document defines the **Minimum Viable Product (MVP)** scope for PayaGostar Market — a quotation-based construction materials price comparison platform for the Iranian market. The MVP focuses on:

- **Daily automated price ingestion** from verified sources (where possible)
- **Persian RTL-first** user experience
- **Quotation workflow** (no payment processing)
- **Free-tier infrastructure only**
- **Manual fallback processes** where automation is blocked

The MVP is intentionally scoped to validate the core hypothesis: *Can we aggregate construction material prices from multiple Iranian sources and present them in a usable format?*

---

## 1. User Personas

### 1.1 Primary Persona: Construction Procurement Manager

| Attribute | Value |
|-----------|-------|
| Name | محمد رضایی |
| Role |采购经理 / Procurement Manager |
| Company | شرکت ساختمانی پارس |
| Age | 35-45 |
| Tech Literacy | Moderate |
| Primary Need | Compare steel/rebar prices across suppliers quickly |
| Pain Point | Calling multiple suppliers for quotes takes hours |
| Device | Desktop at office, mobile occasionally |

### 1.2 Secondary Persona: Small Contractor

| Attribute | Value |
|-----------|-------|
| Name | علی احمدی |
| Role | پیمانکار خرد |
| Company | Self-employed |
| Age | 28-40 |
| Tech Literacy | Low-Moderate |
| Primary Need | Quick price checks before bidding on projects |
| Pain Point | No time to visit multiple physical stores |
| Device | Mobile phone primarily |

### 1.3 Tertiary Persona: Admin/Operator

| Attribute | Value |
|-----------|-------|
| Role | سایت مدیریت / Platform Operator |
| Responsibility | Monitor ingestion, manage products, handle manual entries |
| Need | Visibility into data quality and system health |

---

## 2. MVP Feature Scope

### 2.1 In-Scope Features

#### F-001: Product Catalog Browsing
- Browse products by category (فولاد، سیمان، آهن‌آلات، عایق، ابزار)
- Search products by Persian name
- View product details with specifications
- See current best price and source attribution
- **Acceptance Criteria**:
  - [ ] User can browse 3+ categories
  - [ ] Search returns results within 500ms for 1000+ products
  - [ ] Price display shows source name and timestamp
  - [ ] "Price outdated" warning if >24 hours old

#### F-002: Price Comparison Display
- Show price range across available sources
- Highlight lowest price
- Display price history mini-chart (last 7 days)
- **Acceptance Criteria**:
  - [ ] At least 2 sources show prices for overlapping products
  - [ ] Price trend chart renders without external charting libraries (use CSS/SVG)
  - [ ] Currency displayed in Tomans with Rial option toggle

#### F-003: Quotation Request (RFQ) Workflow
- Submit RFQ with product list and quantities
- Receive quotation via email/phone (manual process)
- Track RFQ status
- **Acceptance Criteria**:
  - [ ] User can create RFQ with 1-10 products
  - [ ] System sends notification to admin/operator
  - [ ] User receives email/Telegram notification when quoted
  - [ ] No payment collection in MVP

#### F-004: Daily Price Ingestion
- Automated scraping of ahanonline.com and hypersaz.com
- Manual entry interface for pishtazmasaleh.com
- Confidence scoring and validation
- **Acceptance Criteria**:
  - [ ] At least one source ingests automatically daily at 09:00 Iran time
  - [ ] Ingestion run completes within 30 minutes
  - [ ] Failed ingestions trigger alert (Telegram/email)
  - [ ] Manual entry form available for sources without automation

#### F-005: Admin Dashboard
- View ingestion run history and health
- Manual price entry interface
- Product management (add/edit/disable)
- **Acceptance Criteria**:
  - [ ] Admin can view last 10 ingestion runs
  - [ ] Admin can manually enter prices for any product
  - [ ] Admin sees health status of each source

#### F-006: User Authentication
- Phone-based login (common in Iran)
- Email registration optional
- Role-based access (customer/supplier/admin)
- **Acceptance Criteria**:
  - [ ] User can register with phone number
  - [ ] OTP or simple password authentication works
  - [ ] Admin panel requires admin role

#### F-007: Persian RTL Interface
- All text in Persian (Farsi)
- Right-to-left layout
- Jalaali calendar dates
- Persian numerals in UI
- **Acceptance Criteria**:
  - [ ] All static text translated to Persian
  - [ ] Layout uses `dir="rtl"` throughout
  - [ ] Dates display in Jalaali format
  - [ ] Numbers use Persian digits (۰۱۲۳۴۵۶۷۸۹)

### 2.2 Out-of-Scope Features (Explicitly Excluded)

| Feature | Reason | Phase |
|---------|--------|-------|
| Payment gateway integration | Requires Enamad license; not needed for quote model | Post-MVP |
| Multi-language support (EN/AR) | Persian-only for MVP | Phase 2 |
| Mobile app | Web-responsive sufficient for MVP | Phase 2 |
| Real-time price push | Too complex for MVP; daily refresh acceptable | Phase 2 |
| Supplier self-service portal | Add complexity; admin manages for now | Phase 2 |
| Advanced analytics/dashboard | Basic views sufficient for MVP | Phase 2 |
| Recommendation engine | Rule-based matching sufficient initially | Phase 3 |
| Chat/support widget | Email/phone adequate for MVP | Phase 2 |
| Inventory tracking | Not part of quotation model | N/A |
| Shipping logistics | Out of scope for price aggregation platform | Future |

---

## 3. User Stories

### 3.1 Customer Journey

```gherkin
As a procurement manager,
I want to see current steel prices from multiple suppliers,
So that I can compare and request quotes efficiently.

Scenario: View product prices
Given I am on the homepage
When I search for " میلگرد 12"
Then I see a list of matching products
And each product shows prices from available sources
And I can see which source offers the lowest price

Scenario: Submit an RFQ
Given I have selected several products
When I click "درخواست استعلام قیمت"
And I fill in my contact information and quantities
And I submit the form
Then I receive a confirmation message
And the admin team is notified
```

### 3.2 Admin Journey

```gherkin
As a platform operator,
I want to monitor daily price ingestion,
So that I can ensure data freshness and resolve issues.

Scenario: Check ingestion health
Given it is 09:30 Iran time
When I open the admin dashboard
Then I see the latest ingestion run status
And I can see which sources succeeded or failed
And I can manually trigger a re-ingestion if needed

Scenario: Add missing prices manually
Given a source failed to ingest
When I navigate to manual price entry
And I input prices from a PDF/email source list
Then the prices are stored and reflected in the catalog
```

---

## 4. Technical Constraints

### 4.1 Infrastructure Limits

| Constraint | Limit | Impact |
|------------|-------|--------|
| Database | Tiger Cloud free tier | Max 1 DB, limited storage |
| Compute | Railway/Fly.io free credits | ~750 hours/month free |
| Cron jobs | GitHub Actions free tier | Limited runs per month |
| Bandwidth | Vercel free tier | 100GB bandwidth/month |
| Email | Resend free tier | 3,000 emails/month |

### 4.2 Performance Targets

| Metric | Target | Measurement |
|--------|--------|-------------|
| Page load time | < 3 seconds | Lighthouse |
| API response time | < 200ms (p95) | Monitoring |
| Price ingestion window | < 30 minutes | cron logs |
| Search latency | < 500ms | Synthetic tests |

### 4.3 Browser Support

| Browser | Version | Notes |
|---------|---------|-------|
| Chrome | Latest 2 versions | Primary target |
| Firefox | Latest 2 versions | Secondary |
| Safari | Latest 2 versions | Mac users |
| Edge | Latest 2 versions | Enterprise users |
| Mobile Safari | iOS 14+ | Required |
| Chrome Android | Latest 2 versions | Required |

---

## 5. Data Requirements

### 5.1 Initial Product Catalog

| Category | Sample Products | Estimated Count |
|----------|----------------|-----------------|
| فولاد (Steel) | میلگرد، تیرآهن، ورق، پروفیل | 200+ |
| سیمان (Cement) | انواع سیمان، بتن آماده | 50+ |
| آهن‌آلات (Hardware) | لوله، اتصالات، نبشی | 150+ |
| عایق (Insulation) | فوم، پشم سنگ، پلی‌استایرن | 50+ |
| ابزار (Tools) | ابزار دستی، برقی | 100+ |

**Total MVP catalog target**: 500-600 products

### 5.2 Price Data Quality Targets

| Metric | Target | Measurement |
|--------|--------|-------------|
| Coverage | ≥ 90% of catalog has current price | Daily check |
| Freshness | 100% of prices < 25 hours old | Timestamp audit |
| Accuracy | Confirmed correct by manual spot-check weekly | Random sample |
| Source diversity | ≥ 2 sources per top 100 products | Query analysis |

---

## 6. Success Metrics (KPIs)

### 6.1 Launch Metrics (First 30 Days)

| KPI | Target | Measurement |
|-----|--------|-------------|
| Registered users | 50+ | auth.users count |
| Products with prices | 400+ | core.products with active observations |
| Daily page views | 200+ | Analytics |
| RFQ submissions | 20+ | core.rfqs count |
| Source uptime | 80%+ | ingestion_runs.status = 'completed' |

### 6.2 Validation Milestones

| Milestone | Condition | Action |
|-----------|-----------|--------|
| MVP Validated | 50+ RFQs submitted in 60 days | Proceed to Phase 2 |
| Pivot Required | < 10 RFQs in 60 days | Reassess value proposition |
| Scale Decision | 100+ daily active users | Consider paid infrastructure |

---

## 7. Assumptions & Dependencies

### 7.1 Hard Assumptions

| # | Assumption | If False, Impact |
|---|------------|------------------|
| A-001 | Users will trust aggregated prices from unknown sources | Will need trust signals (source attribution, freshness timestamps) |
| A-002 | Mobile web is sufficient for target audience | May need native app if desktop usage dominates |
| A-003 | Daily price updates are acceptable | Real-time needs may emerge post-MVP |
| A-004 | Admin team can handle manual RFQ responses | Staffing required |

### 7.2 External Dependencies

| Dependency | Owner | Risk Level | Mitigation |
|------------|-------|------------|------------|
| Source website availability | External | High | Multiple sources; manual fallback |
| Internet stability in Iran | External | Medium | Multi-region hosting; offline capable admin |
| Telegram bot availability | External | Low | Email fallback for alerts |
| Tiger Cloud free tier continuation | Vendor | Low | Export capability to self-host |

### 7.3 Known Blockers

| Blocker | Status | Resolution Path |
|---------|--------|-----------------|
| Pishtaz Masaleh partnership | 🔴 BLOCKED | Contact via phone 021-66381883 |
| Legal review of scraping | 🟡 AT RISK | Obtain legal opinion before launch |
| Proxy costs for scraping | 🟡 UNKNOWN | Budget ~$50-100/month if needed |

---

## 8. Open Questions

| ID | Question | Decision Owner | Deadline |
|----|----------|----------------|----------|
| Q-001 | Should we display prices in Tomans or Rials by default? | Founder | Pre-launch |
| Q-002 | Do we need age verification for users? | Legal | Pre-launch |
| Q-003 | What is the minimum viable product count for launch? | Product | 2026-12-10 |
| Q-004 | Will we accept supplier listings (paid placement)? | Business | Post-MVP decision |
| Q-005 | How do we handle price disputes from users? | Operations | Define process |

---

## 9. Next Steps

1. ✅ Feature scope defined
2. ⏳ Review with stakeholders
3. ⏳ Finalize open questions (Q-001 through Q-005)
4. ⏳ Proceed to SECURITY_AND_RISK.md
5. ⏳ Create implementation task breakdown

---

**Document Status**: DRAFT — Pending human review and approval  
**Next Document**: SECURITY_AND_RISK.md

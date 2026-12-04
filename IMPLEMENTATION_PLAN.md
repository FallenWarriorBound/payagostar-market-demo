# IMPLEMENTATION_PLAN.md — PayaGostar Market MVP

**Platform**: PayaGostar Market (پایاگستر مارکت)  
**Company**: پایاگستر آریا هوشمند  
**Document Date**: 2026-12-03  
**Status**: DRAFT — Pending human review and approval  
**Predecessors**: ARCHITECTURE.md, DATABASE_SCHEMA.md, MVP_SPECIFICATION.md, SECURITY_AND_RISK.md, PRICE_SOURCE_AUDIT.md

---

## Executive Summary

This document provides a phased implementation plan for the **PayaGostar Market MVP**. The plan is organized into 3 phases over approximately 8-10 weeks, prioritizing:

1. **Foundation first** — database, basic API, minimal UI
2. **Price ingestion pipeline** — the core differentiator
3. **User-facing features** — catalog browsing and RFQ workflow

All infrastructure targets free-tier services to maintain the zero-cost constraint.

---

## Phase Overview

| Phase | Duration | Focus | Key Deliverables |
|-------|----------|-------|------------------|
| **Phase 1** | Weeks 1-2 | Foundation + Manual Operations | Database schema, basic API, manual price entry |
| **Phase 2** | Weeks 3-4 | Automated Ingestion Pipeline | Scrapers, scheduler, data quality gates |
| **Phase 3** | Weeks 5-6 | User Interface + RFQ Workflow | Persian RTL frontend, authentication, quotation system |
| **Phase 4** | Weeks 7-8 | Hardening + Launch Prep | Testing, security audit, Enamad prep, soft launch |

---

## Phase 1: Foundation (Weeks 1-2)

### 1.1 Objectives

- Establish database schema and migration pipeline
- Build core API endpoints
- Create admin interface for manual price entry
- Set up CI/CD pipeline on free tier

### 1.2 Tasks

#### Week 1: Database & Core API

| ID | Task | Est. Hours | Dependencies | Status |
|----|------|------------|--------------|--------|
| 1.1.1 | Initialize FastAPI project structure | 4h | — | ⏳ |
| 1.1.2 | Set up PostgreSQL connection (Tiger Cloud free tier) | 2h | — | ⏳ |
| 1.1.3 | Create Alembic migrations for all tables | 8h | Schema finalization | ⏳ |
| 1.1.4 | Implement SQLAlchemy ORM models | 6h | Migrations | ⏳ |
| 1.1.5 | Create product CRUD API endpoints | 8h | ORM models | ⏳ |
| 1.1.6 | Implement supplier management API | 4h | ORM models | ⏳ |
| 1.1.7 | Set up authentication skeleton (JWT basics) | 6h | — | ⏳ |
| 1.1.8 | Configure CORS and security middleware | 2h | — | ⏳ |

#### Week 2: Admin Interface & Manual Entry

| ID | Task | Est. Hours | Dependencies | Status |
|----|------|------------|--------------|--------|
| 1.2.1 | Create basic admin panel layout (RTL) | 6h | — | ⏳ |
| 1.2.2 | Implement manual price entry form | 4h | Product API | ⏳ |
| 1.2.3 | Build product list/table with filtering | 6h | Product API | ⏳ |
| 1.2.4 | Create ingestion run status dashboard | 4h | — | ⏳ |
| 1.2.5 | Set up GitHub Actions for CI | 3h | — | ⏳ |
| 1.2.6 | Deploy backend to Railway/Fly.io free tier | 4h | CI setup | ⏳ |
| 1.2.7 | Test end-to-end manual price flow | 4h | All above | ⏳ |

### 1.3 Phase 1 Acceptance Criteria

- [ ] Database schema deployed and populated with seed data
- [ ] Product API responds correctly to GET/POST requests
- [ ] Admin can manually enter prices for products
- [ ] Backend deployed to production URL
- [ ] CI pipeline runs on every commit

### 1.4 Estimated Effort: 55 hours

---

## Phase 2: Price Ingestion Pipeline (Weeks 3-4)

### 2.1 Objectives

- Build automated scrapers for ahanonline.com and hypersaz.com
- Implement daily scheduling at 09:00 Asia/Tehran
- Create product matching engine
- Establish data quality gates and alerting

### 2.2 Tasks

#### Week 3: Scrapers & Scheduler

| ID | Task | Est. Hours | Dependencies | Status |
|----|------|------------|--------------|--------|
| 2.1.1 | Implement AhanOnlineAdapter (Playwright) | 12h | Base adapter class | ⏳ |
| 2.1.2 | Implement HypersazAdapter (Playwright + auth) | 12h | Base adapter class | ⏳ |
| 2.1.3 | Create PishtazMasalehAdapter (manual/partnership) | 4h | Partnership established | ⏳ |
| 2.1.4 | Build abstract PriceSourceAdapter interface | 3h | — | ⏳ |
| 2.1.5 | Set up APScheduler/Celery Beat for cron jobs | 4h | — | ⏳ |
| 2.1.6 | Configure daily 09:00 Asia/Tehran schedule | 2h | Scheduler | ⏳ |
| 2.1.7 | Implement ingestion orchestrator | 6h | Adapters, scheduler | ⏳ |
| 2.1.8 | Add Telegram bot integration for alerts | 4h | — | ⏳ |

#### Week 4: Matching Engine & Quality Gates

| ID | Task | Est. Hours | Dependencies | Status |
|----|------|------------|--------------|--------|
| 2.2.1 | Implement Persian text normalization | 4h | — | ⏳ |
| 2.2.2 | Build fuzzy matching algorithm (Jaro-Winkler) | 8h | Normalization | ⏳ |
| 2.2.3 | Create confidence scoring system | 4h | Fuzzy matcher | ⏳ |
| 2.2.4 | Implement data quality gates | 6h | Confidence scoring | ⏳ |
| 2.2.5 | Build product-source mapping management | 4h | Matcher | ⏳ |
| 2.2.6 | Create ingestion audit logging | 4h | Orchestrator | ⏳ |
| 2.2.7 | Test ingestion pipeline end-to-end | 8h | All above | ⏳ |
| 2.2.8 | Document scraper maintenance procedures | 2h | Pipeline stable | ⏳ |

### 2.3 Phase 2 Acceptance Criteria

- [ ] At least one source ingests automatically daily
- [ ] Ingestion completes within 30-minute window
- [ ] Failed ingestions trigger Telegram/email alerts
- [ ] Manual fallback interface works when automation fails
- [ ] Audit log captures all ingestion runs

### 2.4 Estimated Effort: 73 hours

### 2.5 Critical Blocker

**Pishtaz Masaleh Partnership (Blocker):**
- Contact required before full automation possible
- Phone: 021-66381883
- Email: pishtazbanagostar1400@gmail.com
- Required output: Agreement on data sharing method (CSV email, API access, or manual upload)

---

## Phase 3: User Interface & RFQ Workflow (Weeks 5-6)

### 3.1 Objectives

- Build Persian RTL frontend
- Implement product browsing and search
- Create RFQ submission workflow
- Add user authentication

### 3.2 Tasks

#### Week 5: Frontend Foundation

| ID | Task | Est. Hours | Dependencies | Status |
|----|------|------------|--------------|--------|
| 3.1.1 | Initialize React + Vite project | 2h | — | ⏳ |
| 3.1.2 | Configure Tailwind CSS with RTL plugin | 2h | — | ⏳ |
| 3.1.3 | Set up Jalaali calendar integration | 2h | — | ⏳ |
| 3.1.4 | Create base layout components (RTL) | 4h | RTL config | ⏳ |
| 3.1.5 | Implement navigation and routing | 4h | Layout | ⏳ |
| 3.1.6 | Build product listing page | 8h | Product API | ⏳ |
| 3.1.7 | Create product detail page with price display | 6h | Product API | ⏳ |
| 3.1.8 | Implement search functionality | 6h | Product API | ⏳ |

#### Week 6: Authentication & RFQ System

| ID | Task | Est. Hours | Dependencies | Status |
|----|------|------------|--------------|--------|
| 3.2.1 | Set up user authentication (phone/email) | 8h | Auth backend | ⏳ |
| 3.2.2 | Create login/register pages | 6h | Auth components | ⏳ |
| 3.2.3 | Implement RFQ creation flow | 8h | RFQ API | ⏳ |
| 3.2.4 | Build RFQ history/tracking page | 4h | RFQ API | ⏳ |
| 3.2.5 | Add price history charts (Recharts/SVG) | 6h | Price API | ⏳ |
| 3.2.6 | Implement notification system (email/Telegram) | 4h | Notification service | ⏳ |
| 3.2.7 | Responsive testing across devices | 4h | All features | ⏳ |
| 3.2.8 | Accessibility review (RTL considerations) | 2h | Complete UI | ⏳ |

### 3.3 Phase 3 Acceptance Criteria

- [ ] Users can browse products in Persian RTL interface
- [ ] Search returns relevant results with Persian text
- [ ] Users can submit RFQs after registration
- [ ] RFQ confirmations sent via email/Telegram
- [ ] Mobile-responsive design verified

### 3.4 Estimated Effort: 66 hours

---

## Phase 4: Hardening & Launch (Weeks 7-8)

### 4.1 Objectives

- Complete security audit
- Performance optimization
- Documentation and operational handoff
- Soft launch with limited user group

### 4.2 Tasks

#### Week 7: Security & Performance

| ID | Task | Est. Hours | Dependencies | Status |
|----|------|------------|--------------|--------|
| 4.1.1 | Complete pre-launch security checklist | 6h | All features | ⏳ |
| 4.1.2 | Implement rate limiting on APIs | 4h | — | ⏳ |
| 4.1.3 | Add input sanitization across all forms | 4h | All endpoints | ⏳ |
| 4.1.4 | Set up error monitoring (Sentry/Logtail) | 4h | — | ⏳ |
| 4.1.5 | Optimize database queries and indexes | 6h | Schema deployed | ⏳ |
| 4.1.6 | Implement caching layer (Redis/Upstash) | 6h | Redis setup | ⏳ |
| 4.1.7 | Load testing with synthetic traffic | 4h | Staging environment | ⏳ |
| 4.1.8 | Finalize Terms of Service and Privacy Policy | 4h | Legal review | ⏳ |

#### Week 8: Launch Preparation

| ID | Task | Est. Hours | Dependencies | Status |
|----|------|------------|--------------|--------|
| 4.2.1 | Prepare Enamad application documentation | 4h | Platform live | ⏳ |
| 4.2.2 | Create operational runbooks | 6h | All systems | ⏳ |
| 4.2.3 | Train team on manual fallback procedures | 4h | Runbooks complete | ⏳ |
| 4.2.4 | Conduct final user acceptance testing | 8h | All features | ⏳ |
| 4.2.5 | Set up production monitoring dashboards | 4h | Monitoring tools | ⏳ |
| 4.2.6 | Deploy to production with final configs | 4h | All testing passed | ⏳ |
| 4.2.7 | Soft launch with 10-20 beta users | 4h | Production deploy | ⏳ |
| 4.2.8 | Collect feedback and iterate | Ongoing | Beta launch | ⏳ |

### 4.3 Phase 4 Acceptance Criteria

- [ ] Security checklist fully completed
- [ ] Performance benchmarks met (<3s page load, <200ms API)
- [ ] Operational documentation complete
- [ ] Team trained on incident response
- [ ] Soft launch successful with beta users
- [ ] Feedback collection mechanism in place

### 4.4 Estimated Effort: 48 hours

---

## Total Effort Summary

| Phase | Duration | Effort (hours) | Key Milestone |
|-------|----------|----------------|---------------|
| Phase 1 | Weeks 1-2 | 55 | Database + Manual Operations |
| Phase 2 | Weeks 3-4 | 73 | Automated Ingestion Pipeline |
| Phase 3 | Weeks 5-6 | 66 | User Interface + RFQ System |
| Phase 4 | Weeks 7-8 | 48 | Security + Soft Launch |
| **Total** | **8 weeks** | **242 hours** | **MVP Live** |

---

## Resource Requirements

### 4.1 Team Roles

| Role | Hours/Week | Phase Involvement |
|------|------------|-------------------|
| Backend Developer | 30-40 | All phases |
| Frontend Developer | 30-40 | Phases 3-4 |
| DevOps/Infrastructure | 10-15 | All phases |
| Product/Operations | 10-15 | Phases 1, 2, 4 |
| Legal/Compliance | 5-10 | Phase 4 |

### 4.2 Infrastructure Costs (Monthly)

| Service | Tier | Cost |
|---------|------|------|
| Tiger Cloud (PostgreSQL) | DEV Free | $0 |
| Railway.app / Fly.io | Hobby | $0-5 |
| Vercel / Netlify | Pro (free tier) | $0 |
| Upstash Redis | Free | $0 |
| Backblaze B2 | Free | $0 |
| UptimeRobot | Free | $0 |
| Resend (Email) | Free | $0 |
| **Total** | | **~$0-5/month** |

**Note**: If proxy costs arise for scraping (~$50-100/month), budget adjustment required.

---

## Dependency Map

```
Phase 1 ──────────────────────────────────────┐
    │                                         │
    ▼                                         │
Phase 2 (requires Phase 1 DB/API) ────────────┤
    │                                         │
    ▼                                         │
Phase 3 (requires Phase 2 data) ──────────────┤
    │                                         │
    ▼                                         │
Phase 4 (requires Phase 3 features) ──────────┘
```

### External Dependencies

| Dependency | Owner | Deadline | Impact if Delayed |
|------------|-------|----------|-------------------|
| Pishtaz Masaleh partnership | Founder | Week 2 | Blocks Phase 2 automation |
| Legal opinion on scraping | Legal Counsel | Week 3 | Blocks public launch |
| Proxy provider evaluation | DevOps | Week 2 | Impacts scraper reliability |
| Domain + SSL setup | Founder/DevOps | Week 1 | Blocks deployment |
| Enamad application | Founder | Week 7 | Blocks public launch |

---

## Risk Mitigation Timeline

| Week | Risk Activity |
|------|---------------|
| 1 | Begin Pishtaz partnership contact |
| 2 | Evaluate proxy providers; request legal opinion |
| 3 | Monitor scraper stability; prepare manual fallback docs |
| 4 | Validate all ingestion paths; stress test manually |
| 5-6 | Iterate based on beta feedback |
| 7 | Final security review; Enamad submission |
| 8 | Soft launch; monitor closely; weekly retrospectives |

---

## Success Metrics Tracking

| Metric | Target | Measurement Start | Review Cadence |
|--------|--------|-------------------|----------------|
| Daily active users | 50+ | Week 6 | Weekly |
| Products with current prices | 400+ | Week 4 | Daily |
| RFQ submissions | 20+/month | Week 6 | Weekly |
| Source uptime | 80%+ | Week 4 | Daily |
| Page load time | <3s | Week 6 | Weekly |
| Error rate | <1% | Week 6 | Daily |

---

## Post-MVP Roadmap (Phase 5+)

| Feature | Estimated Timeline | Business Value |
|---------|-------------------|----------------|
| Supplier self-service portal | Month 3-4 | Reduces admin burden |
| Real-time price alerts | Month 4-5 | Increases engagement |
| Advanced analytics dashboard | Month 5-6 | Retention driver |
| Mobile app (React Native) | Month 6-8 | Market expansion |
| Payment integration (ZarinPal) | Month 8-10 | Revenue model |
| AI price prediction | Month 10-12 | Differentiation |

---

## Next Steps

1. ✅ Implementation plan documented
2. ⏳ Review timeline with team
3. ⏳ Assign roles and responsibilities
4. ⏳ Initiate Pishtaz partnership contact immediately (blocker)
5. ⏳ Set up development environment and repository
6. ⏳ Begin Phase 1 tasks

---

**Document Status**: DRAFT — Pending human review and approval

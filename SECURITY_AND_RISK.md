# SECURITY_AND_RISK.md — PayaGostar Market MVP

**Platform**: PayaGostar Market (پایاگستر مارکت)  
**Company**: پایاگستر آریا هوشمند  
**Document Date**: 2026-12-03  
**Status**: DRAFT — Pending human review and approval  
**Predecessors**: ARCHITECTURE.md, DATABASE_SCHEMA.md, MVP_SPECIFICATION.md, PRICE_SOURCE_AUDIT.md

---

## Executive Summary

This document defines the security posture and risk management framework for **PayaGostar Market**. Given the platform operates in Iran with Persian RTL users and handles sensitive commercial data (prices, supplier contacts, user information), the security approach must balance:

- **Regulatory compliance** with Iranian e-commerce laws
- **Technical security** against common web threats
- **Operational resilience** given Iran's internet infrastructure challenges
- **Trust building** with users who may be skeptical of new platforms

---

## 1. Security Architecture Overview

### 1.1 Threat Model (STRIDE)

| Threat Category | Specific Threats | Likelihood | Impact | Mitigation |
|----------------|------------------|------------|--------|------------|
| **S**poofing | Account takeover via credential stuffing | Medium | High | Rate limiting, password policies, OTP verification |
| **T**ampering | Price data manipulation | Medium | Critical | Immutable price history, audit logs, access controls |
| **R**epudiation | User denies submitting RFQ | Low | Medium | Audit trails, email confirmations |
| **I**nformation Disclosure | User PII leak | Medium | Critical | Encryption at rest, RBAC, minimal data collection |
| **D**enial of Service | Site unavailable during price updates | High | Medium | CDN caching, graceful degradation, manual fallback |
| **E**levation of Privilege | User accesses admin features | Medium | Critical | Strict role checks, middleware protection |

### 1.2 Security Layers

```
┌─────────────────────────────────────────────────────────────┐
│                    NETWORK LAYER                            │
│  • Cloudflare (DDoS protection, WAF)                        │
│  • HTTPS-only (TLS 1.3)                                     │
│  • IP-based rate limiting                                     │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                    APPLICATION LAYER                        │
│  • Input validation (Pydantic schemas)                      │
│  • CSRF protection                                            │
│  • XSS prevention (template escaping)                         │
│  • SQL injection prevention (ORM parameterization)             │
│  • Authentication middleware                                  │
│  • Authorization middleware                                   │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                    DATA LAYER                               │
│  • Password hashing (bcrypt, 2^12 rounds)                     │
│  • PII encryption (AES-256-GCM)                               │
│  • Column-level access control                                 │
│  • Audit logging                                              │
│  • Data retention enforcement                                 │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                    OPERATIONAL LAYER                        │
│  • Secret management (env vars, not code)                     │
│  • Dependency vulnerability scanning                          │
│  • Regular security audits                                    │
│  • Incident response procedures                                │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Authentication & Authorization

### 2.1 Authentication Strategy

| Method | Use Case | Implementation |
|--------|----------|----------------|
| Phone + OTP | Primary login method (Iran market preference) | SMS/Telegram OTP via provider |
| Email + Password | Alternative registration | bcrypt hashed passwords |
| Admin API Key | Service-to-service auth | JWT with short expiry |

### 2.2 Password Policy

```yaml
min_length: 8
max_length: 128
require_uppercase: false          # Not common in Persian passwords
require_lowercase: true
require_number: true
require_special: false            # Avoid friction
max_age_days: 90                  # Rotation recommendation
history_count: 5                  # Prevent reuse
```

### 2.3 Session Management

| Setting | Value | Rationale |
|---------|-------|-----------|
| Token type | JWT (access) + Refresh token | Stateless API + secure rotation |
| Access token TTL | 15 minutes | Short-lived reduces theft window |
| Refresh token TTL | 7 days | Balanced convenience/security |
| Storage | HttpOnly cookie | Prevents XSS theft |
| Redis blacklist | For logout/session revocation | Enables immediate invalidation |

### 2.4 Role-Based Access Control

| Role | Permissions | User Type |
|------|-------------|-----------|
| `customer` | View products, submit RFQs, view own data | General public |
| `supplier` | Manage own listings, view analytics | Partner companies |
| `admin` | Full system access, manage all data | Platform operators |

---

## 3. Data Protection

### 3.1 Sensitive Data Classification

| Data Type | Sensitivity | Handling Requirement |
|-----------|-------------|---------------------|
| Password hash | 🔴 CRITICAL | Hash only (bcrypt), never store plaintext |
| National ID (کد ملی) | 🔴 CRITICAL | AES-256-GCM encrypted at rest |
| Phone number | 🟡 HIGH | Encrypted at rest, masked in logs |
| Email address | 🟡 HIGH | Standard protection, no special encryption needed |
| RFQ content | 🟡 HIGH | Access limited to requester + admin |
| Price data | 🟢 LOW | Public by design |
| Product specifications | 🟢 LOW | Public by design |

### 3.2 Encryption Standards

| Context | Algorithm | Key Management |
|---------|-----------|----------------|
| Data at rest (PII) | AES-256-GCM | Environment variable keys, rotated quarterly |
| Data in transit | TLS 1.3 | Managed by hosting provider (Cloudflare) |
| Passwords | bcrypt (cost factor 12) | Built into authentication library |
| API secrets | HMAC-SHA256 | Stored in secret manager/env vars |

### 3.3 Database Security

```sql
-- Row-Level Security (if using Supabase-style)
ALTER TABLE auth.users ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own data" ON auth.users
    FOR SELECT USING (auth.uid() = id OR EXISTS (
        SELECT 1 FROM auth.users u2 
        WHERE u2.id = auth.uid() AND u2.role = 'admin'
    ));

-- Column-level protection for sensitive fields
-- National ID stored separately with encryption key in env var
```

---

## 4. Web Application Security

### 4.1 OWASP Top 10 Mitigations

| Vulnerability | Mitigation | Implementation |
|--------------|------------|----------------|
| **A01: Broken Access Control** | Strict RBAC middleware | Authorization decorator on all admin endpoints |
| **A02: Cryptographic Failures** | Proper encryption standards | See Section 3.2 above |
| **A03: Injection** | Parameterized queries, input validation | SQLAlchemy ORM, Pydantic validation |
| **A04: Insecure Design** | Security by design principles | Threat modeling, code reviews |
| **A05: Security Misconfiguration** | Hardened deployment configs | Docker best practices, minimal containers |
| **A06: Vulnerable Components** | Regular dependency updates | Dependabot/Renovate, pinned versions |
| **A07: Auth Failures** | Rate limiting, proper session mgmt | See Section 2 above |
| **A08: Software Integrity** | Signed releases, CI checks | GitHub Actions integrity verification |
| **A09: Logging Failures** | Comprehensive audit trails | See Section 5 below |
| **A10: SSRF** | URL validation, allowlists | Validate all external URLs against allowlist |

### 4.2 Input Validation Rules

```python
# Pydantic models enforce strict validation
class RFQCreate(BaseModel):
    subject_fa: str = Field(..., min_length=1, max_length=255)
    message_fa: str = Field(..., max_length=5000)
    items: List[RFQItemCreate]
    
    @validator('subject_fa')
    def sanitize_persian_text(cls, v):
        # Remove potential script injections
        return re.sub(r'<[^>]+>', '', v)
    
    @validator('message_fa')
    def validate_content(cls, v):
        # Block HTML tags
        if '<script' in v.lower():
            raise ValueError('HTML not allowed')
        return v
```

### 4.3 CORS Configuration

```python
# FastAPI CORS middleware
CORSMiddleware(
    allow_origins=[
        "https://payagostar.com",
        "https://www.payagostar.com",
    ],
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
    max_age=3600,
)
```

---

## 5. Audit & Compliance

### 5.1 Audit Log Requirements

| Event | Log Entry | Retention |
|-------|-----------|-----------|
| User login/logout | Timestamp, IP, user-agent, success/failure | 1 year |
| Price modifications | Before/after values, changed-by, reason | Indefinite |
| RFQ submission | User ID, timestamp, item snapshot | 3 years |
| Admin actions | Action type, target entity, actor | 2 years |
| Authentication failures | IP, attempt count, pattern detection | 90 days |

### 5.2 Iranian Regulatory Compliance

| Regulation | Requirement | Status | Action Needed |
|------------|-------------|--------|---------------|
| **Enamad** | Electronic trust symbol for e-commerce | ❌ Not obtained | Required before public launch |
| **Iranian E-Commerce Law** | Terms of service, return policy, consumer rights | ⚠️ Partial | Draft ToS and privacy policy |
| **Data Localization** | Possible requirement for Iranian user data | ⚠️ Unclear | Consult legal counsel |
| **Tax documentation** | Invoice generation for B2B transactions | ⚠️ Future | Plan for Phase 2 |

### 5.3 Privacy Policy Requirements

Must include:
- Data collection purposes
- Data retention periods
- User rights (access, correction, deletion)
- Third-party data sharing disclosures
- Contact information for data requests
- Cookie usage explanation

---

## 6. Operational Security

### 6.1 Secret Management

| Secret Type | Storage | Rotation Frequency |
|-------------|---------|-------------------|
| Database credentials | Environment variables / secret manager | Quarterly |
| API keys (external services) | Environment variables | As needed |
| JWT signing keys | Environment variables | Quarterly |
| Encryption keys | Hardware security module (future) | Annually |

**Never commit secrets to version control.**

### 6.2 Infrastructure Security

| Component | Security Measure |
|-----------|------------------|
| Vercel/Frontend | Automated builds from main branch only |
| Railway/Backend | Private networking, IP whitelisting |
| Tiger Cloud DB | Private endpoint, firewall rules |
| Backblaze B2 | Bucket-level access policies |

### 6.3 Dependency Security

```yaml
# dependabot.yml - Automated dependency updates
version: 2
updates:
  - package-ecosystem: "pip"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 10
  
  - package-ecosystem: "npm"
    directory: "/frontend"
    schedule:
      interval: "weekly"
```

---

## 7. Risk Register

### 7.1 Technical Risks

| Risk ID | Risk Description | Likelihood | Impact | Mitigation | Owner |
|---------|------------------|------------|--------|------------|-------|
| SEC-001 | Credential stuffing attack | Medium | High | Rate limiting, account lockout after 5 failures | DevOps |
| SEC-002 | Price data tampering | Low | Critical | Immutable ledger, multi-signature admin actions | Backend Lead |
| SEC-003 | DDoS attack | Medium | Medium | Cloudflare DDoS protection, CDN caching | DevOps |
| SEC-004 | SQL injection via search | Low | High | ORM parameterization, input validation | Backend Lead |
| SEC-005 | XST (Cross-Site Tracing) | Low | Medium | Disable TRACE method, HSTS headers | DevOps |
| SEC-006 | CSRF on RFQ submission | Low | Medium | CSRF tokens on all state-changing forms | Backend Lead |

### 7.2 Business Risks

| Risk ID | Risk Description | Likelihood | Impact | Mitigation | Owner |
|---------|------------------|------------|--------|------------|-------|
| BUS-001 | Source websites block scraping | High | High | B2B partnerships, proxy rotation | BD Team |
| BUS-002 | Legal action from scraped sites | Low | Critical | Partnership agreements, legal review | Founder/Legal |
| BUS-003 | Internet disruption in Iran | Medium | High | Multi-region deployment, offline capabilities | DevOps |
| BUS-004 | Competitor copies model | Medium | Low | First-mover advantage, network effects | Founder |
| BUS-005 | User trust issues with new platform | High | High | Transparency, source attribution, reviews | Marketing |

### 7.3 Operational Risks

| Risk ID | Risk Description | Likelihood | Impact | Mitigation | Owner |
|---------|------------------|------------|--------|------------|-------|
| OPS-001 | Ingestion pipeline failure | Medium | High | Manual fallback, alerting | DevOps |
| OPS-002 | Database corruption | Low | Critical | Daily backups, point-in-time recovery | DevOps |
| OPS-003 | Staff turnover | Medium | Medium | Documentation, cross-training | Operations |
| OPS-004 | Free tier limits exceeded | Low | Medium | Monitor usage, budget alerts | Finance |

---

## 8. Incident Response Plan

### 8.1 Severity Levels

| Level | Description | Response Time | Example |
|-------|-------------|---------------|---------|
| **P0 - Critical** | Active exploitation, data breach | 1 hour | User PII exposed |
| **P1 - High** | System down, major feature broken | 4 hours | Unable to ingest prices |
| **P2 - Medium** | Minor bug, workaround available | 24 hours | UI rendering issue |
| **P3 - Low** | Cosmetic, non-urgent | Next sprint | Typo in text |

### 8.2 Response Procedures

```
Phase 1: Detection
  ├─ Monitoring alerts (UptimeRobot, custom health checks)
  ├─ User reports
  └─ Automated anomaly detection

Phase 2: Containment
  ├─ Isolate affected component
  ├─ Activate fallback systems
  └─ Notify incident commander

Phase 3: Investigation
  ├─ Collect logs and evidence
  ├─ Determine root cause
  └─ Assess scope of impact

Phase 4: Resolution
  ├─ Implement fix
  ├─ Verify fix in staging
  └─ Deploy to production

Phase 5: Post-Mortem
  ├─ Document timeline
  ├─ Identify improvements
  └─ Update runbooks
```

### 8.3 Communication Templates

**User Notification (Data Breach):**
```
Subject: Important Security Notice - PayaGostar Market

Dear user,

We are writing to inform you of a security incident affecting our platform.
On [DATE], we detected unauthorized access to certain user data.

Affected data: [SPECIFIC DATA TYPES]
Actions taken: [CONTAINMENT STEPS]
Recommended steps: [PASSWORD RESET, etc.]

For questions, contact: security@payagostar.com
```

---

## 9. Security Checklist

### 9.1 Pre-Launch Checklist

- [ ] SSL certificate configured and valid
- [ ] HSTS headers enabled
- [ ] Content Security Policy configured
- [ ] Rate limiting implemented on all endpoints
- [ ] Input validation on all user inputs
- [ ] CSRF protection on all forms
- [ ] Password hashing using bcrypt (cost ≥ 12)
- [ ] Database connections use SSL
- [ ] Error messages don't leak stack traces
- [ ] Debug mode disabled in production
- [ ] Security headers present (X-Frame-Options, X-Content-Type-Options, etc.)
- [ ] Logs don't contain sensitive data
- [ ] Backup strategy tested
- [ ] Incident response plan documented
- [ ] Enamad application initiated

### 9.2 Ongoing Security Tasks

| Task | Frequency | Owner |
|------|-----------|-------|
| Dependency vulnerability scan | Weekly | DevOps |
| Security log review | Daily | Admin |
| Penetration test | Quarterly | External |
| Backup restoration test | Monthly | DevOps |
| Access audit | Monthly | Admin |
| Security training | Quarterly | Operations |

---

## 10. Open Security Questions

| ID | Question | Decision Owner | Deadline |
|----|----------|----------------|----------|
| SQ-001 | Do we need a dedicated security person or can ops handle it? | Founder | Pre-launch |
| SQ-002 | What is our budget for security tools/services? | Founder | Pre-launch |
| SQ-003 | Should we bug bounty program post-launch? | Founder | Post-MVP decision |
| SQ-004 | Do we need SOC 2 or ISO 27001 certification? | Legal | Phase 2 decision |
| SQ-005 | How do we handle GDPR-like requests from Iranian users? | Legal | Pre-launch |

---

## 11. Next Steps

1. ✅ Security architecture defined
2. ⏳ Implement security checklist items
3. ⏳ Complete Enamad application process
4. ⏳ Draft Terms of Service and Privacy Policy
5. ⏳ Conduct initial security assessment
6. ⏳ Resolve open security questions (SQ-001 through SQ-005)

---

**Document Status**: DRAFT — Pending human review and approval  
**Next Document**: IMPLEMENTATION_PLAN.md

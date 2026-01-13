# Harvey.ai Security Reconnaissance Report

**Date:** January 13, 2026
**Classification:** Internal Security Audit
**Authorized by:** Gabriel Pereyra (CEO)

---

## Executive Summary

This passive reconnaissance audit of Harvey.ai's external attack surface was conducted using publicly available sources only (zero packets sent to production infrastructure). The audit identified **32 subdomains**, mapped the technology stack, documented API endpoints, and assessed the overall security posture.

**Key Finding:** Harvey demonstrates mature security practices with SOC 2 Type II, ISO 27001, and annual third-party penetration testing. No leaked credentials or critical exposures were identified through passive reconnaissance.

---

## 1. Subdomain Enumeration (Certificate Transparency)

### Discovered Subdomains (32 total)

| Subdomain | Purpose | Risk Assessment |
|-----------|---------|-----------------|
| `harvey.ai` | Main domain | Low |
| `www.harvey.ai` | Marketing site | Low |
| `app.harvey.ai` | Primary application | Medium - Primary attack surface |
| `api.harvey.ai` | US API endpoint | Medium - API security critical |
| `eu.api.harvey.ai` | EU API endpoint | Medium |
| `au.api.harvey.ai` | AU API endpoint | Medium |
| `eu.app.harvey.ai` | EU application | Medium |
| `au.app.harvey.ai` | AU application | Medium |
| `developers.harvey.ai` | Developer documentation | Low |
| `assets.harvey.ai` | Static assets | Low |
| `azure.app.harvey.ai` | Azure-specific deployment | Medium |
| `azure.assets.harvey.ai` | Azure assets | Low |
| `wordaddin.harvey.ai` | MS Word Add-in | Medium |
| `eu.wordaddin.harvey.ai` | EU Word Add-in | Medium |
| `au.wordaddin.harvey.ai` | AU Word Add-in | Medium |
| `help.harvey.ai` | Help center | Low |
| `eu.help.harvey.ai` | EU Help center | Low |
| `www.help.harvey.ai` | Help center (www) | Low |
| `www.eu.help.harvey.ai` | EU Help (www) | Low |
| `help-staging.harvey.ai` | **Staging environment** | **High - Potential testing ground** |
| `ping.harvey.ai` | Health check endpoint | Low |
| `eu.ping.harvey.ai` | EU Health check | Low |
| `au.ping.harvey.ai` | AU Health check | Low |
| `status.harvey.ai` | Status page | Low |
| `trust.harvey.ai` | Trust center (SafeBase) | Low |
| `security.harvey.ai` | Security portal | Low |
| `academy.harvey.ai` | Training portal | Low |
| `learn.harvey.ai` | Learning resources | Low |
| `go.harvey.ai` | URL shortener/redirects | Low |
| `info.harvey.ai` | Information portal | Low |
| `meta.harvey.ai` | Metadata service | Low |
| `outreach.harvey.ai` | Marketing outreach | Low |

### High-Interest Targets for Further Investigation

1. **`help-staging.harvey.ai`** - Staging environments often have relaxed security controls
2. **`api.harvey.ai`** / Regional variants - Primary API attack surface
3. **`wordaddin.harvey.ai`** - Office integration may have different auth model
4. **`azure.app.harvey.ai`** - May indicate multiple deployment paths

---

## 2. Infrastructure & Technology Stack

### Cloud Infrastructure

| Layer | Technology | Details |
|-------|------------|---------|
| **Primary Cloud** | Microsoft Azure | Multi-region deployment (US, EU, AU) |
| **Secondary Cloud** | AWS, Google Cloud | Used for specific services |
| **CDN/Hosting** | Vercel | Marketing site (www.harvey.ai) |
| **Blob Storage** | Vercel Storage | `*.public.blob.vercel-storage.com` |
| **Data Storage** | Azure Blob Storage | Customer data with BYOK |
| **Data Warehouse** | Snowflake | Telemetry and analytics |
| **Cache/Rate Limiting** | Redis | Distributed rate limiting system |
| **Container Orchestration** | Kubernetes | With admission controllers |

### Frontend Stack

| Component | Technology |
|-----------|------------|
| Framework | Next.js (React Server Components) |
| CMS | Sanity (headless) |
| Video | Mux Player |
| Animations | Rive |
| Analytics | Google Tag Manager (`GTM-KMXPZXTG`) |
| Performance | Vercel Speed Insights |
| Marketing | Marketo |
| Privacy | Transcend |

### Backend Architecture

- **Language:** Python (centralized model library)
- **API Pattern:** OpenAI API-compatible specification
- **Rate Limiting:** Redis-backed sliding-window token bucket algorithm
- **Proxy:** Thin proxy forwarding through Kubernetes cluster
- **GPU Infrastructure:** Dedicated capacity across 5+ regions

### AI/ML Stack

| Provider | Models |
|----------|--------|
| OpenAI (via Azure) | GPT-4, GPT-4 Turbo, o1-preview, o1-mini |
| Anthropic | Claude models |
| Google | Various models |

---

## 3. API Attack Surface

### Public API Endpoints

**Base URLs:**
- US: `https://api.harvey.ai`
- EU: `https://eu.api.harvey.ai`
- AU: `https://au.api.harvey.ai`

### Documented Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/whoami` | GET | Authentication test |
| `/api/v1/vault/workspace/projects` | GET | List projects |
| `/api/v1/vault/upload_files/{project_id}` | POST | File upload |
| `/api/v1/vault/get_metadata/{project_id}` | GET | Get metadata |
| `/api/v1/vault/delete_file/{file_id}` | DELETE | Delete file |
| `/api/v1/vault/delete_project/{project_id}` | DELETE | Delete project |

### API Security Characteristics

- **Authentication:** Bearer token (API key)
- **Rate Limiting:** 10 requests/minute (Vault endpoints)
- **Batch Limits:** 50 files per upload
- **Protocol:** HTTPS required (HTTP rejected)
- **File Types:** PDF, DOCX, XLSX, PPTX, TXT, CSV, RTF, EML, MSG, JPEG, PNG, TIFF

### Potential API Testing Vectors

1. Rate limit bypass attempts
2. File upload validation (malformed files, polyglots)
3. Path traversal in `file_paths` parameter
4. IDOR in project_id/file_id parameters
5. Authentication token enumeration
6. Regional endpoint consistency testing

---

## 4. Third-Party Services & Integrations

| Service | Purpose | Security Relevance |
|---------|---------|-------------------|
| Auth0 | Authentication | SSO/identity attack surface |
| OpenAI | AI models | Prompt injection vectors |
| Microsoft 365 | Office integration | OAuth/token handling |
| SharePoint | Document integration | Access control |
| SafeBase | Trust center | Security documentation |
| Ashby | Job portal | Employee enumeration |
| Marketo | Marketing | Potential phishing vectors |
| Sanity | CMS | Content injection if compromised |
| Snowflake | Data warehouse | Data exfiltration target |

---

## 5. GitHub / Open Source Presence

### Organization: [github.com/harveyai](https://github.com/harveyai)

| Repository | Stars | Language | Security Relevance |
|------------|-------|----------|-------------------|
| `biglaw-bench` | 105 | - | Benchmarking data, potential model insights |
| `deep-research-starter` | 5 | Python | OpenAI API patterns |
| `teams-ai` | 1 | C# | Microsoft Teams SDK fork |
| `pdfplumber` | - | Python | PDF parsing (archived) |
| `react-doc-viewer` | - | TypeScript | Document viewer (archived) |
| `Recognizers-Text` | - | C# | Microsoft library fork |

**Note:** Organization has no public members visible - good OPSEC practice.

---

## 6. Security Posture Assessment

### Compliance & Certifications

| Certification | Status | Auditor |
|--------------|--------|---------|
| SOC 2 Type II | Active | Schellman |
| ISO 27001 | Active | Schellman |
| ISO 27701 | Active | - |
| ISO 42001:2023 | Active | - (AI Management) |
| GDPR | Compliant | - |
| CCPA | Compliant | - |
| EU-US DPF | Certified | - |

### Third-Party Security Testing

| Firm | Service |
|------|---------|
| Schellman | Annual SOC 2/ISO audits |
| NCC Group | Penetration testing, red team |
| Bishop Fox | Penetration testing, security assessments |

### Security SLAs (from Security Addendum)

| Severity | Remediation Time |
|----------|-----------------|
| Critical | 7 days max |
| High | 30 days |
| Medium | 90 days |

### Security Controls Identified

- AES-256 encryption at rest
- TLS 1.2+ in transit
- FIDO2 hardware tokens for MFA
- Kubernetes admission controllers
- 2-party approval for system changes
- 24/7 SOC with 2B+ signals/day processed
- 48-hour breach notification SLA
- 1-year minimum log retention

---

## 7. Potential Attack Vectors (For Internal Testing)

### High Priority

1. **Staging Environment (`help-staging.harvey.ai`)**
   - Often has weaker security controls
   - May expose debug information
   - Possible test credentials

2. **API Authentication**
   - Token enumeration/brute force (with rate limiting)
   - JWT implementation if used
   - Session management

3. **File Upload Functionality**
   - Polyglot files
   - XXE via DOCX/XLSX
   - Path traversal
   - Malicious PDF parsing

4. **Word Add-in**
   - Office-specific auth flows
   - Local storage of credentials
   - Update mechanism

### Medium Priority

5. **GraphQL Introspection** (if used) - Common in modern stacks
6. **CORS Misconfiguration** - Cross-origin data access
7. **OAuth/SAML Flows** - Auth0 integration testing
8. **Regional Endpoint Differences** - US/EU/AU consistency

### Low Priority (Defense Validation)

9. **Prompt Injection** - AI-specific testing
10. **Rate Limit Bypass** - Redis implementation edge cases
11. **CDN Cache Poisoning** - Vercel/Azure CDN
12. **Subdomain Takeover** - Dangling DNS records

---

## 8. Recommendations for Next Phase

### Immediate Actions

1. **Validate staging environment security** - `help-staging.harvey.ai` should have equivalent production controls
2. **Review CT log monitoring** - Ensure alerting on new certificate issuance
3. **Audit third-party integrations** - Especially Auth0 and OpenAI API key management

### Active Testing (Requires Authorization)

1. Authenticated API penetration testing
2. Word Add-in security assessment
3. Full web application security assessment (OWASP Top 10)
4. Cloud configuration review (Azure/AWS/GCP)
5. Source code review of public repositories

### Continuous Monitoring

1. Subscribe to CT logs for `*.harvey.ai`
2. Monitor GitHub for accidental commits
3. Track new subdomain creation
4. Monitor security advisories for stack components

---

## 9. Data Sources Used

All information gathered from publicly available sources:

- Certificate Transparency logs (crt.sh)
- Public DNS records
- Company websites and documentation
- GitHub public repositories
- Job postings (Ashby)
- Trust center (SafeBase)
- Status page
- LinkedIn company page
- News articles and press releases
- Security blog posts

**No active scanning or intrusion attempts were made.**

---

## Appendix A: Raw Subdomain List

```
academy.harvey.ai
api.harvey.ai
app.harvey.ai
assets.harvey.ai
au.api.harvey.ai
au.app.harvey.ai
au.ping.harvey.ai
au.wordaddin.harvey.ai
azure.app.harvey.ai
azure.assets.harvey.ai
developers.harvey.ai
eu.api.harvey.ai
eu.app.harvey.ai
eu.help.harvey.ai
eu.ping.harvey.ai
eu.wordaddin.harvey.ai
go.harvey.ai
harvey.ai
help.harvey.ai
help-staging.harvey.ai
info.harvey.ai
learn.harvey.ai
meta.harvey.ai
outreach.harvey.ai
ping.harvey.ai
security.harvey.ai
status.harvey.ai
trust.harvey.ai
wordaddin.harvey.ai
www.eu.help.harvey.ai
www.harvey.ai
www.help.harvey.ai
```

---

## Appendix B: Key URLs

| Resource | URL |
|----------|-----|
| Main Site | https://www.harvey.ai |
| Developer Docs | https://developers.harvey.ai |
| Trust Center | https://trust.harvey.ai |
| Status Page | https://status.harvey.ai |
| Security Page | https://www.harvey.ai/security |
| GitHub | https://github.com/harveyai |
| Careers | https://jobs.ashbyhq.com/harvey |
| API (US) | https://api.harvey.ai |
| API (EU) | https://eu.api.harvey.ai |
| API (AU) | https://au.api.harvey.ai |

---

*Report generated by automated passive reconnaissance. All findings based on publicly available information.*

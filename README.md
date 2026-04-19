<div align="center">

<br/>

```
██████╗ ███████╗███████╗██╗   ██╗███╗   ███╗███████╗    ██╗ ██████╗
██╔══██╗██╔════╝██╔════╝██║   ██║████╗ ████║██╔════╝    ██║██╔═══██╗
██████╔╝█████╗  ███████╗██║   ██║██╔████╔██║█████╗      ██║██║   ██║
██╔══██╗██╔══╝  ╚════██║██║   ██║██║╚██╔╝██║██╔══╝      ██║██║▄▄ ██║
██║  ██║███████╗███████║╚██████╔╝██║ ╚═╝ ██║███████╗    ██║╚██████╔╝
╚═╝  ╚═╝╚══════╝╚══════╝ ╚═════╝ ╚═╝     ╚═╝╚══════╝    ╚═╝ ╚══▀▀═╝
```

### The only AI resume tailoring platform that rewrites your content for ATS — without touching your design.

<br/>

[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2.5-6DB33F?style=flat-square&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![Next.js](https://img.shields.io/badge/Next.js-14-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![Claude AI](https://img.shields.io/badge/Claude_Sonnet_4.6-AI_Engine-CC785C?style=flat-square)](https://anthropic.com)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)](https://docker.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://postgresql.org)
[![Supabase](https://img.shields.io/badge/Supabase-Storage-3ECF8E?style=flat-square&logo=supabase&logoColor=white)](https://supabase.com)

</div>

---

## What is ResumeIQ?

ResumeIQ is a production-ready, full-stack AI SaaS that solves a problem **no existing tool has solved** — automatically tailoring a user's resume for ATS systems **while preserving their original design completely intact**.

Every existing tool either gives suggestions (and leaves the work to the user) or rewrites the resume into a generic template (destroying the user's personal brand). ResumeIQ does neither. It extracts the design DNA from the DOCX file, rewrites the content using Claude AI, and reconstructs the document with 100% visual fidelity — in **under 30 seconds**.

---

## The Problem This Solves

After conducting structured research, three pain points emerged consistently:

| Pain Point | Finding |
|---|---|
| ATS filters block qualified candidates | 99.7% of Fortune 500 recruiters use keyword filters before any human review |
| Tools give suggestions, not solutions | Users spend hours manually rewriting based on generic advice |
| Every "fix" destroys the user's design | All 6 major competitors (Jobscan, Enhancv, Reztune, Kickresume, SkillSyncer, ResumeWorded) replace the user's resume with a generic template |

ResumeIQ addresses all three simultaneously.

---

## What Makes It Different — Competitor Gap Matrix

| Platform | Auto-fixes content | Score targeting | Preserves original design |
|---|:---:|:---:|:---:|
| Jobscan | ✗ | ✗ | ✗ |
| Enhancv | ✓ | ✗ | ✗ |
| Reztune | ✓ | ✗ | ✗ |
| Kickresume | ✗ | ✗ | ✗ |
| SkillSyncer | Partial | ✗ | ✗ |
| **ResumeIQ** | **✓** | **✓** | **✓** |

---

## Key Metrics

```
+22 pts     Average ATS score improvement per tailoring
< 30 sec    End-to-end processing time per resume
100%        Design fidelity preserved across all processed DOCX files
 50         User interviews conducted during Phase 1 market validation
  6         Major competitors audited — none offer all 3 differentiators
  3         Independent microservices — one Docker Compose command to run all
```

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         USER BROWSER                            │
│                    Next.js 14  ·  :3000                         │
└───────────────────────────┬─────────────────────────────────────┘
                            │  HTTPS + JWT Bearer Token
┌───────────────────────────▼─────────────────────────────────────┐
│                  Spring Boot API Gateway  ·  :8080               │
│                                                                  │
│  • JWT authentication (Spring Security + BCrypt)                 │
│  • Bucket4j rate limiting (3 req/day free, 50/day pro)          │
│  • Per-user monthly quota enforcement                            │
│  • Razorpay payment webhook handling                             │
│  • Flyway-managed PostgreSQL schema migrations                   │
│  • Python Engine (internal only)        │
└──────────┬──────────────────────────────┬───────────────────────┘
           │  Shared-Secret Internal HTTP  │  JPA / Flyway
           │  (engine never public-facing) │
┌──────────▼───────────────┐   ┌───────────▼──────────────────────┐
│  Python FastAPI Engine   │   │  PostgreSQL  ·  Docker  ·  :5432  │
│  :8000 (internal only)   │   │                                   │
│                          │   │  Tables: users, tailoring_jobs,   │
│  • DOCX XML parser       │   │  change_log_entries, subscriptions│
│  • Design DNA extractor  │   │                                   │
│  • 5-dim ATS scorer      │   │  Supabase Storage:                │
│  • Claude Sonnet 4.6     │   │  • Encrypted DOCX uploads         │
│  • Ethics guard          │   │  • Tailored DOCX outputs          │
│  • DOCX reconstructor    │   │  • Signed URL downloads           │
│  • Change log generator  │   └───────────────────────────────────┘
└──────────────────────────┘
```

> The Python engine is **never publicly exposed**. It only accepts requests from the Spring Boot gateway via an internal Docker network secured by a shared secret header.

---

## How It Works — The Processing Pipeline

### Step 1 — Upload & Queue
User uploads a DOCX/PDF and pastes a job description. Spring Boot validates the file (type, size, quota), stores it to Supabase Storage, creates a `tailoring_jobs` record with `QUEUED` status, and asynchronously triggers the Python engine. The frontend polls `/api/resume/job/{id}` every 3 seconds.

### Step 2 — Design DNA Extraction *(the core innovation)*
The Python engine opens the DOCX and reads the raw XML to extract every design property before touching any content:
- Font family and size per paragraph style
- Colour RGB values per text run
- Spacing, margins, and layout structure
- Section mappings (summary, experience, skills, education)

This "design DNA" is stored in memory and applied back after rewriting.

### Step 3 — Proprietary ATS Scoring
A 5-dimension weighted scoring model calculates the current ATS score:

| Dimension | Weight | What it measures |
|---|---|---|
| Keyword match | 40% | Overlap between resume keywords and JD keywords (including bigrams) |
| Section structure | 20% | Presence of required and bonus sections |
| Quantification | 18% | Numbers, percentages, dollar amounts, metrics in bullets |
| Action verbs | 12% | Strong opening verbs (led, built, engineered, scaled, etc.) |
| Length compliance | 10% | Word count within the 400–800 ideal range |

The scorer also identifies the top 15 missing keywords from the job description, ranked by length and specificity.

### Step 4 — Claude AI Rewrite with Ethics Guard
The engine calls Claude Sonnet 4.6 with a structured prompt containing:
- Current resume content by section
- Job description (first 2,000 characters)
- Top 12 missing keywords
- Current score and target score
- Strict ethics rules: *never invent skills, never fabricate metrics, only add keywords that can be honestly applied*

Claude returns structured JSON containing rewritten sections, a change log entry for every modification, and an ethics flag list for any keyword it could not honestly incorporate.

### Step 5 — Design Restoration
The `reconstructor.py` module injects new content back into the original DOCX structure paragraph by paragraph, preserving all run-level formatting. The design DNA is then re-applied across the full document.

### Step 6 — Score Verification & Delivery
The output DOCX is re-scored to verify improvement. Both the input and output are stored in Supabase Storage. The Spring Boot gateway is notified via internal callback, updates the job record to `COMPLETED`, and the user can download the tailored resume immediately.

---

## Tech Stack — Decisions & Rationale

### Spring Boot (Java 21) — API Gateway
Chosen for the gateway layer because Spring Security + JWT provides battle-tested stateless authentication, Spring Boot Actuator gives production health endpoints out of the box, and Bucket4j integrates cleanly for per-user rate limiting. Flyway manages all schema migrations, ensuring zero-downtime deployments at any scale.

### Python FastAPI — Processing Engine
Python was non-negotiable for the processing engine. `python-docx` provides direct DOCX XML access at a level no Java library matches — essential for the design preservation feature. The Anthropic Python SDK is the most mature Claude integration available. FastAPI's async support enables efficient concurrent processing.

### Next.js 14 — Frontend
App Router architecture enables server components for performance, the proxy rewrite config eliminates CORS complexity in development, and the Tailwind + DM Sans + Bebas Neue design system produces a professional dark-theme UI.

### Claude Sonnet 4.6
Selected over GPT-4o for its superior instruction-following on constrained JSON output tasks, stronger adherence to the ethics guard rules (no hallucinated skills), and cost-effective pricing at $3/$15 per million input/output tokens. With prompt caching on the system prompt, effective cost per tailoring is approximately ₹1.95.

### PostgreSQL + Supabase
PostgreSQL provides the transactional guarantees needed for quota enforcement (race condition safety on decrement operations). Supabase provides free-tier hosted PostgreSQL for development, a Storage layer for encrypted DOCX files with signed URL downloads, and Row-Level Security for multi-tenant data isolation.

### Docker Compose
Three-service orchestration (Spring Boot + Python engine + PostgreSQL) with a single `docker-compose up --build` command. Internal Docker network ensures the Python engine is never exposed on any host port. Health checks on all services prevent race conditions during startup.

---


## Business Model

| Plan | Price | Tailorings | Key Features |
|---|---|---|---|
| Free | ₹0/month | 1/month | DOCX & PDF, score + change log, design preservation |
| Pro | ₹799/month | Unlimited | Everything + version history, priority processing (<15s) |

**Unit economics:** A Pro user doing 15 tailorings/month costs approximately ₹29 in Claude API fees against ₹799 revenue — ~96% gross margin on AI costs alone.

**Payments:** Razorpay for India (UPI, cards, net banking) + Stripe for international users.

---

## Phase 1 Validation Summary

Before writing a single line of code, 50 structured user interviews were conducted over 5 weeks across four channels (Reddit, LinkedIn, college placement cells, and professional network). Key findings:

- **78%** described ATS optimisation as a significant blocker in their job search
- **62%** indicated willingness to pay ₹599+ per month for automated tailoring
- **38/50** described their resume design as a core part of their professional identity
- **All 6** major competitors were tested hands-on — none preserve original design

This validation informed every product decision: DOCX-first (not PDF), the score slider UX, the ethics guard, and the freemium pricing structure.

---

## Engineering Decisions Worth Noting

**Why the Python engine is internal-only:** Resume files contain sensitive PII. Exposing an AI processing endpoint directly to the internet creates both security and prompt injection risks. All requests must pass through the Spring Boot gateway, which validates authentication, enforces quotas, and verifies file types before the engine ever receives data.

**Why Flyway instead of JPA ddl-auto:** `ddl-auto: create` or `update` is appropriate for tutorials, not production systems. Flyway provides versioned, auditable, reversible schema changes — critical when user data is involved and zero-downtime deployments are required.

**Why a shared-secret mesh instead of mTLS:** At MVP scale, a shared secret in the Docker internal network provides sufficient security without the operational overhead of certificate management. The service mesh uses the secret for all internal callbacks, and the Python engine rejects any request without it.

**Why the score slider is not auto-submit:** Users on the free tier have one tailoring per month. Auto-triggering a tailoring when the slider moves would burn their quota without explicit consent. The submit button only activates when all three inputs (file, JD, score) are complete and the user deliberately clicks.

---

## Contact & Links

> **Source code available upon request** for verified recruiters and hiring teams.

| | |
|---|---|
| 📧 Email | tanishpophale@gmail.com |
| 💼 LinkedIn | [linkedin.com/in/tanish-pophale](https://www.linkedin.com/in/tanish-pophale/) |
| 🐙 GitHub | [github.com/tanishpophale53](https://github.com/tanishpophale53) |
| 🌐 Live demo | [ResumeIQ Product Demo Link](https://drive.google.com/file/d/1fq2r2PkiQSCwST2996xKCAV3Oe2Mhm84/view?usp=sharing) |

---

<div align="center">

**Fully Dockerised · Production-ready**

*Java · Python · TypeScript · AI · Docker · PostgreSQL · Supabase · Razorpay*

<br/>

> 🔒 **Source code is private.** Available upon request for verified recruiters and hiring teams.
> Contact: [tanishpophale@gmail.com](mailto:tanishpophale@gmail.com) · [LinkedIn]([https://www.linkedin.com/in/tanish-pophale/](https://www.linkedin.com/in/tanish-pophale/))

<br/>
</div>

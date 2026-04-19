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

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         USER BROWSER                            │
│                          Next.js 14                             │
└───────────────────────────┬─────────────────────────────────────┘
                            │  HTTPS + JWT Bearer Token
┌───────────────────────────▼─────────────────────────────────────┐
│                  Spring Boot API Gateway                        │
│                                                                 │
│  • JWT authentication (Spring Security + BCrypt)                │
│  • Bucket4j rate limiting (3 req/day free, 50/day pro)          │
│  • Per-user monthly quota enforcement                           │
│  • Razorpay payment webhook handling                            │
│  • Flyway-managed PostgreSQL schema migrations                  │
│  • Python Engine (internal only)                                │
└──────────┬──────────────────────────────┬───────────────────────┘
           │  Shared-Secret Internal HTTP  │  JPA / Flyway
           │  (engine never public-facing) │
┌──────────▼───────────────┐   ┌───────────▼──────────────────────┐
│  Python FastAPI Engine   │   │       PostgreSQL  ·  Docker      │
│      (internal only)     │   │                                  │
│                          │   │                                  │
│  • DOCX XML parser       │   │  Supabase Storage:               │
│  • Design DNA extractor  │   │  • Encrypted DOCX uploads        │
│  • 5-dim ATS scorer      │   │  • Tailored DOCX outputs         │
│  • Claude Sonnet 4.6     │   │  • Signed URL downloads          │
│  • Ethics guard          │   │                                  │
│  • DOCX reconstructor    │   └──────────────────────────────────┘
│  • Change log generator  │   
└──────────────────────────┘
```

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
The `reconstructor` module injects new content back into the original DOCX structure paragraph by paragraph, preserving all run-level formatting. The design DNA is then re-applied across the full document.

### Step 6 — Score Verification & Delivery
The output DOCX is re-scored to verify improvement. Both the input and output are stored in Supabase Storage. The Spring Boot gateway is notified via internal callback, updates the job record to `COMPLETED`, and the user can download the tailored resume immediately.

---

## Contact & Links

> **Source code is private.** Available upon request for verified recruiters and hiring teams.

| | |
|---|---|
| 📧 Email | tanishpophale@gmail.com |
| 💼 LinkedIn | [linkedin.com/in/tanish-pophale](https://www.linkedin.com/in/tanish-pophale/) |
| 🐙 GitHub | [github.com/tanishpophale53](https://github.com/tanishpophale53) |
| 🌐 Live demo | [ResumeIQ Product Demo Link](https://drive.google.com/file/d/1fq2r2PkiQSCwST2996xKCAV3Oe2Mhm84/view?usp=sharing) |

---

<div align="center">

**Fully Dockerised · Production-ready**


## 🎥 See ResumeIQ in Action

<p align="center">
  <a href="https://your-demo-link-here.com" target="_blank">
    <img
      src="https://your-thumbnail-image-link-here.com/resumeiq-demo-cover.png"
      alt="ResumeIQ Demo Preview"
      width="92%"
      style="border-radius: 12px;"
    />
  </a>
</p>

<p align="center">
  <a href="https://your-demo-link-here.com" target="_blank">
    <strong>▶ Watch the 60-second product demo</strong>
  </a>
  &nbsp;•&nbsp;
  <a href="https://your-video-file-or-drive-link-here.com" target="_blank">
    View full demo
  </a>
</p>

*Java · Python · TypeScript · AI · Docker · PostgreSQL · Supabase · Razorpay*

</div>

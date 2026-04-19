<div align="center">

# ResumeIQ

### Rewrite resumes for ATS — while preserving the original design.

<p>
  <a href="YOUR_DEMO_URL" target="_blank">
    <img src="YOUR_THUMBNAIL_URL" alt="ResumeIQ Demo Preview" width="92%" />
  </a>
</p>

<p>
  <a href="YOUR_DEMO_URL" target="_blank">
    <img src="https://img.shields.io/badge/Watch%20Live%20Demo-Open%20Now-111827?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch Live Demo" />
  </a>
  <a href="YOUR_DEMO_URL" target="_blank">
    <img src="https://img.shields.io/badge/Product%20Demo-View%20Walkthrough-2563EB?style=for-the-badge&logo=google-drive&logoColor=white" alt="Product Demo" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/Spring%20Boot-3.2.5-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Next.js-14-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Claude%20Sonnet%204.6-AI%20Engine-CC785C?style=flat-square" />
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
</p>

</div>

---

## Why ResumeIQ

Most resume tools stop at suggestions.  
Most rewrite tools destroy formatting.

**ResumeIQ does both jobs properly.**

It tailors resume content for ATS compatibility while preserving the original visual identity of the document. The result is a cleaner, stronger, job-ready resume without forcing users into a generic template.

---

## What It Does

ResumeIQ is a production-ready AI SaaS that:

- analyzes a resume against a job description
- identifies missing keywords and structural gaps
- rewrites content using AI with strict ethics rules
- reconstructs the document while preserving layout and styling
- verifies the improvement with a scoring engine
- delivers a tailored DOCX output in a streamlined flow

---

## Product Highlights

### Design-preserving rewrite engine
ResumeIQ extracts document styling before modifying content, so the final output keeps the original brand and layout intact.

### ATS-aware content optimization
The platform rewrites bullets and section content around relevance, clarity, action verbs, and keyword alignment.

### Honest AI guardrails
The engine is designed to improve wording without inventing experience, metrics, or qualifications.

### End-to-end workflow
From upload to final download, the entire process is automated and production-oriented.

---

## Features

| Feature | What it delivers |
|---|---|
| **Design DNA extraction** | Captures document structure, spacing, fonts, and formatting before rewriting |
| **ATS scoring engine** | Evaluates keyword match, structure, quantification, action verbs, and length |
| **AI rewrite pipeline** | Rewrites resume content section by section using structured prompts |
| **Ethics guard** | Prevents fabricated skills, false claims, and unrealistic metrics |
| **DOCX reconstruction** | Rebuilds the final document while preserving the original design |
| **Job gap analysis** | Detects missing keywords and highlights priority improvements |
| **Secure file handling** | Supports controlled storage, signed access, and private processing |
| **Quota and rate control** | Enforces daily usage limits and request throttling |
| **Async job flow** | Handles upload, processing, polling, and delivery cleanly |

---

## How It Works

### 1. Upload
The user uploads a resume and a job description.

### 2. Analyze
The backend validates the file, stores it securely, and creates a processing job.

### 3. Extract
The Python engine reads the DOCX structure and captures the styling data.

### 4. Rewrite
Claude AI rewrites the resume content with strict rules to maintain truthfulness.

### 5. Rebuild
The system reconstructs the document using the original layout and formatting.

### 6. Deliver
The tailored resume is rescored, saved, and made available for download.

---

## Architecture

```text
┌─────────────────────────────────────────────────────────────────┐
│                         USER BROWSER                            │
│                          Next.js 14                             │
└───────────────────────────┬─────────────────────────────────────┘
                            │ HTTPS + JWT
┌───────────────────────────▼─────────────────────────────────────┐
│                  Spring Boot API Gateway                        │
│                                                                 │
│  • JWT authentication                                           │
│  • Bucket4j rate limiting                                       │
│  • Monthly quota enforcement                                    │
│  • Razorpay webhook handling                                    │
│  • Flyway-managed PostgreSQL migrations                         │
│  • Internal Python engine trigger                               │
└──────────┬──────────────────────────────┬───────────────────────┘
           │ Internal HTTP                 │ JPA / Flyway
┌──────────▼───────────────┐   ┌───────────▼──────────────────────┐
│   Python FastAPI Engine  │   │            PostgreSQL            │
│     (internal only)      │   │                                  │
│                          │   │  Supabase Storage:               │
│  • DOCX XML parser       │   │  • encrypted uploads            │
│  • Design DNA extractor  │   │  • tailored outputs             │
│  • ATS scoring engine    │   │  • signed downloads             │
│  • Claude AI rewrite     │   │                                  │
│  • Ethics guard          │   └──────────────────────────────────┘
│  • DOCX reconstructor    │
└──────────────────────────┘

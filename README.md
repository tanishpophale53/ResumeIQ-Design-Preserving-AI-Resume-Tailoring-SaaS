<div align="center">

# ResumeIQ

### AI resume tailoring that rewrites your content for ATS — without changing your design.

<p>
  <a href="YOUR_DEMO_URL" target="_blank">
    <img src="YOUR_THUMBNAIL_URL" alt="ResumeIQ Demo" width="92%" />
  </a>
</p>

<p>
  <a href="YOUR_DEMO_URL" target="_blank">
    <img src="https://img.shields.io/badge/Watch%20Live%20Demo-Click%20Here-111827?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch Live Demo" />
  </a>
  <a href="YOUR_DEMO_URL" target="_blank">
    <img src="https://img.shields.io/badge/Open%20Product%20Demo-View%20Now-2563EB?style=for-the-badge&logo=google-drive&logoColor=white" alt="Open Product Demo" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/Spring%20Boot-3.2.5-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Next.js-14-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Claude_Sonnet_4.6-AI_Engine-CC785C?style=flat-square" />
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Supabase-Storage-3ECF8E?style=flat-square&logo=supabase&logoColor=white" />
</p>

</div>

---

## What is ResumeIQ?

ResumeIQ is a production-ready AI SaaS platform that tailors resumes for ATS systems while preserving the original document design.

Most tools either give suggestions or rebuild the resume into a generic template. ResumeIQ takes a different approach: it extracts the structure and styling of the uploaded DOCX file, rewrites the content using Claude AI, and reconstructs the document with the original visual identity intact.

The goal is simple: improve ATS alignment without sacrificing personal branding.

---

## Why ResumeIQ Exists

Job seekers often face the same three problems:

1. ATS filters reject strong candidates before a human even sees the resume.
2. Existing tools usually stop at advice instead of doing the work.
3. Manual fixes or template-based tools often destroy layout, styling, and identity.

ResumeIQ was built to solve all three in one flow.

---

## What Makes It Different

| Platform | Auto-fixes content | Score targeting | Preserves original design |
|---|:---:|:---:|:---:|
| Jobscan | ✗ | ✗ | ✗ |
| Enhancv | ✓ | ✗ | ✗ |
| Reztune | ✓ | ✗ | ✗ |
| Kickresume | ✗ | ✗ | ✗ |
| SkillSyncer | Partial | ✗ | ✗ |
| **ResumeIQ** | **✓** | **✓** | **✓** |

---

## Core Product Flow

### 1. Upload and queue
A user uploads a resume and job description. The backend validates file type, file size, and quota, then stores the file securely and creates a processing job.

### 2. Extract design DNA
The Python engine reads the DOCX structure directly and captures styling details such as:
- font family and size
- spacing and margins
- paragraph-level formatting
- run-level styling
- section structure and order

This allows the rewritten content to be re-applied without flattening the original design.

### 3. Score against the job description
The system evaluates the resume using a multi-factor ATS scoring model, including:
- keyword overlap
- section completeness
- quantification quality
- action verb strength
- length compliance

It also identifies the most relevant missing keywords from the job description.

### 4. Rewrite with an ethics guard
Claude AI rewrites the content using strict rules:
- do not invent experience
- do not fabricate metrics
- do not claim skills that are not supported
- only strengthen wording where it remains truthful

### 5. Reconstruct the document
The rewritten content is merged back into the original resume structure while preserving formatting as closely as possible.

### 6. Deliver the final output
The improved document is scored again, stored, and made available for download.

---

## System Architecture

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
│   Python FastAPI Engine  │   │        PostgreSQL               │
│     (internal only)      │   │                                  │
│                          │   │  Supabase Storage:               │
│  • DOCX XML parser       │   │  • encrypted uploads            │
│  • Design DNA extractor  │   │  • tailored outputs             │
│  • ATS scoring engine    │   │  • signed downloads             │
│  • Claude AI rewrite     │   │                                  │
│  • Ethics guard          │   └──────────────────────────────────┘
│  • DOCX reconstructor    │
└──────────────────────────┘

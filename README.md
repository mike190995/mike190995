<div align="center">

# Michael Gordon
### Chief Technology Officer & Principal Cloud Solutions Architect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com)
[![GitHub](https://img.shields.io/badge/GitHub-Portfolio-181717?style=flat-square&logo=github)](https://github.com/mike190995)
[![GCP](https://img.shields.io/badge/Google_Cloud-Certified_Architecture-4285F4?style=flat-square&logo=google-cloud)](https://cloud.google.com)
[![Docker](https://img.shields.io/badge/Containerization-Cloud_Run_Gen2-2496ED?style=flat-square&logo=docker)](https://cloud.google.com/run)

<p align="center">
  <b>10+ Years Architecting Resilient Cloud Infrastructure, High-Throughput Distributed Middleware & Full-Stack Digital Platforms.</b>
</p>

</div>

---

### Executive Overview

As a hands-on Chief Technology Officer and Cloud Architect, I design, modernize, and scale production systems that solve real-world latency, data consistency, and infrastructural constraints. My work focuses on **Google Cloud Platform (GCP)** serverless migrations, **event-driven distributed queueing**, **offline-first enterprise mobile systems**, and **pragmatic AI-native automation**.

Having built digital platforms across the Caribbean and international markets, I specialize in engineering systems that operate reliably under emerging-market infrastructure realities — including high-friction payment landscapes, intermittent mobile connectivity, and localized messaging-first customer engagement.

---

### Core Competencies & Architecture Matrix

| Architectural Domain | Technologies & Frameworks | Production Implementations |
| :--- | :--- | :--- |
| **Serverless & Cloud Infrastructure** | Google Cloud Run (Gen2), Cloud SQL (PostgreSQL/MySQL), Cloud Storage FUSE, Secret Manager, Cloud Build, Docker, Nginx, Terraform | Stateful-to-stateless enterprise migrations, least-privilege IAM security, containerized microservices, sub-second cold starts. |
| **Distributed Systems & Event Streaming** | Google Cloud Tasks, Memorystore (Redis), Webhook Ingress Gateways, Prisma ORM, PostgreSQL | Microservice decoupling, strict third-party API rate-limiting buffers (2–5 req/sec), distributed loop-prevention state hashes. |
| **Edge & Offline-First Engineering** | React, TypeScript, Capacitor Android (SDK 36), IndexedDB, Cloud Firestore, Sharp/Canvas WebP | Offline-first field custody applications, outbox sync reconcilers, client-side canvas rasterization bypassing 1MB document ceilings. |
| **Applied AI & Agentic Automation** | Google Vertex AI, Gemini 1.5/2.0 Flash & Pro, Gemini Vision, Firecrawl API, Python, Express | WhatsApp headless front-desk agents, multimodal invoice OCR intake pipelines, multi-stage corporate intelligence scrapers. |
| **High-Performance Frontend Systems** | React 19, TypeScript, Vite, Tailwind CSS v4, GSAP (ScrollTrigger), Lenis Smooth Scroll | Awwwards-tier interactive web platforms, 60fps micro-motion, single-column responsive collapse, zero-layout-shift UI. |

---

### Featured Flagship Repositories

#### 1. [Serverless WordPress on Google Cloud Run Gen2](https://github.com/mike190995/gcp-serverless-wordpress-cloudrun)
> **Domain:** Cloud Infrastructure & Legacy Modernization | **Stack:** Cloud Run Gen2, Cloud SQL Proxy, GCS FUSE, Secret Manager, PHP 8.2  
> Re-architected a legacy monolithic Bitnami Compute Engine VM into a stateless, autoscaling serverless container on GCP. Mounts Google Cloud Storage as a read-write FUSE volume for persistent media, with custom mu-plugin 302 redirects allowing 500MB+ video streaming without hitting Cloud Run's 32MB payload limit.

#### 2. [Distributed Retail Integration & Sync Engine](https://github.com/mike190995/cloudtasks-retail-sync-engine)
> **Domain:** Distributed Systems & Microservices | **Stack:** Google Cloud Tasks, Memorystore (Redis), Cloud SQL (PostgreSQL), Prisma, TypeScript  
> High-reliability headless commerce middleware bridging Lightspeed Retail POS and WooCommerce. Solves webhook echo loops via Redis state hashing and uses Google Cloud Tasks as a distributed rate-limiting buffer to respect strict third-party API quotas.

#### 3. [Meridian: Offline-First B2B Commerce & Field Custody PWA](https://github.com/mike190995/meridian-b2b-field-commerce)
> **Domain:** Offline-First Mobile & Multimodal AI | **Stack:** React, Capacitor Android (SDK 36), Cloud Firestore, Gemini Vision, PDF.js  
> Multi-tenant wholesale field application built for Caribbean distribution (`TTD`, `USD`, `GYD`, `XCD`). Solves Firestore's 1 MiB document limit via on-device canvas WebP compression and implements client-side PDF rasterization to run lightweight Gemini Vision multimodal invoice intake.

#### 4. [Closr: Event-Driven Agentic CRM](https://github.com/mike190995/closr-agentic-crm)
> **Domain:** Applied Generative AI & Event Streaming | **Stack:** Vertex AI, Gemini LLM, BigQuery, Google Cloud Run, Meta Webhooks  
> AI-native CRM platform ingesting WhatsApp and Instagram webhooks into Cloud Run, routing conversational deal signals to Vertex AI tool-calling agents, and streaming analytics directly into BigQuery.

#### 5. [The Helm: Headless WhatsApp Front Desk Agent](https://github.com/mike190995/the-helm)
> **Domain:** Headless Conversational Microservices | **Stack:** Python, FastAPI/Flask, Docker, WhatsApp Cloud API  
> Autonomous front-desk service operating natively inside WhatsApp—the primary communication channel in the Caribbean. Handles 24/7 client booking intake, service inquiries, and intelligent ticket routing to human staff.

#### 6. [The Nook: Frictionless Digital Storefront](https://github.com/mike190995/the-nook)
> **Domain:** Emerging Market E-Commerce | **Stack:** Nginx, Docker, Google Cloud Run, Google Apps Script  
> Solves Caribbean payment gateway adoption barriers by delivering an instant digital catalog on Cloud Run with direct WhatsApp order generation, cash-on-delivery, and bank transfer settlement.

---

#### 7. [Autonomous Multi-Agent Content Pipeline](https://github.com/mike190995/autonomous-content-pipeline)
> **Domain:** Applied Generative AI & Video Automation | **Stack:** Python, Remotion (React), Google Cloud TTS, ElevenLabs, EBU R128  
> Autonomous multi-agent media production engine integrating YouTube social listening with quantitative outlier velocity scoring, triple-hook angle scripting, and automated Remotion video assembly with broadcast loudness normalization (-14 LUFS).

#### 8. [Firecrawl Corporate Intelligence Engine](https://github.com/mike190995/firecrawl-corporate-intelligence)
> **Domain:** Data Intelligence & Automated Executive Discovery | **Stack:** Python 3.11, Firecrawl API, Crawl4AI Async, Pydantic v2, Rich  
> Autonomous B2B executive enrichment engine combining Firecrawl API and token-free Crawl4AI headless browsing. Features an 8-tier seniority hierarchy scoring algorithm, regional WhatsApp link normalizers (`wa.me/1868`), and marketing tech-stack fingerprinting (Meta Pixel, GA4, CMS).

#### 9. [Phygital Cohort LMS: Zero-Trust Hardware-Bound LMS](https://github.com/mike190995/phygital-cohort-lms)
> **Domain:** Zero-Trust Security & Regulated Technical EdTech | **Stack:** Node.js, Express, React 19, Firebase Firestore / Functions, Web NFC API  
> Physical-digital hybrid LMS engineered for high-consequence vocational certifications. Enforces Zero-Trust Three-Fold Authentication (physical NFC smartcard UID taps + browser hardware fingerprint binding + ephemeral session cookies) to eliminate proxy attendance and exam fraud.

#### 10. [Argon Design System & Motion Engineering Showcase](https://github.com/mike190995/argon-design-system)
> **Domain:** Design Engineering & High-Performance UI | **Stack:** React 19, Tailwind CSS v4, Motion 12, GSAP ScrollTrigger, Vite 6  
> Anti-generic editorial design system showcasing systemic Z-index scale rationing, calibrated taste dials (variance 9/10, motion 9/10), spring micro-interactions, velocity-aware critique stacking, and Web Audio spatial frequency synthesizers.

---
### Technical Leadership & Engineering Values

- **Pragmatic Architecture Over Resume-Driven Development:** Choose the simplest architecture that completely solves the operational problem. Use serverless managed services to eliminate DevOps overhead.
- **Zero-Trust Security by Default:** Enforce least-privilege service accounts, isolate secrets in Google Secret Manager, and prevent plain-text credentials in container images or repositories.
- **Resilience Under Constraint:** Design systems that degrade gracefully under poor network conditions, API rate limits, and third-party service outages.

---

<div align="center">
  <sub>Engineered with precision. Available for strategic advisory, cloud modernization, and principal architecture consulting.</sub>
</div>


# Beverage Distribution Operations & Automated Lead Intelligence Platform

A full-stack B2B beverage distribution, order orchestration, and automated lead-sourcing engine built to eliminate manual prospecting and streamline high-volume wholesale operations. 

By pairing an automated **Playwright** web-scraping pipeline with a centralized **Next.js 14**, **TypeScript**, and **PostgreSQL** operational hub, this platform bridges the gap between raw local market discovery (Google Maps, business directories) and end-to-end revenue execution—covering lead validation, CRM pipelines, carton order fulfillment, receivables tracking, delivery routing, and WhatsApp-assisted customer retention.

---

## Engineering Highlights & System Design

- **Resilient Browser Automation & Data Extraction (`Playwright`)**: Engineered headless Chromium scraping workers capable of navigating dynamic DOM structures, handling infinite scroll/pagination, and extracting structured B2B outlet metadata (business names, categories, phone numbers, and geolocation details) from Google Maps and online business directories.
- **Data Integrity & Ingestion Pipeline (`Zod` + `Prisma`)**: Built strict runtime schema validation and deduplication logic to normalize phone formats, sanitize scraped records, and prevent dirty data from entering the PostgreSQL database.
- **End-to-End Commercial Operations Engine**: Designed a relational data model supporting multi-stage lead conversion, outlet relationship tracking (gyms, lounges, event planners, retail), carton inventory allocation, partial/full payment reconciliation, and route-based delivery planning.
- **Event-Driven Follow-Up & Retention Workflows**: Implemented scheduled cron jobs and WhatsApp Web integration to automate restock reminders, order confirmations, and overdue invoice nudges based on customer purchasing cadence.
- **Production-Ready Security Posture**: Enforced fail-closed cron endpoint authorization, strict environment isolation for persistent browser/WhatsApp sessions, input validation across all API boundaries, and rate limiting.

---

## Core Product Workflows

| Module | Key Capabilities |
| :--- | :--- |
| **Automated Lead Discovery** | Targeted directory crawling (Google Maps, business libraries), structured field extraction, and automated deduplication. |
| **Prospect & Account CRM** | Lead qualification pipelines, outlet segmentation, interaction logs, and customer lifecycle history. |
| **Order & Carton Management** | Rapid order creation, stock allocation, fulfillment status transitions, and delivery scheduling. |
| **Payments & Receivables** | Multi-tranche payment logging, real-time balance tracking, and outstanding debt visibility. |
| **Delivery & Route Planning** | Territory-grouped dispatch planning optimized for commercial distribution hubs. |
| **WhatsApp Operations** | Templated, consent-driven operational messaging for order updates, payment reminders, and restock follow-ups. |

---

## Architecture & Data Flow

```text
┌───────────────────────────┐      ┌──────────────────────────┐      ┌──────────────────────────┐
│   Target Directories      │      │   Playwright Scraper     │      │   Validation & Storage   │
│  (Google Maps, Business   │ ───▶ │  Headless Chromium       │ ───▶ │  Zod Schemas + Dedupe    │
│   Listings & Libraries)   │      │  DOM Parsing & Paging    │      │  PostgreSQL + Prisma ORM │
└───────────────────────────┘      └──────────────────────────┘      └────────────┬─────────────┘
                                                                                  │
┌───────────────────────────┐      ┌──────────────────────────┐                   │
│   Automated Outreach      │      │   Operations Workspace   │                   │
│  Scheduled Cron Jobs      │ ◀─── │  Next.js 14 App Router   │ ◀─────────────────┘
│  WhatsApp Web Integration │      │  CRM, Orders & Ledger    │
└───────────────────────────┘      └──────────────────────────┘

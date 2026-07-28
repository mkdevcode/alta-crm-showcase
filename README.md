# ALTA CRM

Role-based CRM for real estate agencies — manage property listings with granular staff/admin visibility control, lead-to-deal pipelines, and a public agency website, all in one system.

🔗 **Live Demo:** https://alta-crm-ashy.vercel.app

🔑 **Instant Demo Access (Admin Role):**

- **Email:** `sophia.admin@alta-crm.local`
- **Password:** `AltaDemo123!`

> **Note:** This is a showcase repository. Full source code is kept in a private repository for commercial protection. Full source code access or live screen-share walkthrough is available upon request — feel free to reach out via contacts below.

---

## Screenshots

![Dashboard](screenshots/05.jpg)
![Role-based access](screenshots/11.jpg)
![Property catalog](screenshots/08.jpg)

📌 **[View Full Screenshot Gallery](docs/gallery.md)**

---

## Problem & Solution

### Problem

Real estate agencies managing multi-unit developments (apartment complexes, buildings with several similar floors/units) struggle to keep their public website clean while tracking exact inventory internally. A single public listing often hides several real variants — different floors, prices, or availability — leading to duplicate listings and stale inventory.

### Solution

ALTA CRM separates the public-facing "showcase" listing from the internal "hidden unit" records behind it, so the website stays simple while the CRM tracks exact inventory. Role-based access (Manager / Director / Admin) keeps each team member focused on their part of the pipeline — from lead intake through deal closure — with built-in safeguards like required primary-property selection before closing a deal and automatic flags when the last unit under a listing sells.

---

## Architecture

![Architecture](docs/architecture.png)

---

## Key Features

- **Role-Based Access Control (RBAC):** Manager, Director, and Admin each see a tailored slice of the system, matched to their permissions.
- **Showcase / Hidden-Unit Modeling:** A single public listing represents several real internal units (floors, prices, status), tracking exact inventory per deal.
- **Full Lead-to-Deal Pipeline:** Inquiry → Lead → Deal → Closed/Lost with follow-up tracking, bulk actions, and saved views.
- **Staff Onboarding Documentation:** Ships with a complete role & workflow guide written for actual team training.
- **Performance Optimized:** Exceptional Lighthouse scores and instant SSR response times.

📖 **[Read the full Role & Workflow Guide](docs/role-workflow-guide.md)** — covers every role's responsibilities, property/showcase logic, step-by-step workflows, and training scenarios.

---

## Tech Stack & Architecture Highlights

- **Framework:** Next.js 16 (App Router, Server Actions)
- **Frontend:** React 19, TypeScript, Tailwind CSS v4
- **Database & ORM:** PostgreSQL (Neon Serverless), Drizzle ORM
- **Authentication:** NextAuth v5 (Auth.js) with RBAC strategy
- **Deployment:** Vercel

---

---

## 📬 Contact & Inquiries

- **Primary Contact:** Please respond via the platform/email where this profile link was shared.
- **Telegram:** `mkdevcode` _(search in Telegram)_
- **Discord:** `mkdevcode`
- **Email:** `mkdevcode [at] gmail.com`

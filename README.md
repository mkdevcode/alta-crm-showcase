# ALTA CRM

Role-based CRM for real estate agencies — manage property listings with
granular staff/admin visibility control, lead-to-deal pipelines, and a
public agency website, all in one system.

🔗 **Live demo:** https://alta-crm-ashy.vercel.app

> **Note:** This is a showcase repository. Full source code is private and
> available on request for serious hiring/collaboration inquiries — open an issue in this repo or reach out via my GitHub profile.

---

## Screenshots

![Dashboard](screenshots/05.jpg)
![Role-based access](screenshots/11.jpg)
![Property catalog](screenshots/08.jpg)

## More screenshots in [docs/gallery.md](docs/gallery.md).

## Problem

Real estate agencies managing multi-unit developments (apartment complexes, buildings with several similar floors/units) struggle to keep their public website clean while tracking exact inventory internally. A single public listing often hides several real variants — different floors, prices, or availability — and without clear structure, teams lose track of which specific unit a client is buying, leading to duplicate listings, stale inventory, and deals closed against the wrong record.

## Solution

ALTA CRM separates the public-facing "showcase" listing from the internal "hidden unit" records behind it, so the website stays simple while the CRM tracks exact inventory. Role-based access (Manager / Director / Admin) keeps each team member focused on their part of the pipeline — from lead intake through deal closure — with built-in safeguards like required primary-property selection before closing a deal and automatic flags when the last unit under a listing sells.

---

## Architecture

![Architecture](docs/architecture.png)

---

## Key Features

- **Role-based access** — Manager, Director, and Admin each see a different
  slice of the system, matched to what they're actually responsible for
- **Showcase / hidden-unit modeling** — a single public listing can represent
  several real internal units (different floors, prices, availability),
  with the CRM tracking exactly which one a deal is tied to
- **Full lead-to-deal pipeline** — inquiry → lead → deal → closed/lost, with
  follow-up tracking, bulk actions, and saved views
- **Staff onboarding documentation** — the project ships with a full
  role & workflow guide, written for real team training, not just for show
- Strong Lighthouse performance scores

📖 **[Read the full Role & Workflow Guide](docs/role-workflow-guide.md)** —
covers every role's responsibilities, the property/showcase/hidden-unit
logic, step-by-step workflows, training scenarios, and common mistakes to
avoid. This is the same documentation used to onboard real users, adapted
for public reading.

---

## Tech Stack

Next.js 16 · React 19 · TypeScript · Tailwind CSS v4 · Drizzle ORM ·
PostgreSQL (Neon) · NextAuth v5 · Vercel

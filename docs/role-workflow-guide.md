# ALTA CRM — Role & Workflow Guide

Role-based CRM + admin dashboard for real estate agencies. Manages leads, deals,
properties, and the public agency website from a single system.

> This document describes the business logic and user workflows of the demo
> project. Environment configuration and access credentials are intentionally
> omitted — available on request for serious hiring/collaboration inquiries.

---

## 1. System Overview

The CRM is built for a real estate agency or sales team handling client
inquiries, property listings, and deals.

The system combines:
- a **public website** with property listings,
- an **internal CRM** for processing inquiries, managing leads and deals,
  assigning managers, and controlling publication of listings and internal
  ("hidden") property records.

**Core workflow:**
`Client inquiry → Lead processing → Property matching → Deal → Closed / Lost`

The CRM isn't just a data store — it enforces accountability: who owns the
client, which property they're interested in, what stage the deal is at,
when the next contact is due, and exactly which unit is being sold.

---

## 2. Roles & Permissions

### Manager
Works directly with clients.
- Opens new leads and contacts clients
- Updates lead/deal status and sets the next follow-up
- Attaches properties to a lead/deal and selects the **primary property**
- Converts a lead into a deal and closes it
- Uses **Similar Variants** to offer alternatives

**Focus:** move the client from inquiry to closed deal, with the correct
property recorded.

### Director
Oversight and pipeline control role.
- Monitors overall pipeline health and active deals
- Reviews manager performance and stalled deals
- Checks linked properties and remaining hidden-unit inventory
- Tracks closed and lost deals

**Focus:** visibility into the sales pipeline and data quality control.

### Admin
Manages the property catalog and site publication.
- Creates properties, showcase listings, and hidden units
- Sets unit number, floor, and publication status
- Handles pending publication reviews
- Manages draft / archived / sold states

**Focus:** maintain a correct catalog structure and control what is publicly
visible on the site.

---

## 3. Core Entities

| Entity | Meaning |
|---|---|
| **Lead** | A client inquiry — the start of client engagement |
| **Deal** | Active work toward a purchase/rental once a lead moves past initial inquiry |
| **Property** | A real estate unit: apartment, house, villa, commercial space, etc. |
| **Origin property** | The property a client first inquired about (not necessarily the final one) |
| **Attached property** | Any property linked to a lead/deal (multiple allowed) |
| **Primary property** | The one property currently being pursued — required before closing a deal |
| **Showcase property** | The public-facing listing shown on the website |
| **Hidden unit** | An internal CRM record representing one specific unit behind a showcase (e.g. a specific floor/apartment) |
| **Similar variants** | A list of comparable properties, used to suggest alternatives |

---

## 4. Property Logic

- **Standalone property** — a unique object with no duplicate units (a house,
  a one-off commercial space).
- **Showcase property** — used when several similar real units exist behind
  one public listing (e.g. apartments in the same building, similar floor
  plans on different floors).
- **Hidden units** are created when one public listing actually represents
  several internal variants — different floors, unit numbers, sizes, prices,
  availability, or handover dates.
- The website answers *"what can we offer the client?"* — the CRM answers
  *"which exact unit are we working on?"*
- Identical variants aren't published separately: one showcase listing on the
  site, specific hidden units inside the CRM. This avoids duplicate listings
  and content-maintenance overhead.

---

## 5. Manager Workflow

**Opening a lead:** go to Leads → filter (status / manager / date / source /
property) → open the card → review contact info, origin property, status,
notes, and activity history.

**Updating status:** update after every client contact, add a note, and set
the next follow-up — status should reflect the real conversation, not be
left stale.

**Setting next follow-up:** a concrete next action with date/time, e.g.
*"Call the client May 22 at 11:00, confirm decision on unit A1203."*

**Attaching a property:** if the client picked a specific apartment or floor,
attach the **hidden unit**, not just the showcase listing.

**Choosing the primary property:** must be set before closing a deal.
Example: client chose apartment A1203 on floor 12 → primary property =
hidden unit A1203 (not the showcase listing).

**Using Similar Variants:** useful when price doesn't fit, a different floor
is needed, or the chosen unit is already reserved. Never offer a **Sold**
unit as available.

**Closing a deal correctly:**
1. Confirm primary property is set (and is the specific hidden unit if
   applicable — check unit number/floor).
2. Update deal status to `DEAL_CLOSED`.
3. Update the property status to `Sold`.
4. Confirm the unit is removed from active circulation.

A deal is closed against a specific unit, never against the general showcase
listing.

**Manager must never:**
- Close a deal against a showcase listing when the client bought a hidden unit
- Leave a deal without a primary property
- Ignore follow-ups or leave a lead in `NEW` after contact
- Offer a `Sold` property
- Confuse origin property with primary property
- Change site publication (that's Admin's responsibility)

---

## 6. Director Workflow

Reviews: new leads, active deals, deals missing a follow-up or primary
property, stalled deals, manager workload, closed/lost deals, reserved
properties, remaining hidden-unit inventory, and Similar Variants for key
listings.

**Checking linked properties:** confirms deals are tied to the correct hidden
unit (not just the showcase) when a client is buying a specific unit in a
building.

**Tracking similar variants:** checks for available alternatives, flags any
manager offering a sold unit, and identifies showcases running low on
inventory that may need admin review soon.

---

## 7. Admin Workflow

**Creating a property:** fill in name, type, location, price, area,
description, images, and status. Decide the type: standalone, showcase, or
hidden unit.

**Creating a showcase:** define it as the public listing, fill in
client-facing details (name, description, price range, features, images,
location, highlights), publish when ready, and link hidden units to it. A
showcase doesn't need to expose every internal unit's details.

**Creating a hidden unit:** open the parent showcase, add a new unit with
number, floor, price, area, status, and features. Confirm it's *not*
published separately on the site but *is* selectable by managers in the CRM.

**Managing publication:** standalone and showcase properties are typically
published; hidden units, drafts, archived, and sold objects typically are
not. Check title, description, price, images, status, location, and
features, and confirm no duplicates exist.

**Handling pending publication review:** triggered most often when the last
available hidden unit under a showcase is sold. Admin reviews and decides:
keep the showcase published (as a marketing page), unpublish, move to draft,
archive, update the description, or add new units.

---

## 8. Training Scenarios

**1 — New lead from the website:** a lead is created with status `NEW` and
an origin property. Manager contacts the client, updates status to
`CONTACTED`, sets a follow-up, and moves the lead forward if interest holds.

**2 — Client picks a specific floor:** open the lead → check origin property
→ find the matching hidden unit (e.g. unit A1203, floor 12) → attach it →
set it as primary property → continue work against that specific unit.

**3 — Manager moves a deal to a hidden unit:** attach the hidden unit, make
it primary, optionally keep the showcase as origin property, update deal
status, and log the change in the activity log.

**4 — Deal closed successfully:** confirm primary property = the correct
hidden unit, set deal status to `DEAL_CLOSED`, set unit status to `Sold`,
and confirm it's no longer offered.

**5 — Last hidden unit sold:** the unit becomes `Sold`; the showcase does
**not** auto-unpublish — it's flagged for `pending publication review` so
Admin can decide manually (the showcase may continue as a marketing page
while new units are added later).

**6 — Admin resolves a publication review:** open the showcase, check all
hidden units, confirm none remain available, then choose: unpublish, keep
published, update copy, add new units, move to draft, or archive.

**7 — Director reviews inventory:** review showcases with hidden units,
check Available/Reserved/Sold counts, review Similar Variants for key
listings, and flag deals without a primary property or tied to a sold unit.

---

## 9. Common Mistakes

1. **Closing a deal against the showcase instead of the hidden unit** —
   breaks inventory accuracy and reporting.
2. **Missing primary property** — makes it unclear what's actually being
   sold and complicates pipeline analysis.
3. **Misunderstanding showcase vs. unit** — a showcase is a public listing,
   not a specific apartment; the specific apartment may be a hidden unit
   inside it.
4. **Confusing site content with CRM content** — not everything in the CRM
   should be visible on the site.
5. **Sold property left active** — must be marked `Sold` immediately, or it
   risks being re-offered to another client.
6. **Not using Similar Variants** — missed opportunity to retain a client
   when the primary option doesn't fit.
7. **Publishing a hidden unit separately** — creates a duplicated,
   confusing public catalog.

---

## 10. Quick Reference

```
Lead → Deal → Property → Closed / Lost
```

- **Lead** — client inquiry
- **Deal** — active sales work
- **Property** — a real estate object
- **Showcase** — public listing on the site
- **Hidden unit** — a specific internal unit
- **Primary property** — the one object the deal is actually about

**Golden rules:**
- A deal can't be closed without a primary property.
- If the client is buying a specific unit, close against the hidden unit.
- A sold unit can never be offered again.
- When the last hidden unit under a showcase sells, the showcase goes to
  admin review — it doesn't disappear automatically.
- Similar Variants exist to keep a client from being lost when their first
  choice doesn't work out.

---

## 11. Product Structure (from project README)

ALTA CRM is a demo real estate website and CRM/admin dashboard, built as a
working foundation for a real estate agency or service business. It includes
a public website, a protected CRM area, seed/demo data, user roles, and
PostgreSQL-backed workflows.

The project consists of two main parts:

**Public website** — presents the agency, its listings, and collects client
inquiries: Home, About, Properties catalog, Property detail pages, Gallery,
Blog, and Contact. A submission from the contact form isn't just a message —
it creates a new lead inside the CRM, which the team then works through the
standard pipeline.

**Protected CRM area** — authenticated, role-based access to Leads, Deals,
Properties, Managers, and Settings. Available sections depend on the logged
-in user's role.

---

## 12. Extended Features (from README)

**Leads workspace:** supports more than browsing — list view, filters, saved
views, quick edits, bulk updates, export, and a detail page with timeline,
notes, priority, status, assignee, next step, tags, and property links. Next
step should be a concrete action ("Send 3 alternative units by Friday")
rather than a vague note ("Follow up later"). Bulk updates apply changes
(assignee, status, tags) across several leads at once; exports are typically
filtered/scoped via a saved view first.

**Properties management:** creation, editing, archive/restore, delete
protection, publication review, and country management.
- *Archive/restore* — remove a property from active circulation while
  preserving its history, and bring it back when needed.
- *Delete protection* — a property linked to leads, deals, activity history,
  or publications can't be deleted without review; archiving is the safe
  default instead.
- *Country management* — supports agencies operating across multiple
  countries, keeping the catalog and site filters organized.

**Manager administration:** create, update, deactivate, and reactivate
manager accounts, with reassignment handling for any leads/deals still
attached to a deactivated account.

**Settings:** current-user password changes and public feature-card
location configuration (which affects how listings/highlights are surfaced
on the public site).

---

## 13. Image Management (current state & production roadmap)

The demo version stores images as local public assets — a reasonable
approach for a portfolio/demo project since it keeps the setup simple and
predictable without a separate media infrastructure.

**Before a production rollout, the following should be defined:**
- storage: local server storage vs. an external media service
- provider: e.g. S3, Cloudinary, or UploadThing
- how an Admin uploads, replaces, deletes, and reorders property galleries
  from within the CRM (not by touching project files directly)
- validation rules for uploads (file type, size, dimensions, naming)
- CDN, backup, and deployment handling for uploaded media
- upload UX: preview states, progress, empty states, error handling

**Recommended production approach:** external media storage (Cloudinary/S3/
UploadThing), storing URL + public ID + alt text + sort order + property
link in the database, with upload/reorder handled through the CRM interface
rather than the codebase.

---

## 14. Notes for Client Work

ALTA CRM is a working demo foundation, not a one-size-fits-all CRM product.
Before deployment for a real client, the following should be adapted:

- business-specific fields and terminology
- role and permission rules
- lead stages and deal pipeline structure
- branding and UI adjustments
- dashboards and reporting
- deployment setup
- integrations (email, WhatsApp, Telegram, payments, or other third-party
  services)
- security requirements and backup strategy
- the client's exact operational workflow

The current system is a strong, demonstrated foundation — but the
production version should be tailored to the client's real roles, sales
stages, fields, notifications, and access rules.

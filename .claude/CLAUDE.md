# Helen Suter Studio — Project Context

**Workspace project page:** `../_workspace/projects/helensuter-studio.md`
**GitHub:** `Kasimirsuterwinter/helensuter-studio`
**Live site to migrate from:** `helensuter.studio`

---

## What this project is

A new Payload CMS + Next.js website for Helen Suter, the sculptor and visual artist.
This replaces / migrates the existing site at `helensuter.studio`.

Helen Suter is a sculptor based in New York (born in Bern, Switzerland, raised in Peru,
Switzerland, and South Africa). MFA in sculpture from Michaelis School of Fine Art, UCT.
Work shown in 80+ museums, galleries, and non-traditional venues internationally.
She also has a jewelry line (sold online via `jewelry.helensuter.studio` and in Hudson Valley boutiques).

---

## Planned stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 15 |
| CMS | Payload CMS v3 |
| Database | PostgreSQL |
| Hosting | Coolify |
| Language support | English (Swedish TBD) |

Consistent with the workspace pattern used in Massvis and Parti-Design-Website.

---

## Existing site structure (helensuter.studio)

- **Home** — landing page
- **Artwork** — portfolio / gallery of sculpture, objects, installations, fabric work
- **About** — artist bio and background
- **Reviews** — critical reviews / press
- **Shop** — links to jewelry shop (`jewelry.helensuter.studio`)

---

## Migration goals

- Preserve the existing content (artwork portfolio, bio, reviews)
- Rebuild in Payload CMS + Next.js so Helen or Kasimir can manage content
- Keep visual design consistent with the existing site aesthetic
- Connect to the jewelry shop (`helensuter-jewelry` repo) where relevant

---

## First session tasks

Before starting development, do the following:

1. **Audit the live site** — fetch `helensuter.studio` to understand the full layout,
   design system (colors, fonts, spacing), and all content. Use WebFetch.
2. **Check for an existing repo** — Helen's site may already have a source repo somewhere.
   Ask Kasimir if there is one before building from scratch.
3. **Scaffold Payload CMS + Next.js** — use the official Payload CMS `create-payload-app`
   template. The workspace already uses this stack (see Massvis, Parti-Design-Website).
4. **Define content models** in Payload:
   - `Artwork` collection (title, images, medium, dimensions, year, description, series)
   - `Series` or `Category` collection for grouping artworks
   - `Review` collection (quote, publication, author, date)
   - `Page` collection or globals for Home, About content
5. **Set up Coolify deployment** once the scaffold is ready.

---

## Key contacts

| Name | Role |
|------|------|
| Helen Suter | Site owner / artist |
| Kasimir Suter Winter | Developer / maintainer (Parti Design) |

---

## Related projects

- `helensuter-jewelry/` — the jewelry ecommerce site (separate repo, also being migrated)
- `Parti-Design-Website/` — same stack (Next.js + Payload CMS) — use as reference
- `Massvis/` — same stack — use as reference for Payload schema patterns

---

## Open questions

- [ ] Is there an existing source repo for helensuter.studio?
- [ ] What is the current stack / host for helensuter.studio?
- [ ] Does Helen want to manage her own content, or does Kasimir?
- [ ] Should the jewelry shop be integrated into this site or stay separate?
- [ ] English only, or Swedish too?
- [ ] Is there a deadline or launch target?

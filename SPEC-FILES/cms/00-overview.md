# CMS Module — Overview
> Module: `cms` | Version: v1.0
---
## Description
Content Management System for managing static pages, banners, announcements, and SEO-related content.

## Scope
### In-Scope
- Static pages (About, FAQ, Terms, Privacy Policy, Shipping Info)
- Homepage banners/hero carousel (CRUD, scheduling)
- System announcements (site-wide notification bar)
- SEO meta management per page
- Multi-language content (JA/EN/VI)

### Out-of-Scope
- Blog/article system (Phase 2)
- Email template editor (use SendGrid templates)

## Business Rules
| # | Rule |
|---|---|
| BR-CM01 | Banners: max 8 active, auto-rotate 5s, drag-sort order |
| BR-CM02 | Announcements: max 1 active, dismissible by user |
| BR-CM03 | Pages: slug-based routing, SEO meta required |
| BR-CM04 | All content: draft/published states, multi-language |
| BR-CM05 | Image upload: max 2MB, auto-optimize for web |

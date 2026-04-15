# Child Temperament Lab

Child Temperament Lab is an SEO-driven parenting platform that helps caregivers better understand child temperament through practical guidance, structured assessments, and content-focused growth architecture.

## Overview

This project is designed as a portfolio-ready, production-oriented web service with:

- A temperament test flow
- Dynamic temperament result pages
- Parenting guide and blog content hubs
- Admin-side pre-publish SEO and quality checks

The codebase prioritizes maintainability, App Router conventions, and scalable content expansion.

## Problem

Parents often struggle with behavior challenges because advice is too generic and not temperament-aware. Most resources either:

- Explain child temperament abstractly without practical action steps, or
- Offer practical tips without personalization, search visibility, or structured editorial quality

In parallel, many parenting content sites lack technical SEO consistency, making high-quality guidance hard to discover.

## Solution

Child Temperament Lab combines:

- Temperament-first interpretation
- Actionable Korean-language parenting guidance
- English slug-based, search-friendly routing
- Structured metadata and JSON-LD by default
- Pre-publish validation endpoints for SEO and quality checks

This creates a system that is useful to parents and technically optimized for long-term organic growth.

## Features

- **Korean-first UX**
  - All user-facing copy is written for Korean-speaking parents
  - Plain, empathetic language for accessibility and trust
- **English slug architecture**
  - Clean, consistent slug routing (for example, `sensitive-child-parenting`)
  - Better interoperability with SEO tooling and scalable content operations
- **Temperament result engine (content-driven)**
  - Dynamic result pages by temperament type
  - Practical sections: explanation, pain points, solutions, parenting tips
- **Parenting content hub**
  - Long-tail guide pages and blog pages with internal linking
- **Admin SEO and publish checks**
  - API endpoints for score/report generation before publishing

## Architecture

The project follows a domain-oriented structure with clear separation of concerns:

- `src/app`: routing layer only (App Router pages and API routes)
- `src/features`: feature-level UI/logic modules
- `src/entities`: domain entities and type models
- `src/shared`: reusable UI, constants, SEO utilities
- `src/server`: server-side repositories/services/actions
- `src/lib`: infrastructure utilities (for example, Prisma client)

Key principles:

- Thin route handlers
- Server/client boundary clarity
- Reusable SEO builders and structured data components
- Incremental, feature-safe scaling

## SEO Strategy

The platform is intentionally SEO-first:

- `generateMetadata()` on all public pages
- Centralized metadata builder in `src/shared/lib/metadata.ts`
- Site identity constants in `src/shared/constants/site.ts`
- JSON-LD components for:
  - `WebSite`
  - `Article`
  - `FAQPage`
- `sitemap.ts` and `robots.ts` maintained in App Router metadata routes
- Long-tail keyword targeting in parenting guides and temperament result pages
- Internal linking between results, guides, and blog for crawl depth

## Tech Stack

- **Framework:** Next.js 16 (App Router)
- **UI:** React 19
- **Language:** TypeScript (strict mode)
- **Styling:** Tailwind CSS v4
- **Database:** PostgreSQL
- **ORM:** Prisma 7 (`@prisma/adapter-pg`)
- **Runtime checks:** ESLint + Next.js build/type checks

## Folder Structure

```txt
src/
  app/
    about/
    admin/
    api/
      admin/
        publish-check/
        seo-check/
    blog/
      [slug]/
    parenting-guides/
      [slug]/
    temperament-test/
      questions/
      result/
        [type]/
    temperament-types/
    layout.tsx
    sitemap.ts
    robots.ts
  entities/
  features/
  lib/
  server/
  shared/
    components/
      layout/
      seo/
    constants/
    lib/
```

## Future Improvements

- Replace in-file content maps with CMS-backed publishing workflows
- Add full test scoring engine with validated question sets
- Add localized SEO variants and multilingual metadata strategy
- Introduce authenticated admin dashboard for editorial workflow ownership
- Extend publish-check rules with readability, duplication, and schema completeness checks
- Add analytics and search console feedback loops to optimize content performance

---

## Local Development

```bash
npm install
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000).

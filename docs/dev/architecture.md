# Architecture Overview

## System Design

ShareThumb is a monorepo containing two NestJS applications and a shared library:

```
sharethumb/
├── apps/
│   ├── sharethumb/      # Main API (GraphQL) — user management, sites, themes, subscriptions
│   └── thumb-bot/       # ThumbBot (REST) — image generation, parsing, caching
├── libs/
│   └── common/          # Shared library — email, parsing, templates, uploads, OpenAI
├── prisma/              # Database schema, migrations, seed data
└── serverless.yml       # AWS Lambda deployment config for ThumbBot
```

### ShareThumb API (`apps/sharethumb`)

The main application server. Handles:

- **User authentication** — JWT-based auth with Supabase integration
- **Site management** — CRUD operations for registered domains
- **Theme management** — Creating, editing, and assigning themes
- **Thumbnail management** — Listing, searching, and managing generated thumbnails
- **Subscription/billing** — Plan management via Paddle integration
- **Share analytics** — Real-time share tracking via Supabase subscriptions

**Tech:** NestJS, GraphQL (Apollo), Prisma ORM, PostgreSQL, Supabase Auth

**Runs as:** Long-running Node.js process (PM2 in production)

**GraphQL Playground:** `http://localhost:3000/graphql` (development)

### ThumbBot (`apps/thumb-bot`)

The image generation microservice. Handles:

- **OG image requests** — The core `/og/*` endpoint that social platforms hit
- **Page parsing** — Extracts metadata (title, description, image, favicon) from any URL
- **Image rendering** — Uses Puppeteer/Chromium to render HTML templates into JPEG images
- **S3 storage** — Uploads and manages generated images in AWS S3
- **Thumbnail caching** — Stores thumbnail metadata in the database with 30-day expiration
- **Share tracking** — Records sharing events with platform detection from user agents
- **AI features** — OpenAI integration for power word extraction and color palette generation

**Tech:** NestJS, Puppeteer (headless Chromium), AWS S3, Handlebars templates

**Runs as:** AWS Lambda function (serverless) in production, local Express server in development

### Common Library (`libs/common`)

Shared code used by both applications:

- **Parser service** — HTML parsing and metadata extraction (title, description, OG tags, favicons)
- **Template service** — Handlebars-based HTML/CSS template rendering
- **Upload service** — AWS S3 file management (upload, delete, check existence)
- **Email service** — SendGrid email integration
- **OpenAI service** — Keyword extraction and color palette generation
- **Middleware** — Request logging, API key validation
- **Models and DTOs** — Shared data transfer objects and model definitions

## Data Flow

### OG Image Request Flow

```
Social Platform                ShareThumb
    │                              │
    │  GET /og/https://site.com/   │
    │  ──────────────────────────► │
    │                              │
    │                    ┌─────────┴──────────┐
    │                    │ 1. Parse page URL   │
    │                    │ 2. Extract metadata  │
    │                    │ 3. Check DB cache    │
    │                    └─────────┬──────────┘
    │                              │
    │                    ┌─────────┴──────────┐
    │                    │ Cache HIT?          │
    │                    │ → Check expiration  │
    │                    │ → Redirect to S3    │
    │                    │                     │
    │                    │ Cache MISS?         │
    │                    │ → Render template   │
    │                    │ → Screenshot (JPEG) │
    │                    │ → Upload to S3      │
    │                    │ → Save to DB        │
    │                    └─────────┬──────────┘
    │                              │
    │  303 Redirect → S3 image URL │
    │  ◄────────────────────────── │
    │                              │
    │  GET image from S3 CDN       │
    │  ──────────────────────────► S3
```

### Image Generation Pipeline

1. **URL parsing** — `ParserService` fetches the page HTML and extracts:
   - Page title (`<title>` or `og:title`)
   - Description (`og:description` or `meta description`)
   - Featured image (`og:image`)
   - Favicon/icon
   - Canonical URL
2. **Site lookup** — Checks if the domain is registered. If so, applies the site's custom branding (logo, colors, fonts, theme).
3. **Template rendering** — `TemplateService` combines the extracted metadata with the theme's HTML/CSS using Handlebars.
4. **Screenshot** — `BrowserService` launches headless Chromium, renders the HTML, and captures a 1200x630 JPEG screenshot.
5. **Upload** — `UploadService` stores the image in S3 under `{domain}/{uuid}.jpg`.
6. **Database record** — A `Thumbnail` record is created with the page URL, file URL, metadata, and 30-day expiration.

## Tech Stack

| Component | Technology |
|-----------|-----------|
| **Runtime** | Node.js 18 |
| **Framework** | NestJS 9 |
| **Language** | TypeScript |
| **API (main)** | GraphQL (Apollo Server) |
| **API (bot)** | REST (Express) |
| **Database** | PostgreSQL |
| **ORM** | Prisma 5 |
| **Auth** | Supabase Auth + JWT |
| **Image Rendering** | Puppeteer + Chromium |
| **Cloud Storage** | AWS S3 |
| **Serverless** | AWS Lambda (Serverless Framework) |
| **Email** | SendGrid |
| **AI** | OpenAI |
| **Payments** | Paddle |
| **Process Manager** | PM2 (production API) |
| **Templating** | Handlebars |

## Environments

| Environment | ThumbBot Domain | API Domain |
|-------------|----------------|------------|
| **Production** | `use.sharethumb.io` | sharethumb.io |
| **Development** | `og.sharethumb.app` | — |
| **Local** | `localhost:4000` | `localhost:3333` |

# Deployment

## Overview

ShareThumb has two deployment targets:

- **ShareThumb API** — Deployed as a long-running Node.js process managed by PM2
- **ThumbBot** — Deployed as an AWS Lambda function via the Serverless Framework

## ThumbBot (AWS Lambda)

ThumbBot runs on AWS Lambda with a Chromium layer for headless browser rendering.

### Configuration

The deployment is defined in `serverless.yml`:

- **Runtime:** Node.js 18.x
- **Memory:** 3072 MB (required for Chromium)
- **Timeout:** 30 seconds
- **Architecture:** x86_64
- **Region:** us-east-1
- **Chromium Layer:** `arn:aws:lambda:us-east-1:661673627333:layer:chromium:1`

### Environments

| Environment | Domain | Stage |
|-------------|--------|-------|
| Production | `use.sharethumb.io` | `prod` |
| Development | `og.sharethumb.app` | `dev` |

Custom domains are managed via `serverless-domain-manager` with Route53 DNS and TLS 1.2.

### Deploy to Development

```bash
npm run bot:deploy:dev
```

This builds the ThumbBot with webpack and deploys to the `dev` stage.

### Deploy to Production

```bash
npm run bot:deploy:prod
```

This script:
1. Swaps the local `.env` for the bot-specific `.env.BOT`
2. Builds with webpack
3. Deploys to the `prod` stage via Serverless Framework
4. Restores the local `.env`

### Build

ThumbBot is built separately using webpack for Lambda optimization:

```bash
npm run bot:build
```

The output goes to `dist/apps/thumb-bot/`.

### Package Contents

The Lambda package includes:
- Built application code (`dist/**`)
- `package.json` and `package-lock.json`
- Prisma client engine for RHEL (`node_modules/.prisma/client/libquery_engine-rhel-*`)
- Prisma schema (`node_modules/.prisma/client/schema.prisma`)

Everything else is excluded to minimize package size.

## ShareThumb API

### Build

```bash
npm run api:build
```

### Deploy

```bash
npm run api:deploy
```

Uses PM2's deploy functionality as configured in `ecosystem.config.js`.

### Start in Production

```bash
npm run api:start:prod
```

Runs the compiled application from `dist/apps/sharethumb/`.

## Database (Supabase)

### Initial Setup

When creating a new Supabase project, run the SQL scripts from the [README](https://github.com/4site-interactive-studios/sharethumb#supabase-setup) to create:

1. **User sync triggers** — Automatically creates/updates/deletes `public.User` rows when Supabase `auth.users` change.
2. **Permission revocation** — Restricts anonymous access, granting only `SELECT` on `Share` table to `anon` and `authenticated` roles.
3. **Realtime publication** — Configures the `supabase_realtime` publication for the `Share` table (insert-only) to power real-time analytics.

### Running Migrations in Production

```bash
npm run migrate:deploy
```

This applies all pending migrations without interactive prompts. Safe for CI/CD pipelines.

### Check Migration Status

```bash
npm run migrate:status
```

## AWS S3

Generated thumbnail images are stored in S3 with the following structure:

```
{bucket}/
├── {domain}/
│   ├── {uuid}.jpg          # Generated thumbnails
│   └── ...
└── themes/
    └── preview/
        ├── {domain}/
        │   ├── {theme-slug}.jpg   # Theme previews per site
        │   └── ...
        └── {theme-slug}/
            └── {slugified-url}.jpg  # Theme previews per URL
```

## Environment Variables

See [Local Development](local-development.md) for the full list. Production environments should have all variables set, including:

- `DATABASE_URL` — Supabase PostgreSQL connection string
- `SUPABASE_*` — Supabase credentials
- `THUMBBOT_AWS_*` — AWS credentials for S3
- `JWT_*` — Strong, unique secrets for JWT signing
- `SENDGRID_*` — SendGrid API credentials
- `OPENAI_API_KEY` — OpenAI API key for AI features

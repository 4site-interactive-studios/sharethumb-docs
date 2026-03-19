# Local Development Setup

## Prerequisites

- **Node.js 18+**
- **PostgreSQL** — Running locally or via Docker
- **NestJS CLI** — Install globally: `npm i -g @nestjs/cli`

## 1. Clone and Install

```bash
git clone https://github.com/4site-interactive-studios/sharethumb.git
cd sharethumb
npm install
```

The `postinstall` script automatically runs `prisma generate` to create the Prisma client.

## 2. Configure Environment

Copy the example env file and fill in your values:

```bash
cp .env.example .env
```

### Required Variables

```bash
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/sharethumb

# Nest API port
PORT=3333

# ThumbBot microservice
THUMBBOT_DOMAIN=http://localhost:4000
THUMBBOT_MEDIA_URL=            # S3 bucket URL for generated images
THUMBBOT_DEFAULT_THUMBNAIL_URL= # Fallback image URL
THUMBBOT_ERROR_THUMBNAIL_URL=   # Error state image URL

# AWS (for S3 image storage)
THUMBBOT_AWS_REGION=us-east-1
THUMBBOT_AWS_ACCESS_KEY_ID=
THUMBBOT_AWS_SECRET_ACCESS_KEY=
THUMBBOT_AWS_BUCKET_NAME=

# JWT secrets (generate secure random strings)
JWT_ACCESS_SECRET=
JWT_REFRESH_SECRET=

# Supabase (for auth)
SUPABASE_URL=
SUPABASE_KEY=
SUPABASE_SERVICE_KEY=
SUPABASE_JWT_SECRET=

# Frontend URL
SHARETHUMB_FRONTEND_URL=http://localhost:3000

# Admin email for notifications
SHARETHUMB_ADMIN_EMAIL=
```

### Optional Variables

```bash
# OpenAI (for AI features)
OPENAI_API_KEY=
OPENAI_MODEL=text-curie-001

# SendGrid (for emails)
SENDGRID_API_KEY=
SENDGRID_FROM_EMAIL=support+sharethumb@4sitestudios.com
SENDGRID_FROM_NAME=ShareThumb
SENDGRID_BASIC_TEMPLATE_ID=
```

## 3. Database Setup

### Run Migrations

```bash
npm run migrate:dev
```

This creates the database schema from the Prisma migrations.

### Seed the Database

```bash
npm run seed
```

Populates the database with default themes and initial data.

### Prisma Studio (Optional)

Browse and edit your database visually:

```bash
npm run prisma:studio
```

Opens at `http://localhost:5555`.

## 4. Start Development Servers

### All-in-One

Start both the API, ThumbBot, and serverless offline simultaneously:

```bash
npm run local:dev
```

### Individual Services

```bash
# Main API (GraphQL) — runs on PORT from .env (default 3333)
npm run api:start:dev

# ThumbBot — runs on port 4000 (serverless offline)
npm run bot:start:dev
npm run bot:offline
```

### Available URLs

| Service | URL |
|---------|-----|
| GraphQL Playground | http://localhost:3000/graphql |
| ThumbBot API | http://localhost:4000 |
| Prisma Studio | http://localhost:5555 |

## 5. Common Development Tasks

### Update Database Schema

After modifying `prisma/schema.prisma`:

```bash
# Create migration and update DB
npm run migrate:dev

# Regenerate Prisma client
npm run prisma:generate
```

### Create a Migration Without Applying

```bash
npm run migrate:dev:create
```

Edit the generated SQL in `prisma/migrations/`, then apply with `npm run migrate:dev`.

### Reset Database

```bash
npm run migrate:reset
```

Drops and recreates the database, runs all migrations, and re-seeds.

### Linting and Formatting

```bash
npm run lint      # ESLint with auto-fix
npm run format    # Prettier
```

### Running Tests

```bash
npm run test          # Unit tests
npm run test:watch    # Watch mode
npm run test:cov      # Coverage report
npm run test:e2e      # End-to-end tests
```

## Project Structure

```
apps/
├── sharethumb/src/
│   ├── main.ts              # API entry point
│   ├── app.module.ts        # Root module
│   ├── auth/                # JWT authentication
│   ├── users/               # User management
│   ├── sites/               # Site/domain management
│   ├── themes/              # Theme CRUD
│   ├── thumbs/              # Thumbnail management
│   ├── shares/              # Share analytics
│   ├── stats/               # Statistics
│   └── subscriptions/       # Billing/plans
│
└── thumb-bot/src/
    ├── main.ts              # Lambda entry point
    ├── thumb-bot.controller.ts  # REST endpoints
    ├── thumb-bot.service.ts     # Business logic
    ├── thumb-bot.module.ts      # Module config
    ├── browser/             # Puppeteer/Chromium screenshot service
    └── dto/                 # Data transfer objects

libs/common/src/
├── parser/                  # HTML parsing and metadata extraction
├── template/                # Handlebars template rendering
├── upload/                  # AWS S3 file management
├── email/                   # SendGrid integration
├── openai/                  # AI features
├── middleware/              # Request middleware
├── models/                  # Shared data models
└── decorators/              # Custom decorators (@API)
```

# Database Schema

ShareThumb uses PostgreSQL with Prisma ORM. The schema is defined in `prisma/schema.prisma`.

## Models

### User

Represents a registered user account. Linked to Supabase Auth.

| Column | Type | Description |
|--------|------|-------------|
| `id` | String (UUID) | Primary key, matches Supabase auth user ID |
| `created_at` | DateTime | Account creation timestamp |
| `updated_at` | DateTime | Last update timestamp |
| `email` | String (unique) | User's email address |
| `first_name` | String? | First name |
| `last_name` | String? | Last name |
| `role` | Role enum | `USER` or `ADMIN` |

**Relations:** Has many Sites, Shares, Themes.

---

### Site

Represents a registered website domain.

| Column | Type | Description |
|--------|------|-------------|
| `id` | String (CUID) | Primary key |
| `domain` | String (unique) | Website domain (e.g., `example.com`) |
| `logo` | String? | URL to the site's logo image |
| `icon` | String? | URL to the site's icon/favicon |
| `name` | String? | Site display name |
| `theme_id` | Int | Default theme ID (default: 1) |
| `font` | String? | Primary font family (default: Roboto) |
| `highlight_font` | String? | Font for highlighted text (default: Roboto) |
| `light_theme_font_color` | String? | Text color for light themes (default: #333333) |
| `dark_theme_font_color` | String? | Text color for dark themes (default: #FFFFFF) |
| `light_theme_bg_color` | String? | Background for light themes (default: #FFFFFF) |
| `dark_theme_bg_color` | String? | Background for dark themes (default: #333333) |
| `accent_color` | String? | Brand accent color (default: #fede64) |
| `power_word` | Boolean? | Enable AI power word highlighting |
| `power_word_font` | String? | Font for power words |
| `power_word_font_color` | String? | Color for power words |
| `power_word_bold` | Boolean? | Bold power words |
| `power_word_capitalize` | Boolean? | Capitalize power words |
| `api_key` | String (unique, UUID) | API key for ThumbBot authentication |
| `owner_token` | String (unique, UUID) | Domain verification token |
| `plan` | Plan enum | Subscription plan level |
| `subscription_status` | SubscriptionStatus? | Current subscription status |
| `status` | SiteStatus | `VERIFIED` or `UNVERIFIED` |
| `default_thumbnail` | String? | Fallback thumbnail URL for error pages |
| `user_id` | String? | Foreign key to User |

**Relations:** Belongs to User, belongs to Theme, has many Thumbnails, Shares, and one Subscription.

---

### Thumbnail

Represents a generated social card image.

| Column | Type | Description |
|--------|------|-------------|
| `id` | String (CUID) | Primary key |
| `created_at` | DateTime | Generation timestamp |
| `updated_at` | DateTime | Last update timestamp |
| `expires_at` | DateTime | Cache expiration (30 days from generation) |
| `page_url` | String (unique) | The source page URL |
| `file_url` | String | S3 URL of the generated image |
| `title` | String | Page title extracted from the source |
| `description` | String? | Page description |
| `power_words` | String? | Comma-separated AI-detected power words |
| `theme_id` | Int | Theme used for this thumbnail |
| `template_data` | String | JSON blob of all template variables used |
| `site_id` | String | Foreign key to Site |
| `is_custom` | Boolean | Whether title/theme was manually overridden |
| `checksum` | String? | Content hash for change detection |

**Relations:** Belongs to Site, belongs to Theme, has many Shares.

**Indexes:** `site_id`, `expires_at`, `(title, description)`.

---

### Share

Represents a social sharing event (when a platform fetches the OG image).

| Column | Type | Description |
|--------|------|-------------|
| `id` | String (CUID) | Primary key |
| `created_at` | DateTime | Share timestamp |
| `user_agent` | String | Raw user agent string |
| `platform` | SharePlatform enum | Detected platform |
| `thumbnail_id` | String | Foreign key to Thumbnail |
| `user_id` | String? | Foreign key to User (if known) |
| `site_id` | String | Foreign key to Site |

**Relations:** Belongs to Thumbnail, Site, and optionally User.

---

### Theme

Represents a social card template.

| Column | Type | Description |
|--------|------|-------------|
| `id` | Int (auto-increment) | Primary key |
| `name` | String | Display name |
| `slug` | String (unique) | URL-safe identifier |
| `html` | String | Handlebars HTML template |
| `css` | String | CSS styles |
| `json` | Json | Default template variables |
| `is_premium` | Boolean | Requires paid plan |
| `is_public` | Boolean | Visible to all users |
| `preview_url` | String? | URL to the theme preview image |
| `user_id` | String? | Creator (null for system themes) |

**Relations:** Belongs to User (optional), has many Sites and Thumbnails.

---

### Subscription

Tracks Paddle subscription details for paid plans.

| Column | Type | Description |
|--------|------|-------------|
| `id` | String (CUID) | Primary key |
| `site_id` | String (unique) | Foreign key to Site |
| `plan` | Plan enum | Subscription plan |
| `paddle_subscription_id` | String (unique) | Paddle subscription ID |
| `paddle_subscription_plan_id` | String? | Paddle plan ID |
| `paddle_unit_price` | Float? | Monthly price |
| `paddle_next_bill_date` | DateTime? | Next billing date |
| `status` | SubscriptionStatus | Current status |
| `cancel_url` | String? | Paddle cancellation URL |
| `update_url` | String? | Paddle update payment URL |

---

## Enums

### Plan
`FREE` | `BETA` | `PERSONAL` | `PRO` | `ENTERPRISE`

### Role
`ADMIN` | `USER`

### SiteStatus
`VERIFIED` | `UNVERIFIED`

### SubscriptionStatus
`ACTIVE` | `PAST_DUE` | `PAUSED` | `DELETED` | `TRIALING`

### SharePlatform
`OTHER` | `FACEBOOK` | `TWITTER` | `LINKEDIN` | `GMAIL` | `GOOGLE` | `EMAIL` | `WHATSAPP` | `DISCORD` | `IMESSAGE` | `SLACK` | `MESSENGER` | `TELEGRAM` | `REDDIT` | `INSTAGRAM` | `SKYPE` | `PINTEREST`

## Entity Relationship Diagram

```
User 1──* Site 1──* Thumbnail 1──* Share
  │         │           │
  │         │           └──── Theme
  │         │
  │         └──── Theme
  │         └──── Subscription
  │         └──── Share
  │
  └──* Theme (custom themes)
  └──* Share
```

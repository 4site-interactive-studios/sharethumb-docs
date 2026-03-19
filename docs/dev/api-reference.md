# API Reference

## ThumbBot REST API

The ThumbBot microservice handles image generation, thumbnail management, and page metadata extraction. In production, it runs at `https://use.sharethumb.io`. Locally, it runs at `http://localhost:4000`.

### Authentication

Endpoints marked with **[API Key]** require an `x-api-key` header (or `api` query parameter) containing a valid site API key. The API key is generated when a site is registered and can be found in the site settings.

```
x-api-key: your-site-api-key
```

---

## OG Image Endpoints

### `GET /og/*`

The primary endpoint used in `og:image` meta tags. Generates (or serves cached) social card images.

**URL Pattern:** `/og/{page_url}`

**Example:**
```
GET /og/https://example.com/my-page
```

**Behavior:**
1. Parses the page at the given URL to extract metadata.
2. If a cached, non-expired thumbnail exists, redirects to it (303).
3. If expired, regenerates the thumbnail, then redirects.
4. If no cache exists, generates a new thumbnail, saves to S3, records in DB, then redirects.
5. Records a share event with platform detection from the `User-Agent` header.

**Response:** `303 Redirect` to the generated image URL on S3.

**Error handling:**
- Non-200 HTTP status from the page: Returns the site's default thumbnail or a `503` with `Retry-After: 60`.

---

### `GET /image/*`

Loads an existing thumbnail without generating a new one and without recording a share event.

**URL Pattern:** `/image/{page_url}`

**Example:**
```
GET /image/https://example.com/my-page
```

**Response:** `303 Redirect` to the cached image, or the error thumbnail if no cache exists.

---

## Preview & Debug Endpoints

### `GET /generate/image/*`

Generates and returns the image directly (not cached, not saved to S3). Useful for previewing.

**URL Pattern:** `/generate/image/{page_url}`

**Response:** `image/jpeg` with 30-day cache headers.

---

### `GET /generate/html/*`

Returns the raw HTML template (before screenshot) for debugging theme rendering.

**URL Pattern:** `/generate/html/{page_url}`

**Response:** `text/html`

---

### `GET /generate/*`

Returns the parsed metadata for a URL without generating an image.

**URL Pattern:** `/generate/{page_url}`

**Response:** JSON object with extracted metadata (title, description, image, URL, etc.)

---

### `GET /og-info/*`

Returns Open Graph metadata for a URL. For unregistered sites, also generates an AI color palette from the site's icon.

**URL Pattern:** `/og-info/{page_url}`

**Response:** JSON with full template data including colors, fonts, and extracted metadata.

---

### `GET /og-image/*`

Redirects to the existing OG image of a page (the one set in the page's own `og:image` tag).

**URL Pattern:** `/og-image/{page_url}`

**Response:** `303 Redirect` to the OG image URL, or a placeholder if none found.

---

## Theme Preview Endpoints

### `GET /preview/:slug/:domain`

Returns a preview image for a theme applied to a registered site. Caches the preview in S3.

**Parameters:**
- `slug` — Theme slug
- `domain` — Registered site domain

**Response:** `303 Redirect` to the preview image.

---

### `GET /preview-image/:slug/*`

Returns a preview image for a theme applied to any URL. Caches the preview in S3.

**Parameters:**
- `slug` — Theme slug
- URL path — The page URL to preview

**Response:** `303 Redirect` to the preview image.

---

### `GET /preview-html/:slug/*`

Returns the raw HTML for a theme preview (before screenshot).

**Parameters:**
- `slug` — Theme slug
- URL path — The page URL to preview

**Response:** `text/html`

---

### `GET /generate/preview/:slug/:api` **[API Key]**

Generates a preview image for a theme using a site's API key. Returns the image directly.

**Parameters:**
- `slug` — Theme slug
- `api` — Site API key

**Response:** `image/jpeg`

---

### `POST /preview-settings/:slug` **[API Key]**

Generates a temporary preview with custom settings (font, colors, logo, etc.) for the settings page. Not saved to S3.

**Parameters:**
- `slug` — Theme slug

**Body (all optional):**
```json
{
  "title": "Custom Title",
  "logo": "https://example.com/logo.png",
  "icon": "https://example.com/icon.png",
  "font": "Inter",
  "highlight_font": "Inter",
  "accent_color": "#ff6600",
  "light_theme_font_color": "#333333",
  "dark_theme_font_color": "#ffffff",
  "light_theme_bg_color": "#ffffff",
  "dark_theme_bg_color": "#1a1a1a",
  "power_words": "breaking,new",
  "power_word_font": "Inter",
  "power_word_font_color": "#ff0000",
  "power_word_bold": true,
  "power_word_capitalize": false
}
```

**Response:** `image/jpeg`

---

### `POST /theme-preview/:slug` **[API Key]**

Returns HTML preview for a named theme with custom template data. Used by the theme editor.

**Body:**
```json
{
  "templateData": { ... }
}
```

**Response:** `text/html`

---

### `POST /theme-preview` **[API Key]**

Returns HTML preview for a custom theme defined by raw HTML, CSS, and JSON. Used by the theme editor for new themes.

**Body:**
```json
{
  "html": "<div>...</div>",
  "css": ".container { ... }",
  "json": { ... },
  "url": "https://example.com"  // optional, defaults to site domain
}
```

**Response:** `text/html`

---

## Thumbnail Management Endpoints

### `GET /get-thumb-id` **[API Key]**

Returns the thumbnail ID for a given page URL.

**Query Parameters:**
- `url` — The page URL

**Response:**
```json
{
  "id": "clxyz...",
  "statusCode": 200
}
```

---

### `PUT /update-thumb/:id` **[API Key]**

Updates an existing thumbnail's metadata and regenerates the image.

**Parameters:**
- `id` — Thumbnail ID

**Body (all optional):**
```json
{
  "title": "New Title",
  "description": "New description",
  "theme": "theme-slug",
  "power_words": "key,words"
}
```

**Response:**
```json
{
  "url": "https://s3.../new-image.jpg",
  "statusCode": 200
}
```

---

### `PUT /regenerate-thumb/:id` **[API Key]**

Re-parses the page and regenerates the thumbnail. Preserves custom overrides (title, theme, power words) if the thumbnail was previously customized.

**Parameters:**
- `id` — Thumbnail ID

**Query Parameters:**
- `force` — Set to `true` to regenerate even if metadata hasn't changed

**Body (all optional):** Same as `/update-thumb/:id` plus color and font overrides.

**Response:**
```json
{
  "url": "https://s3.../regenerated-image.jpg",
  "statusCode": 200
}
```

---

### `DELETE /delete-thumb/:id` **[API Key]**

Deletes a thumbnail from the database and S3.

**Parameters:**
- `id` — Thumbnail ID

**Response:**
```json
{
  "id": "clxyz...",
  "statusCode": 200
}
```

---

## Site Settings Endpoints

### `GET /validate-api-key` **[API Key]**

Validates an API key and returns site information.

**Response:**
```json
{
  "domain": "example.com",
  "status": "VERIFIED",
  "plan": "PRO",
  "isValid": true,
  "statusCode": 200
}
```

---

### `PUT /save-settings` **[API Key]**

Updates site settings (logo, icon, colors, fonts, etc.). Clears cached theme previews.

**Body:** `SiteSettingsInput` object with site configuration fields.

**Response:**
```json
{
  "id": "clxyz...",
  "domain": "example.com",
  "statusCode": 200
}
```

---

### `PUT /set-default-theme/:slug` **[API Key]**

Sets the default theme for a site and expires all existing thumbnails (triggering regeneration on next request).

**Parameters:**
- `slug` — Theme slug

**Response:**
```json
{
  "id": "clxyz...",
  "domain": "example.com",
  "statusCode": 200
}
```

---

## GraphQL API

The main ShareThumb API uses GraphQL for user-facing operations (authentication, site management, theme CRUD, subscription management). The GraphQL schema is available at `/graphql` and can be explored via the GraphQL Playground in development.

Key modules:
- **Auth** — Login, register, token refresh
- **Users** — Profile management
- **Sites** — Domain registration, verification, settings
- **Themes** — Theme listing, creation, editing
- **Thumbs** — Thumbnail browsing and management
- **Shares** — Analytics queries
- **Subscriptions** — Plan management

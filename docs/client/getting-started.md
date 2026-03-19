# Getting Started with ShareThumb

## What Is ShareThumb?

ShareThumb automatically generates branded social media preview images (also known as OG images) for your website. When someone shares a link to your site on platforms like Facebook, LinkedIn, Twitter/X, Discord, Slack, WhatsApp, or iMessage, ShareThumb creates a professional, on-brand social card instead of a generic or missing preview.

### How It Works

1. **You configure once** — Choose a theme, set your brand colors, upload your logo, and pick your fonts.
2. **ShareThumb does the rest** — When a social platform requests the OG image for your page, ShareThumb intercepts the request, generates a branded image using your page's title and featured image, and delivers it.
3. **Images are cached and auto-updated** — Generated thumbnails are stored in the cloud and automatically refreshed every 30 days, or whenever your page title or featured image changes.

### Supported Platforms

ShareThumb-generated social cards appear on:

- Facebook and Instagram
- LinkedIn
- Twitter/X
- Discord
- Slack
- WhatsApp
- iMessage
- Google (search result previews)
- Reddit
- Telegram
- Pinterest
- Email clients (Gmail, Outlook, etc.)

## Quick Setup

### Option 1: WordPress Plugin (Recommended for WordPress Sites)

The fastest way to get started. See the full [WordPress Integration Guide](wordpress.md).

1. Install the **4Site ShareThumb** plugin from the WordPress plugin directory.
2. Activate the plugin.
3. Go to **Settings > ShareThumb** and select a theme.
4. Done — ShareThumb is now generating social cards for all your pages and posts.

No registration or account required for basic use.

### Option 2: Manual Integration (Any Website)

For non-WordPress sites, you can integrate ShareThumb by adding an `og:image` meta tag to your pages that points to the ShareThumb service:

```html
<meta property="og:image" content="https://use.sharethumb.io/og/https://yoursite.com/your-page" />
```

This tells social platforms to request the image from ShareThumb, which will generate it on the fly based on your page's metadata.

For the service to recognize your site and apply your branding, your domain must be registered in the ShareThumb dashboard at [sharethumb.io](https://sharethumb.io).

### Option 3: Engaging Networks Pages

See the full [Engaging Networks Integration Guide](engaging-networks.md) for step-by-step instructions on using ShareThumb with your EN campaigns.

## How Image Generation Works

When a social platform (or any crawler) requests the OG image URL:

1. **ShareThumb receives the request** at `https://use.sharethumb.io/og/<your-page-url>`.
2. **Parses your page** — Fetches the page's HTML and extracts the title, description, featured image, favicon, and other metadata.
3. **Applies your theme** — Combines the extracted data with your configured theme, colors, fonts, and logo.
4. **Renders the image** — Uses a headless browser to render the HTML/CSS template into a JPEG image.
5. **Caches and serves** — Stores the generated image in AWS S3 for fast delivery and future requests. The cached image expires after 30 days and is regenerated on the next request.

## What You Need

- A website with proper HTML `<title>` tags on your pages
- For WordPress: WordPress 5.9+ and PHP 7.4+
- For advanced features (analytics, AI highlights): A free or Pro account at [sharethumb.io](https://sharethumb.io)

## Next Steps

- [WordPress Integration](wordpress.md) — Full setup guide for the WordPress plugin
- [Engaging Networks Integration](engaging-networks.md) — Using ShareThumb with EN pages
- [Themes & Customization](themes-and-customization.md) — Fine-tune your brand appearance
- [Pro Features](pro-features.md) — Unlock analytics and AI-powered highlights

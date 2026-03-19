# Engaging Networks Integration

## Overview

ShareThumb can enhance the social sharing experience for your Engaging Networks (EN) campaigns by replacing EN's default OG images with dynamic, branded social cards. This means every advocacy action, donation page, or email signup you share on social media gets a professional, attention-grabbing preview.

## How Engaging Networks Handles Social Sharing

By default, Engaging Networks inserts Open Graph (OG) meta tags into your page headers. These tags control what appears when your page is shared on social media:

- `og:title` — pulled from the page title
- `og:description` — set in Social Details settings
- `og:image` — configured via the campaign image upload
- `og:url` — derived from the page URL

While functional, the default EN social sharing images are static — the same image is used regardless of the page title or campaign content.

## Why Use ShareThumb with Engaging Networks

ShareThumb improves on EN's default behavior by:

- **Embedding the page title directly into the image** — Making every share visually unique and informative.
- **Applying consistent branding** — Your logo, colors, and fonts appear on every social card.
- **Auto-generating images** — No need to manually create and upload OG images for each campaign.
- **Supporting all platforms** — Optimized for Facebook, LinkedIn, Twitter/X, WhatsApp, Slack, iMessage, and more.

## Setup

### Step 1: Register Your Domain

1. Go to [sharethumb.io](https://sharethumb.io) and create a free account.
2. Add your Engaging Networks page domain (e.g., `e-activist.com`, `act.yourorg.com`, or your custom domain).
3. Complete domain verification by adding the verification meta tag to your EN pages.

### Step 2: Configure Your Branding

In the ShareThumb dashboard:

1. **Select a theme** — Choose from the available template layouts.
2. **Upload your logo** — This appears on every social card.
3. **Set your colors** — Configure light/dark theme backgrounds, font colors, and accent colors to match your brand.
4. **Choose a font** — Select a font that matches your organization's typography.

### Step 3: Add the OG Image Tag to Your EN Pages

In your Engaging Networks page template or individual page settings, you need to override the default `og:image` tag with one that points to the ShareThumb service.

#### Option A: Page-Level Override

In the Engaging Networks page builder, go to **Social Sharing > Details** and set the **Campaign Image URL** to:

```
https://use.sharethumb.io/og/https://your-en-domain.com/page/12345/action/1
```

Replace the URL with the full public URL of your EN page.

#### Option B: Template-Level Override

For a more scalable approach, modify your EN page template's `<head>` section to dynamically generate the ShareThumb OG image URL. Add or replace the existing `og:image` meta tag:

```html
<meta property="og:image" content="https://use.sharethumb.io/og/{current_page_url}" />
```

Where `{current_page_url}` is the full URL of the current page. In Engaging Networks, you can construct this using the available template variables for the page URL.

#### Option C: JavaScript Injection

If you can't modify the template `<head>` directly, you can use JavaScript to update the OG image tag:

```html
<script>
(function() {
  var ogImage = document.querySelector('meta[property="og:image"]');
  var pageUrl = window.location.href;
  var shareThumbUrl = 'https://use.sharethumb.io/og/' + encodeURIComponent(pageUrl);

  if (ogImage) {
    ogImage.setAttribute('content', shareThumbUrl);
  } else {
    var meta = document.createElement('meta');
    meta.setAttribute('property', 'og:image');
    meta.setAttribute('content', shareThumbUrl);
    document.head.appendChild(meta);
  }
})();
</script>
```

> **Note:** JavaScript-based OG tag modification may not work with all social platform crawlers, as some do not execute JavaScript. The template-level approach (Option B) is preferred.

### Step 4: Test Your Integration

1. Copy the full URL of one of your EN pages.
2. Preview the generated thumbnail by visiting:
   ```
   https://use.sharethumb.io/generate/image/https://your-en-domain.com/page/12345/action/1
   ```
3. Verify the social card looks correct with your branding.
4. Test on social platforms using their debug tools:
   - [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/)
   - [LinkedIn Post Inspector](https://www.linkedin.com/post-inspector/)
   - [Twitter Card Validator](https://cards-dev.twitter.com/validator)

## Working with EN's Social Sharing Buttons

Engaging Networks pages often include built-in social sharing buttons. These buttons share the page URL, and the social platform fetches the OG image from that URL. As long as your OG image meta tag points to ShareThumb, the branded thumbnail will appear when supporters use these sharing buttons.

## Common Engaging Networks Page Types

ShareThumb works with all EN page types:

| Page Type | How ShareThumb Helps |
|-----------|---------------------|
| **Advocacy Actions** | Generates cards with the action title, making shares more compelling and increasing supporter participation. |
| **Donation Pages** | Creates branded previews that build trust and credibility when donors share your campaign. |
| **Email Signups** | Produces eye-catching cards that encourage more sign-ups when shared by existing supporters. |
| **Event Pages** | Generates event-specific cards with the event title and your branding. |
| **Thank You Pages** | Creates shareable "I just took action" cards that supporters can share after completing an action. |

## Tips for Best Results

- **Use descriptive page titles** — ShareThumb pulls the page `<title>` tag for the social card headline. Make titles clear and compelling.
- **Upload a high-quality logo** — Your logo appears in every social card, so use a clean, high-resolution version.
- **Set a default thumbnail** — In your ShareThumb settings, configure a default fallback image for pages that return errors or have missing metadata.
- **Test before launching campaigns** — Use the preview URL (`/generate/image/`) to verify each campaign page generates the expected social card before going live.

## Troubleshooting

### EN pages show the old OG image

Social platforms aggressively cache OG images. After updating your integration:

1. Use the Facebook Sharing Debugger to force a re-scrape.
2. Wait 24-48 hours for LinkedIn and other platforms to refresh their caches.
3. ShareThumb caches images for 30 days — images auto-refresh after this period.

### ShareThumb can't parse the EN page

- Ensure the EN page is publicly accessible (not behind authentication).
- Verify the page returns an HTTP 200 status code.
- Check that the page has a valid `<title>` tag in the HTML source.

### Images look wrong or have missing elements

- Confirm your domain is registered and verified in the ShareThumb dashboard.
- Check that your logo and icon URLs are publicly accessible.
- Verify your color settings have sufficient contrast (ShareThumb checks contrast automatically).

# Frequently Asked Questions

## General

### Do I need to create an account to use ShareThumb?

No. The WordPress plugin works without registration. You only need an account if you want to use the web dashboard, analytics, or AI features.

### Is ShareThumb free?

Yes. The free tier supports unlimited pages on a single site with full theme and branding customization. The Pro plan ($49/month) adds share analytics, AI-powered highlights, and priority support.

### What platforms does ShareThumb support?

ShareThumb-generated social cards work on Facebook, Instagram, LinkedIn, Twitter/X, Discord, Slack, WhatsApp, iMessage, Gmail, Reddit, Telegram, Pinterest, and any platform that reads Open Graph meta tags.

### How long does it take to generate an image?

The first time a page is shared, image generation typically takes a few seconds. After that, the image is cached and served instantly for subsequent requests. Cached images are refreshed every 30 days.

## WordPress

### Does ShareThumb work with Yoast SEO / Rank Math / other SEO plugins?

Yes. ShareThumb is designed to work alongside SEO plugins. It specifically handles the `og:image` tag while your SEO plugin manages other meta tags. If you experience conflicts, check that ShareThumb's OG image tag takes priority in your page source.

### Can I use ShareThumb with WooCommerce?

Yes. ShareThumb generates social cards for any public page on your WordPress site, including WooCommerce product pages, category pages, and shop pages.

### What if I already have custom OG images on some pages?

You can use per-post overrides to control which pages use ShareThumb and which keep their existing OG images. ShareThumb's per-post settings in the post editor let you customize or disable social card generation on a per-page basis.

### What happens if I deactivate the plugin?

Your pages will revert to using whatever OG image tag your theme or SEO plugin provides. Previously generated ShareThumb images remain cached in the cloud but will no longer be referenced.

## Engaging Networks

### Can I use ShareThumb with custom EN domains?

Yes. Register your custom domain (e.g., `act.yourorg.com`) in the ShareThumb dashboard and configure it the same way you would any other domain.

### Does ShareThumb work with EN's built-in social sharing buttons?

Yes. EN's sharing buttons share the page URL, and the social platform fetches the OG image from that URL. As long as your OG image meta tag points to ShareThumb, the branded thumbnail will appear.

### Do I need to update every EN page individually?

Not necessarily. If you can modify your EN page template to include the ShareThumb OG image tag dynamically, all pages using that template will automatically use ShareThumb. See the [Engaging Networks Integration Guide](engaging-networks.md) for details.

## Technical

### Where are the images stored?

Generated images are stored in AWS S3 and served via a CDN for fast global delivery.

### How often are cached images refreshed?

Every 30 days. If your page title or featured image changes, the image will be regenerated on the next request after the cache expires.

### Can I force-refresh a cached image?

Yes. Via the API, use the [regenerate-thumb endpoint](../dev/api-reference.md#put-regenerate-thumbid) with the `force` query parameter. In the WordPress dashboard, you can regenerate individual thumbnails from the post editor.

### What image format and size are generated?

Social cards are generated as JPEG images at 1200 x 630 pixels — the standard OG image size recommended by Facebook and other platforms.

### What if my page returns an error?

If a page returns a non-200 HTTP status, ShareThumb will use your configured default thumbnail. If no default thumbnail is set, a 503 error is returned so the social platform can retry later.

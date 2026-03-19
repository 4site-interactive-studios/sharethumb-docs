# WordPress Integration

## Overview

The **4Site ShareThumb** WordPress plugin is the easiest way to add dynamic social media thumbnails to your WordPress site. Once installed, it automatically generates branded OG images for every page and post — no manual image creation needed.

## Requirements

- WordPress 5.9 or higher
- PHP 7.4 or higher

## Installation

### From the WordPress Plugin Directory

1. In your WordPress admin, go to **Plugins > Add New**.
2. Search for **ShareThumb**.
3. Click **Install Now**, then **Activate**.

### Manual Installation

1. Download the plugin from [wordpress.org/plugins/sharethumb](https://wordpress.org/plugins/sharethumb/).
2. Upload the plugin folder to `/wp-content/plugins/`.
3. Go to **Plugins** in your WordPress admin and click **Activate** on ShareThumb.

## Basic Configuration

After activation, go to **Settings > ShareThumb**.

### 1. Select a Theme

Choose from the available pre-designed themes using the dropdown. Each theme controls the layout and visual style of your social cards.

### 2. Set Your Colors

| Setting | Description | Default |
|---------|-------------|---------|
| **Light Theme Font Color** | Text color used on light-background themes | `#333333` |
| **Dark Theme Font Color** | Text color used on dark-background themes | `#FFFFFF` |
| **Light Theme Background Color** | Background color for light themes | `#FFFFFF` |
| **Dark Theme Background Color** | Background color for dark themes | `#333333` |
| **Highlight Font Color** | Color for highlighted/emphasized text | — |
| **Accent Color** | Brand accent color used in theme elements | `#fede64` |

ShareThumb includes automatic color contrast checking to ensure text remains readable against your chosen background colors.

### 3. Upload Your Logo and Icon

- **Logo** — Your full brand logo, displayed prominently in the social card.
- **Icon** — A smaller icon (like a favicon), used in compact theme layouts.

### 4. Choose a Font

Select from available Google Fonts to match your brand typography.

### 5. Save Settings

Click **Save Changes**. ShareThumb is now active on all your pages and posts.

## How It Works in WordPress

The plugin works by modifying the `og:image` meta tag in your page's `<head>` to point to the ShareThumb service:

```html
<meta property="og:image" content="https://use.sharethumb.io/og/https://yoursite.com/your-page" />
```

When a social platform requests this URL, ShareThumb:

1. Fetches your page's title, description, and featured image.
2. Applies your configured theme and branding.
3. Generates and caches a JPEG image in the cloud.
4. Redirects the platform to the cached image.

## Per-Post Overrides

You can customize the social card for individual posts and pages:

- **Custom Headline** — Override the page title with a different headline for the social card.
- **Custom Featured Image** — Use a different image than the post's featured image.
- **Custom Theme** — Apply a different theme to a specific post.

These overrides are available in the post editor under the ShareThumb meta box.

## Advanced Configuration (Optional)

### API Key

If you register a free account at [sharethumb.io](https://sharethumb.io), you can enter your API key in the plugin settings to unlock:

- The ShareThumb web dashboard for managing all your thumbnails
- Share analytics (Pro plan)
- AI-powered highlights (Pro plan)

The plugin works without an API key — registration is only needed for advanced features.

### Domain Verification

When registering your site at sharethumb.io, you'll receive a **Domain Verification Code**. Enter this in the plugin settings to link your WordPress site to your ShareThumb account.

## Troubleshooting

### Social platforms show the old/wrong image

Social platforms cache OG images aggressively. After making changes:

- **Facebook:** Use the [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/) to scrape your URL again.
- **LinkedIn:** Use the [LinkedIn Post Inspector](https://www.linkedin.com/post-inspector/) to refresh the preview.
- **Twitter/X:** Use the [Twitter Card Validator](https://cards-dev.twitter.com/validator) to preview your card.

### Images aren't generating

- Ensure your pages return an HTTP 200 status code.
- Check that your pages have a `<title>` tag.
- Verify the plugin is activated and a theme is selected.
- If using a caching plugin, clear your cache after changing ShareThumb settings.

### Conflict with other SEO plugins

ShareThumb is designed to work alongside SEO plugins like Yoast SEO and Rank Math. If you notice conflicts with OG image tags, ensure ShareThumb's `og:image` tag takes priority or configure your SEO plugin to defer OG image generation to ShareThumb.

## Updating the Plugin

The plugin can be updated through the standard WordPress update process (**Dashboard > Updates**). After updating, clear any caching plugins to ensure the new settings take effect.

## Uninstalling

1. Go to **Plugins** in your WordPress admin.
2. Deactivate **4Site ShareThumb**.
3. Click **Delete**.

After uninstalling, your pages will revert to using whatever OG image tag your theme or SEO plugin provides. Previously generated ShareThumb images remain cached in the cloud but will no longer be referenced by your site.

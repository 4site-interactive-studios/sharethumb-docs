# Themes & Customization

## Overview

ShareThumb uses a theme system to control the layout and visual style of your social cards. Each theme is an HTML/CSS template that combines your page's metadata (title, description, featured image) with your brand settings (logo, colors, fonts) to produce the final social card image.

## Selecting a Theme

Themes are selected in your ShareThumb settings:

- **WordPress:** Go to **Settings > ShareThumb** and use the theme dropdown.
- **Dashboard:** Log in at [sharethumb.io](https://sharethumb.io) and select a theme in your site settings.

Each theme has a different layout — some emphasize the page title, others highlight the featured image, and some balance both. Preview each theme with your site's content before committing.

## Customization Options

### Colors

| Setting | Description | Default |
|---------|-------------|---------|
| **Light Theme Font Color** | Text color on light backgrounds | `#333333` |
| **Dark Theme Font Color** | Text color on dark backgrounds | `#FFFFFF` |
| **Light Theme Background** | Background for light themes | `#FFFFFF` |
| **Dark Theme Background** | Background for dark themes | `#333333` |
| **Accent Color** | Highlight/brand accent color | `#fede64` |
| **Highlight Font Color** | Color for AI-highlighted power words (Pro) | — |

ShareThumb includes **automatic color contrast checking** — if your text and background colors don't have sufficient contrast for readability, you'll be warned.

### Typography

- **Primary Font** — The main font used for titles and body text. Defaults to Roboto. Choose from available Google Fonts.
- **Highlight Font** — A secondary font used for emphasized or power-word text (Pro feature).

### Branding

- **Logo** — Your organization's logo. Displayed prominently in the social card. Use a high-resolution image with a transparent background for best results.
- **Icon** — A smaller brand mark (similar to a favicon). Used in compact layouts. If not set, ShareThumb will attempt to extract your site's favicon.
- **Default Thumbnail** — A fallback image used when a page can't be parsed or returns an error. Set this to ensure your brand always appears, even on error pages.

## Per-Page Overrides

For individual pages that need different treatment, you can override:

- **Title** — Use a custom headline instead of the page's `<title>` tag.
- **Theme** — Apply a different theme to a specific page.
- **Description** — Set a custom description for the social card.

In WordPress, these overrides are available in the post editor's ShareThumb meta box. Via the API, use the [update-thumb endpoint](../dev/api-reference.md#put-update-thumbid).

## Theme Behavior

### Light vs. Dark Themes

Some themes have light backgrounds, others have dark backgrounds. Your color settings include both variants so that text remains readable regardless of which theme you select.

### Featured Image Handling

Themes handle featured images differently:

- Some themes use the featured image as a background with text overlay.
- Others display the image in a dedicated region alongside the text.
- If no featured image is available, the theme falls back to your logo or a color-only layout.

### Image Dimensions

All generated social cards are **1200 x 630 pixels** — the standard OG image size recommended by Facebook, LinkedIn, and other platforms for optimal display.

## Previewing Your Theme

Before going live, preview how your social cards will look:

- **WordPress:** The plugin settings page shows a live preview of your selected theme.
- **Dashboard:** Use the theme preview in the ShareThumb web dashboard.
- **Direct URL:** Visit `https://use.sharethumb.io/generate/image/<your-page-url>` to see the generated image for any page.

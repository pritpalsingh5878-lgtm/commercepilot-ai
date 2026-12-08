# CommercePilot AI

A small, open-source, browser-based Shopify product content builder. The v1.0 MVP is template-based (it does not call an AI model). It helps merchants organize verified product details into reusable, responsive content.

## Quick start

1. Download `index.html` and open it in a current web browser.
2. Click **Load example** to explore the tool, or enter your own verified product information.
3. Review the desktop and mobile previews.
4. Choose an export format and copy or download the generated source.

No dependencies, account, installation, backend, or API key are required. Form values are held in memory; refreshing clears them. If you enter an external image URL, the preview browser requests that image from the host.

## Shopify usage

- **Product description HTML:** In Shopify Admin, open a product and use the description editor's HTML/source mode to paste the generated HTML. The editor may sanitize some markup. Preview before publishing. This export omits the product title, price and main image because the theme already supplies them.
- **Liquid section:** Duplicate your theme before editing. In the theme code editor, create `sections/commercepilot-content.liquid` and paste the generated source. In the theme customizer, add the CommercePilot content section to a product template. The section contains the exported product-specific content, so use a dedicated template and a distinct section file for other products, or replace the static content with metafields in a future version. Do not overwrite existing sections. Your existing theme handles pricing, gallery, variants, cart and checkout. Compatibility has not been verified on a live Shopify store.
- **Standalone HTML preview:** Open the downloaded file locally to review or share the layout. This is a non-transactional demo, not a complete storefront.

## Features

Product brief, optional image and display price, benefits, specifications, FAQs, policy content, color customization, responsive preview, and HTML/Liquid export. Empty optional sections are omitted. User-provided HTML and Liquid delimiters are escaped. No fake reviews, claims or policies are generated.

## Roadmap

Optional bring-your-own-key AI integration, reusable metafield-driven sections, product-specific templates, accessibility improvements, and additional validation. These features are not implemented yet.

## Contributing

Open an issue describing a reproducible problem or a useful feature. Pull requests should explain changes, include a manual test, and avoid secrets, proprietary themes and personal data. Never commit real customer data or store credentials. This is an independent project, not affiliated with Shopify or Anthropic.

## Manual checks

- Load the example and confirm the preview and exports populate.
- Clear the form and confirm optional sections disappear.
- Enter a FAQ with `Question | Answer`; confirm the question and answer are included. Invalid FAQ lines should be omitted.
- Switch between desktop and mobile widths.
- Enter HTML or Liquid-like text and confirm it is escaped rather than executed.
- Export each format and inspect the generated file.

## License

MIT. See the repository's existing `LICENSE` file.

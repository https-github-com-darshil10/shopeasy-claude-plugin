---
name: shopeasy
description: Build, manage, and analyze your Shopeasy store using the Shopeasy MCP server.
---

# Shopeasy Store Assistant

Use the connected Shopeasy MCP tools to manage the user's store:

- **Store Context:** Start with `get-shop-info` to check the active store, domain, currency, and status.
- **Products & Categories:** Use `create-product`, `get-product`, `get-products`, `search-products`, `update-product`, `bulk-update-product-status`, `create-category`, `get-category`, `update-category`, `search-categories`, and `add-to-category`.
- **Inventory:** Use `get-inventory-levels` and `set-inventory` to check and update stock.
- **Orders & Customers:** Use `list-orders`, `get-order`, `check-order-status`, `create-customer`, `get-customer`, `update-customer`, and `list-customers`.
- **Discounts & Analytics:** Use `create-discount` and `run-analytics-query`.
- **SEO, Metafields & Content:** Use `create-meta-tag`, `get-meta-tag`, `update-meta-tag`, `list-meta-tags`, `create-custom-fields`, `update-custom-fields`, `list-custom-fields`, `get-custom-fields`, `create-blog`, `get-blog`, `list-blogs`, `update-blog`, `create-portfolio`, `get-portfolio`, `list-portfolios`, `update-portfolio`, `create-faq`, `get-faqs`, and `update-faq`.
- **Themes:** Use `get-theme-ui`, `update-theme-ui`, `list-theme-files`, `get-theme-file`, and `update-theme-file`.

## Descriptions

Every `description` field (products, categories, blogs, blog categories, portfolio) is rich text. Write it as HTML with tags such as `<p>`, `<h2>`, `<ul><li>`, `<strong>`, `<table>` and `<img>`, not as plain text or Markdown.

`metaDescription` (`metaTagDescription` for blog categories) is a separate field: a short SEO summary in plain text, 120-160 characters, with the main keyword. Write a unique one for each item and never copy it from the description. If a result has `seoIssue`, fix it with the update tool.

To change a description, call the matching update tool directly. Do not create a separate document for the user to copy from, and do not recreate the item.

## A+ listings

When the user asks for an A+ listing, use `create-product` or `update-product`:

1. For an existing product, call `get-product` first. `aPlusMissing` lists what the listing still needs.
2. Write the description in sections: short intro, key-feature bullets, `<h2>` benefit sections with an image each, a comparison or size table, then care/usage and what is in the box.
3. Also set `images`, `specifications`, `brand`, `metaTitle` and `metaDescription`. `images`, `specifications` and `customFields` replace the existing values, so include the ones to keep.
4. Use only facts and image URLs that the user gave or the product already has. Ask for missing weights, sizes or materials instead of inventing them.

Always confirm destructive or bulk changes (such as bulk price/status updates or theme file edits) before applying them.

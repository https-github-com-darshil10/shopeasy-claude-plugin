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

Always confirm destructive or bulk changes (such as bulk price/status updates or theme file edits) before applying them.

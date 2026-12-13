# Frontmatter Schema

All `.mdx` pages in this repo should follow this frontmatter schema:

```yaml
---
title: "Unique Descriptive Title"                     # REQUIRED — must be unique across all pages
description: "One-line summary for SEO and LLMs"      # REQUIRED
sidebarTitle: "Short Nav Label"                        # OPTIONAL — shorter title for sidebar
icon: "fontawesome-icon-name"                          # OPTIONAL
docType: "tutorial | how-to | reference | explanation" # REQUIRED — Diataxis quadrant
products: ["embedded-wallets", "company-wallets", "key-management", "platform"]  # REQUIRED — array
status: "stable | stub | beta | deprecated"            # REQUIRED
keywords: ["keyword1", "keyword2"]                     # RECOMMENDED — powers Mintlify search
---
```

## Field Descriptions

- **title**: Must be unique across all pages. Avoid generic titles like "Overview" — use descriptive titles.
- **description**: One-line summary used for SEO meta tags and LLM context.
- **sidebarTitle**: Optional shorter title for the navigation sidebar.
- **icon**: Optional Font Awesome icon name for the sidebar.
- **docType**: Diataxis quadrant — one of `tutorial`, `how-to`, `reference`, or `explanation`.
- **products**: Array of product categories this page belongs to. Valid values: `embedded-wallets`, `company-wallets`, `key-management`, `platform`.
- **status**: Page status — one of `stable`, `stub`, `beta`, or `deprecated`.
- **keywords**: Array of search keywords to improve Mintlify search relevance.

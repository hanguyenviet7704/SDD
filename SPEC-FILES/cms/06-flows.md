# CMS Module — Flows
> Module: `cms` | Version: v1.0
---
## Admin Content Publishing Flow
```mermaid
flowchart TD
    A[Admin opens CMS] --> B{New or Edit?}
    B -->|New| C[Select content type: Page / Banner / Announcement]
    B -->|Edit| D[Select existing content]
    C --> E[Fill content in JA/EN/VI tabs]
    D --> E
    E --> F[Fill SEO fields if page]
    F --> G{Preview}
    G -->|Edit more| E
    G -->|OK| H{Status}
    H -->|Draft| I[Save as draft, not visible to users]
    H -->|Publish| J[Publish immediately or schedule]
    J --> K[Content visible on storefront]
```

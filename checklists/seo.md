# Checklist: SEO

Completed by `seo-engineer` for any new or changed public-facing route/content type.

## Metadata

- [ ] Title and description are non-empty and specific to the page
- [ ] Dynamic metadata implemented with sensible fallbacks
- [ ] Open Graph tags present, including an OG image for shareable content
- [ ] Twitter Card metadata present where relevant

## Canonical and Indexing

- [ ] Canonical URL correctly set, including for paginated or filtered views
- [ ] No duplicate-content traps from unmanaged URL variants
- [ ] Private, preview, and draft routes excluded from indexing

## Sitemap and Robots

- [ ] New public content type is included in the sitemap
- [ ] Sitemap excludes private routes
- [ ] robots.txt allows public content and disallows private paths

## Structured Data

- [ ] Relevant structured data (JSON-LD) implemented for the content type
- [ ] Structured data validates

## Performance (ranking-relevant)

- [ ] Load metrics checked for the affected page(s), coordinated with `performance-engineer`
- [ ] No major layout shift or slow load introduced

## Sign-Off

- [ ] `seo-engineer` confirms all applicable items above

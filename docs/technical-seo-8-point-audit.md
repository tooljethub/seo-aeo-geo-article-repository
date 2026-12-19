# Technical SEO 8-Point Audit Method

Source inspiration (paraphrased, credited): Ghulam Ali - GM, Facebook reel
https://www.facebook.com/reel/2019899325582266/ . This document is an original
method summary, not a transcript. No ranking or indexing guarantee.

## 1. Crawl behaviour and budget
- Use server logs where available: Googlebot hits by URL pattern, status,
  response time, parameter variants, redirect chains, and crawl share.
- Compare log crawl, sitemap URLs, internal-link graph, and Search Console
  coverage. Find parameter/filter/search URLs consuming crawl.
- Fix: canonicalise or block useless parameter variants, configure URL
  parameters where applicable, remove internal links to waste URLs, and link
  commercially important pages contextually.

## 2. JavaScript rendering
- Compare raw HTML with rendered HTML for title, H1, main copy, navigation,
  internal anchors, FAQ, schema, and calculator/tool content.
- Critical content and links should exist in server-rendered/static HTML;
  JavaScript should enhance, not create, the indexable page.
- Check Search Console URL Inspection rendered HTML on representative
  templates.

## 3. Orphan and unreachable pages
- Crawl from homepage, then compare against sitemap, CMS inventory, registry,
  and log-discovered URLs.
- Important orphan: add contextual internal links. Duplicate/old URL: 301 to
  the canonical replacement. Useless page: noindex,follow or remove from
  sitemap as appropriate. Never leave indexable orphans in the sitemap.

## 4. Internal authority flow
- Export indegree/outdegree. Inspect most-linked pages and pages receiving
  sitewide footer/header links.
- Reduce authority leakage to author, category, search, tag, login, and legal
  pages where they do not serve search intent. Use noindex,follow for low-value
  indexable archives when justified.
- Build strategic contextual links to money/service/tool pages; avoid linking
  every page to every page, which dilutes relevance and bloats HTML.

## 5. Per-template performance
- Test 3-4 URLs per template: home, hub/category, product/tool, article,
  contact/checkout/login. Record PageSpeed mobile, field data in Search
  Console, HTML bytes, TTFB/total fetch, asset counts, and largest pages.
- A fast homepage does not prove the templates users land on are fast.

## 6. Render-blocking resources
- Inventory CSS, JS, fonts, inline style/script bytes, unused code, and
  third-party tags per template.
- Combine/minify where safe, defer non-critical JS, preload only critical
  fonts, delay chat/popup/social embeds, and remove duplicate libraries.
- Verify calculators/forms still work after every optimisation.

## 7. Schema gaps
- Validate JSON-LD parsing first. Then map schema to visible content:
  WebApplication/SoftwareApplication, FAQPage, HowTo only for genuine steps,
  VideoObject only for real embedded videos, Review only for genuine visible
  reviews, BreadcrumbList, Article/BlogPosting, Organization/Person.
- Compare competitor schema types for gaps; never copy competitor content or
  add schema for invisible/fabricated content. Speakable is optional and only
  where eligible/accurate.

## 8. Mobile UX
- Mobile-first check: viewport, body text at least 16px where practical,
  tap targets with spacing, no horizontal overflow, no full-screen intrusive
  popup, sticky header/footer/chat below about 15% of viewport height.
- Test real templates on mobile widths and Search Console/PageSpeed mobile.

## Fix order
Backup first -> one writer -> smallest safe batch -> purge cache -> live
verify status/canonical/schema/links/mobile -> resubmit sitemap only if it
changed -> request indexing within quota -> remeasure in Search Console.

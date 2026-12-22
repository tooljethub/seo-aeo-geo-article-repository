# Complete Article Rules and Settings

The single settings sheet for every article made with this repository. An article is
finished only when it gives the reader a complete, trustworthy answer, passes the
strict test loop, and is verified live. These rules are written in our own words;
they describe quality signals, never a ranking, traffic, citation, or income guarantee.

## 1. User value first (the reason the article exists)
- Name the reader, their exact question, and what they can do after reading that
  they could not do before. If that sentence cannot be written, do not write yet.
- Answer the question completely on the page: definition, method, worked example,
  limits, mistakes, and next step. Never tease the answer to force a click.
- Save the reader time: direct answer near the top, scannable headings, tables and
  lists where they genuinely help, no filler, no repeated lines.
- Be specific to this topic: real numbers, real situations, named entities. A
  paragraph that could sit unchanged on any website is rewritten or deleted.
- Admit limits honestly ("this breaks when…", "use X instead when…"). Trust is the
  product; hype, fake urgency, and invented testimonials destroy it.

## 2. Before writing (research settings)
- One primary keyword = one page. Check existing pages first; improve the existing
  page instead of creating a competing duplicate (cannibalization check).
- Keyword evidence recorded in the brief: source, date, volume/difficulty if known.
  Never invent search volumes, rates, prices, or benchmarks.
- Study the current top results for intent, format, entities, questions, and gaps.
  Note their headings; never copy wording, structure wholesale, or examples.
- Keyword family (related, semantic, question forms) mapped by intent: each term
  goes to an H2/H3, an FAQ, or its own URL — placed naturally, never stuffed.
- Brief approved before drafting (`templates/article-brief.md`): audience, intent,
  answer-block draft, outline, example numbers, FAQ list, internal-link plan,
  schema plan, sources, author, updated date, one relevant call to action.

## 3. What every article must contain
1. **Title** ≤60 characters, primary keyword early, honest benefit; unique sitewide.
2. **Meta description** ≤160 characters: primary term, a family variant, a real
   reason to click. No clickbait the page does not deliver.
3. **One H1** matching search intent; visible breadcrumb with matching schema.
4. **Direct answer block** (40–60 words) right after the intro: the definition,
   formula, or step summary an answer engine can quote as-is.
5. **Quick-facts table**: entities, inputs, outputs, key numbers with sources.
6. **Semantic H2/H3 sections**, one sub-question each: what, why, how (numbered
   steps), formula/method, comparison, when to use, common mistakes.
7. **Worked example** with real arithmetic shown step by step. The same numbers
   agree everywhere: defaults = example = FAQ = schema = images/video captions.
   Example values are labelled as examples; live prices/rates are user-entered or
   sourced with a date.
8. **Evidence**: every factual claim sourced or attributed ("According to
   [source]…") with a working link; a sources section at the end.
9. **One FAQ block**, 6–8 distinct question-form queries, answers of 2–4 sentences.
   Visible FAQ text and FAQ schema are identical — never schema-only questions.
10. **Internal links**: hub/category page, 2 sibling articles/tools, 1 next-step
    workflow page, 1 cornerstone where relevant; descriptive 2–5 word anchors,
    never "click here", never links to dead or duplicate URLs.
11. **Author box + updated date** (E-E-A-T, section 6), featured image with honest
    alt text, Open Graph image 1200×630 uncropped.
12. **One relevant CTA** (try the tool, read the next guide). No pop-up spam, no
    empty sections or headings, no placeholder text left live.

## 4. Top-article criteria (how "premium" is judged)
- A reader finishes able to act, and would bookmark or share it without being asked.
- It covers the topic more completely and clearly than the pages it competes with:
  better example, clearer table, mistakes and limits the others skip.
- Every number checks out; every link works; nothing contradicts itself.
- It reads like a professional human wrote it: varied sentence length, plain
  specific language, the reader's own words, zero robotic repetition.
- It is the best page on the site for its one keyword — and links out to siblings
  instead of competing with them.

## 5. SEO / AEO / GEO settings
- **SEO**: intent match, keyword in title/H1/URL/intro/meta, logical heading
  hierarchy, canonical self-referencing and indexable, in sitemap, fast mobile
  rendering, no layout shift, compressed images with alt text.
- **AEO**: question-form headings, the 40–60 word direct answer, step lists,
  definitions in plain "X is…" form, FAQ schema matching visible FAQs.
- **GEO**: clear named entities, one fact per sentence in key sections, attributed
  sourced claims, comparison tables machines can parse, author identity, brand
  name used consistently, llms.txt entry (title, URL, one-line summary).
- Structured data: Article + BreadcrumbList always; FAQPage only for the visible
  FAQ; HowTo only for real visible steps. JSON-LD must parse with zero errors and
  describe only what is on the page. No fake ratings, reviews, prices, or offers.
- Indexing: request within quota in priority order; submit sitemap to Bing;
  never spam resubmissions. Indexing is the search engine's decision — say so.

## 6. E-E-A-T settings
- Real author name and short bio showing relevant experience; author page linked.
- Published and updated dates visible and honest; update the date only when the
  content genuinely changes, and note what changed for major revisions.
- First-hand signals: own worked example, own screenshots/data where possible,
  method explained so a reader can reproduce the result.
- Authoritative external links for claims beyond our expertise; health, legal,
  tax, and finance content carries estimate/not-advice wording where it applies.
- Corrections policy in practice: when an error is found, fix it everywhere the
  number appears (page, FAQ, schema, video, social) and re-verify live.

## 7. Strict loop (never skip, never deliver early)
1. **Write** from the approved brief only.
2. **Test** draft and live page item by item against this sheet and
   `checklists/qa-checklist.md`; grade each item PASS / PARTIAL / MISSING-BAD
   with evidence, not assumption.
3. **Fix** every deficiency, smallest safe change first, backup before live edits,
   one writer at a time; regenerate schema from visible content; re-test after
   each fix — a fix counts only when the re-test passes live.
4. **Final human-written check**: read the whole article aloud. Informational
   intent, real example, varied sentences, limits admitted, no filler openers,
   no repeated lines, no invented stats. Rewrite anything generic.
5. **Deliver** the article plus a short report: what was missing, what was fixed,
   what remains PARTIAL and why. Never claim 100% from a summary.
- Any MISSING-BAD item (wrong numbers, invalid schema, broken links, missing
  answer block, invented claim) blocks delivery until fixed and re-tested.

## 8. Publish settings and live verification
- Verify live after publish: title, meta, canonical, H1 count, schema parses,
  OG tags/image, sitemap and llms.txt contain the URL, internal links resolve,
  mobile layout has no overlap or off-screen tables, images load.
- Related video embed only where the video matches this exact topic/tool, in the
  site's standard frame; captions present; numbers in video = numbers in article.
- Measure after 2–4 weeks (Search Console impressions/clicks/position, AI prompt
  share-of-voice). Improve the same page; never publish a near-duplicate.
  High-impression/low-click pages follow `docs/gsc-high-impression-low-click-testing.md`:
  baseline first, one change set, re-measure in 7–10 days, revert if worse.

## 9. Final report (mandatory, every article)
Report in plain language: article URL, primary keyword, what was written, test
results (PASS/PARTIAL/MISSING-BAD counts with the partial items named), fixes
applied and re-verified live, indexing requested or queued, and what remains.
Separate clearly: done and verified / done but unverified / still owed.

## 10. Interactive and chart content (static fallback first)
- Every chart, calculator embed, or animated element must ship with a static
  fallback that carries the same information without JavaScript: a data table
  with the plotted values, a caption stating what the chart shows and its
  source/date, and alt text that states the takeaway, not "chart image".
  Search and AI answer engines read the table and caption; the animation is
  decoration for humans, never the only copy of the data.
- Numbers in the chart, the table, the caption, and the article text must
  agree exactly. If one changes, all change in the same edit.
- Animation must not hurt Core Web Vitals: reserve the element's final size
  before it loads (no layout shift / CLS), never make the animated element
  the largest contentful paint (LCP) candidate, load animation code after
  the article text, and respect `prefers-reduced-motion`.
- If the interactive element cannot meet the fallback + table + caption rule,
  publish the static table and caption alone. A readable table beats a
  broken or invisible widget.

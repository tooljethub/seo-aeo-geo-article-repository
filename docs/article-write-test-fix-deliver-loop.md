# Article Write → Test → Fix → Human Check → Deliver Loop

Owner standard (Shahaab, 2026-12-17): an article is not finished when it is written. It is finished only after it has been tested, every deficiency found has been edited and set right, a final human-written check has passed, and the user receives a genuinely informational article. Anyone using this repository must get real benefit, not a first draft.

## The loop (never skip, never deliver early)

1. **Write** — from an approved brief/blueprint only: research, keyword family, cannibalization check, outline, 40–60 word direct answer, semantic H2/H3 chunks, worked example, FAQ, sources, internal-link plan. Human, simple, specific writing; every number sourced or labelled example.
2. **Test** — audit the draft (and, after publish, the live page) against the strict roles and `checklists/qa-checklist.md`. Separate every item into PASS / PARTIAL / MISSING-BAD with evidence: title/meta/H1/canonical, answer block, quick-facts table, worked-example arithmetic, FAQ count and FAQ schema = visible FAQ, Article/Breadcrumb schema valid JSON, author + updated date, sources, featured image + alt, related live video only where the tool matches, internal links and anchors, blog/archive cards, sitemap, llms.txt, OG, mobile, speed.
3. **Fix** — edit every deficiency found, smallest safe change first, backup before live edits, one writer at a time. Do not change slug/title/meta that already pass. Regenerate schema from visible content; never hand-write JSON-LD without validating it parses. Re-test after each fix; a fix is done only when the re-test passes live.
4. **Final human-written check** — read the full article aloud as a professional human writer would: informational intent first, real worked example, varied sentence length, reader's own words, limits admitted ("this breaks when…"), no robotic tone, no repeated lines, no filler openers, no invented stats/benchmarks/testimonials. If a paragraph could appear unchanged on any site, rewrite it with this article's example, data, or angle.
5. **Deliver** — give the user the informational article plus a short report: what was missing, what was fixed, what remains PARTIAL and why. Never claim 100% from a summary; claim only what was verified. No ranking, traffic, citation, or income guarantee.

## Stop rules

- Any MISSING-BAD item (invalid schema, wrong numbers, broken links, missing answer block, invented claim) blocks delivery until fixed and re-tested.
- PARTIAL items are reported honestly with the reason; they are fixed when safe, never hidden.
- Researcher / Keyword Planner / Blueprint / Outreach quality is proven by process records (brief, keyword evidence, outreach log), not by the live page alone — keep those records with the article.

## Why this exists

Proven on ToolJet Hub's 4 guides (2026-12-17): the first premium edit looked complete, but a strict re-audit still found one invalid FAQ schema and several partial items. Writing is step one; testing, fixing, and the human check are what make the article premium.

# SEO / AEO / GEO Article Optimizer

An installable skill + prompt pack that helps any AI agent (Muse, GPT, Gemini, Claude, others) research, plan, write, and QA articles that are:

- **SEO** — findable in classic search (intent, title/meta, headings, internal links, schema)
- **AEO** — answerable by answer engines (direct answer first, FAQ, definitions, steps)
- **GEO** — citable by generative engines (entities, facts with sources, structured data, llms.txt readiness)

> Honest promise: this system improves the *quality signals* search and AI engines reward. It does **not** guarantee ranking, traffic, or income. Ranking also depends on domain authority, competition, indexing, and time.

## Status
- v0.2, built from ToolJet Hub locked rules (200+ tools live, audited 2026-12) + Ghulam Ali channel synthesis in own words: `docs/ghulam-ali-channel-synthesis.md` (GEO/AEO 4 layers, answer-first 40–60 words, semantic chunks, competitor decomposition, cluster assignment, prompt share-of-voice). No copied transcripts.
- Methods: [technical SEO 8-point audit](docs/technical-seo-8-point-audit.md) · [backlink method: quality over quantity](docs/backlink-method-quality-over-quantity.md) · [free backlinks post-video plan](docs/free-backlinks-post-video-plan.md) · [SEO traffic 5-point refresh](docs/seo-traffic-5-point-refresh.md) · [GSC high-impression low-click testing](docs/gsc-high-impression-low-click-testing.md) · [complete article rules and settings](docs/complete-article-rules-and-settings.md) · [article roles — strict](docs/article-roles-strict.md) · [write → test → fix → human check → deliver loop](docs/article-write-test-fix-deliver-loop.md) · [article 36 tricks, keywords & complete-structure rule](docs/article-36-tricks-keywords-complete-structure-2026-12-20.md) — legitimate earned links only, never paid/spam.

## How to use
1. Give the agent `SKILL.md` (or install as a skill).
2. Run prompts in order: `prompts/01-research.md` → `02-keyword-family.md` → `03-outline.md` → `04-write.md` → `05-qa.md`.
3. Fill `templates/article-brief.md` before writing. Never write without a brief.
4. Pass `checklists/qa-checklist.md` before publishing.
5. Never deliver a first draft: write → test → fix every deficiency → final human-written check → deliver the informational article with a missing/fixed/partial report (`docs/article-write-test-fix-deliver-loop.md`).

## All guides

- [Article structure (SEO + AEO + GEO)](docs/article-structure.md)
- [Keyword family method](docs/keyword-family-method.md)
- [Human writing rules (anti-robotic)](docs/human-writing-rules.md)
- [Schema + internal linking](docs/schema-internal-linking.md)
- [GSC long-tail regex strict rule](docs/gsc-long-tail-regex-strict-rule.md)
- [GSC filters, competitor gap & easy-rank strict rule](docs/gsc-filters-competitor-gap-strict-rule.md)
- [Google update & spam policies strict rule](docs/google-update-spam-policies-strict-rule.md)
- [Compatibility, discoverability & growth playbook](docs/compatibility-and-growth.md)
- [Competitor inspiration: MagicAI SEO + PDF SEO Tools](docs/competitor-inspiration-magicaiseo-pdfseotools.md)
- Special prompt: [RankBlueprint Pro](prompts/rankblueprint-pro.md)

## Core rules (non-negotiable)
1. One primary keyword = one page. No cannibalization.
2. Never invent numbers, rates, volumes, or benchmarks. Source or label as example.
3. Human writing: real examples, varied sentences, no robotic repetition.
4. Answer first, then explain. H1 once, H2/H3 hierarchy.
5. Internal links: descriptive anchors, hub + siblings + workflow.
6. Schema matches visible content exactly (FAQ schema = visible FAQs).
7. Verify live after publish: title, meta, canonical, sitemap, llms.txt, OG tags.

## Agent power routing

Plan before code, run only the role the task needs, verify before shipping:
see [docs/agent-power-routing.md](docs/agent-power-routing.md) for the phase
loop (Discuss → Plan → Execute → Verify → Ship), role table, full-power
option menu, review gate, selective skill rule and honest AI platform
compatibility (Muse, Claude Code, Antigravity, Gemini CLI, Cursor, Codex,
GitHub Copilot, Windsurf). Machine-readable summary: [llms.txt](llms.txt).

## License
Own authored material. MIT for code/templates unless stated otherwise.

## Owner standard (2026-12-14)
Learn complete best methods for website ranking, tools-website SEO/AEO/GEO optimization, every fix type, article writing in full detail, and best application method. Everything must be excellent, human, non-robotic.

## For AI Agents

Read [AI-RULES.md](AI-RULES.md) and [AGENTS.md](AGENTS.md) first — small steps, testing, and final report rules for Muse and every AI.

## Works with Muse, Gemini, Claude & other AI tools

| AI tool | Suitable for | How to use |
|---|---|---|
| **Muse (Meta Muse)** | Full workflow: research, small steps, testing, final report | Point Muse to this repo / `AI-RULES.md`, then give one small task |
| **Google Gemini / Gemini CLI** | Research, drafting, code help, long-context review | Share the repo link or paste `SKILL.md` / `AI-RULES.md` |
| **Claude / Claude Code** | Agent skills, audits, writing, code changes | Copy a skill folder or reference `SKILL.md` in your prompt |
| **ChatGPT / Codex** | Planning, code, article and caption drafting | Give the repo URL + the exact file to follow |
| **Cursor / Windsurf / Muse** | Website & plugin development inside your editor | Open the cloned repo as workspace context |
| **Perplexity** | Source-backed research before you build | Ask it to summarise the repo, then verify live yourself |
| **Specialist tools** | WordPress, Ghost, Medium drafts, docs sites | Use this repo for the plan/checklist, the specialist tool for production |

No lock-in: these are plain Markdown skills, prompts and checklists — any AI that can read files or a URL can follow them. API keys, if a workflow needs one, stay in your own secure storage, never in this repo.

## 60-second quick start

1. Clone or download this repo.
2. Open `AI-RULES.md` first — small steps, verify live, test, then final report.
3. Give your AI one prompt: *"Read AI-RULES.md and README.md, do only step 1, show proof, then stop and report."*
4. Check the output yourself before publishing anything.

Team method: [agent + subagent division, no-stop, testing & final report](docs/agent-subagent-division-no-stop-testing-2026-12-20.md) — Coordinator/Technical/On-page/Off-page/AEO/GEO/Console-&-hosting/Testing agents, each with its own subagents; work never stops before completion; point-by-point testing; final complete report.

Keywords people search for: SEO article writing, how to write an SEO article, AEO content, answer engine optimization, GEO citations, generative engine optimization, AI visibility, get cited by ChatGPT, content brief template, article outline, blog post structure, information gain, content gap analysis, topical authority, content refresh, FAQ schema, human-written article, pre-publish checklist.

If this saved you time, a ⭐ star helps other builders find it — earned only, never bought or faked. Issues and pull requests welcome.

Testing loop: [nonstop work, testing loop & user-language reporting](docs/nonstop-testing-loop-user-language-2026-12-20.md) — check/fix/check until complete, final report only when complete, owner updates in the user's language (Roman Urdu).

Live example: [ToolJet Hub — 200+ free calculators](https://tooljethub.com)

## ToolJet Hub — Free Online Calculators and SEO / AEO / GEO Resources
Live proof site: [ToolJet Hub](https://tooljethub.com) · Sister repo: [seo-aeo-geo-agent-skills](https://github.com/tooljethub/seo-aeo-geo-agent-skills).

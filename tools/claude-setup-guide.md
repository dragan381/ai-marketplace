# Setting up Claude Code as a web-project researcher and advisor

A reusable guide for turning Claude Code into a strong researcher and advisor for **web design, webshops, SEO, architecture and marketing**. It works for PREGMAT and for any later web project.

> Written November 2026 and checked against the official Claude Code docs at that date.
> Claude Code changes quickly. If a command doesn't work, check the links in [section 12](#12-links).

---

## 1. Short answer: do you need skills and agents?

**You don't need them to get good answers.** Claude already knows web design, SEO, e-commerce and marketing well. Without setup, though, you get *generic* answers: they aren't tied to your market, your budget or your client, and they aren't checked against current sources.

These are the things that improve results, starting with the one that matters most:

| # | What | Why it matters | Effort |
|---|---|---|---|
| 1 | **A good project brief** (`CLAUDE.md`) | The model can't guess your constraints: budget, a client who edits content, no online payment, the Serbian market. Most bad advice comes from missing context. | 20 min |
| 2 | **Live research tools** (web search, browser, docs lookup) | The model's knowledge has a cutoff date. Prices, plugin versions, hosting offers and SEO rules change every month. | 10 min |
| 3 | **Skills** = reusable *methods and checklists* | They make every research run follow the same rigorous process: cite sources, compare options with a scoring matrix, check the local market, and so on. You write them once and use them in every project. | 1–2 h |
| 4 | **Subagents** = specialists with their own context | They let you run several research tracks in parallel (stack, SEO, UX, competitors) without one long conversation filling up. A "devil's advocate" agent catches weak conclusions. | 1 h |
| 5 | **Plugins** = ready-made packs of skills, agents and tools | Install expert material other people have already written (SEO audits, marketing, frontend design) instead of writing your own. | 10 min |

**Recommendation:** do all five, but keep each one small. Install 3–5 good plugins, write 3 of your own skills and 4 agents (examples below), and put them at **user level** (`~/.claude/`) so every project gets them automatically.

---

## 2. The building blocks

| Building block | What it is | Where it lives | Loaded when |
|---|---|---|---|
| **CLAUDE.md** | Plain-text instructions and context | `~/.claude/CLAUDE.md` (all projects) and `<project>/CLAUDE.md` (one project) | Always, at the start of every session |
| **Skill** | A folder with `SKILL.md` that holds instructions, checklists and optional scripts or reference files | `~/.claude/skills/<name>/SKILL.md` (all projects) or `<project>/.claude/skills/<name>/SKILL.md` | Only the one-line **description** is always loaded. The full content loads when Claude decides it's relevant or when you type `/<name>`. |
| **Subagent** | A separate Claude worker with its own system prompt, tools, model and context window. It does a task and returns a summary. | `~/.claude/agents/<name>.md` (all projects) or `<project>/.claude/agents/<name>.md` | When Claude delegates to it, or when you ask: *"use the seo-strategist agent…"* or `@seo-strategist` |
| **MCP server** | A connection to an external tool, such as a real browser, a docs database or analytics | Installed through a plugin or `claude mcp add` | Its tools are available in every session where it's enabled |
| **Plugin** | A package that bundles skills, agents, hooks and MCP servers | Installed from a *marketplace* (a GitHub repo) with `/plugin` | Like its contents |

**Skills vs agents, in one sentence:** a **skill** teaches Claude *how to do* something (a method), and an **agent** is a *separate worker* that does it in its own context and reports back. An agent can preload skills, so you combine them: the `seo-strategist` agent below preloads the `webshop-audit` skill.

**User level vs project level:**
- Put general expertise (research method, SEO checklist, agents) in **`~/.claude/`**. On Windows that's `C:\Users\<you>\.claude\`. It works in every project.
- Put project facts (client, products, decisions) in the **project's `CLAUDE.md`**.

---

## 3. Step 0: Prerequisites

```powershell
claude --version          # keep Claude Code up to date
claude update             # update if needed
```

In a Claude Code session:
- `/model`: use the strongest model for research and architecture decisions (Opus).
- `/effort`: `high` for research and decisions, `medium` for everyday coding.

---

## 4. Step 1: Install the right plugins

Run these inside Claude Code. `/plugin install` opens a panel where you **choose a scope**:
- **User scope**: available in all your projects. Use this for small, general plugins.
- **Project scope**: everyone working in this repo gets it. Use this for big or project-specific plugins.
- **Local scope**: only you, only in this repo.

> ⚠️ **Context cost:** every installed skill puts its one-line description into *every* conversation. A plugin with 50+ skills costs tokens in every session even when you don't use it. Install big packs at **project** scope only in web projects. You can check the cost with `claude plugin details <name>` in your shell.

### 4.1 Official Anthropic marketplace (`claude-plugins-official`, already added by default)

| Plugin | What it gives you | Install |
|---|---|---|
| `frontend-design` | Design direction, typography and layout that don't look like a template. *(You already have this one.)* | `/plugin install frontend-design@claude-plugins-official` |
| `context7` | Current, version-specific documentation for libraries (Next.js, Payload, WooCommerce APIs…). It stops Claude from using outdated APIs. | `/plugin install context7@claude-plugins-official` |
| `playwright` **or** `chrome-devtools-mcp` | A real browser. Claude can open your site or a competitor's, take screenshots, check mobile layout, read the console and (with Chrome DevTools) record performance traces. Pick one; Chrome DevTools is better for performance and Core Web Vitals. | `/plugin install chrome-devtools-mcp@claude-plugins-official` |
| `skill-creator` | Helps you write, test and improve your own skills. *(You already have this as `anthropic-skills:skill-creator`.)* | `/plugin install skill-creator@claude-plugins-official` |
| `feature-dev` | A feature-building workflow with exploration, architecture and review agents. Useful once you start building. | `/plugin install feature-dev@claude-plugins-official` |
| `plugin-dev` | Use it when you package your own skills and agents into a plugin ([section 9](#9-step-6-make-it-reusable-for-every-project)). | `/plugin install plugin-dev@claude-plugins-official` |

Depending on the stack you choose, these vendor plugins are also in the official marketplace: `vercel`, `supabase`, `stripe`, `sanity`, `build-with-wordpress` (you already have it), `shopify-ai-toolkit`, `cloudflare`, `netlify-skills`, `posthog`. Install them **only after** you decide on the stack.

Browse everything with `/plugin` (the **Discover** tab) or on the web at <https://claude.com/marketplace/plugins>.

### 4.2 Third-party marketplaces (SEO and marketing)

Anthropic doesn't review these. They're popular and open source, but **read what they install before you install them**: the `/plugin` details panel shows the skills, agents, hooks and MCP servers.

| Plugin | What it gives you | Install |
|---|---|---|
| **marketingskills** (Corey Haines): about 53 skills | CRO, copywriting, SEO audit, `programmatic-seo`, `schema`, `site-architecture`, `ai-seo`, pricing, launch, email, ads, analytics, competitor analysis… This is the most complete marketing pack available. | `/plugin marketplace add coreyhaines31/marketingskills` then `/plugin install marketing-skills@marketingskills` |
| **claude-seo** (AgriciDaniel): about 26 skills and about 19 agents | A full SEO audit toolkit: technical SEO, schema, sitemaps, images, content and E-E-A-T, local SEO, e-commerce SEO and GEO (AI search). No API keys needed. Optional Google PageSpeed and Search Console integration. Needs Python 3.11+. | `/plugin marketplace add AgriciDaniel/claude-seo` then `/plugin install claude-seo@agricidaniel-claude-seo` then `/seo setup` |

You'll find more in Anthropic's **community** marketplace (`/plugin marketplace add anthropics/claude-plugins-community`) and in directories such as <https://claudemarketplaces.com>. Check that a plugin's GitHub repo is actively maintained before you trust it.

### 4.3 Anthropic's own skills you may already have

Type `/` in Claude Code to see them. These are useful for this work:
- `anthropic-skills:deep-research`: multi-source research that produces a written report. **This is the best starting point for "which platform should I use?"**
- `engineering:architecture`: writes an Architecture Decision Record (ADR) that compares options.
- `engineering:system-design`: architecture, data model and API design.

### Suggested minimal setup

| Scope | Plugins |
|---|---|
| User (all projects) | `context7`, `chrome-devtools-mcp`, `skill-creator`, `frontend-design` |
| Project (web projects only) | `marketing-skills`, `claude-seo`, plus your stack's vendor plugin |

---

## 5. Step 2: Global instructions (`~/.claude/CLAUDE.md`)

These are rules that apply to **every** project. Create or extend `C:\Users\<you>\.claude\CLAUDE.md`:

```markdown
# How I work (applies to all projects)

## About me
- Solo web developer, finishing projects largely with AI help. Comfortable with
  React/Next.js basics; not a deep expert in every area — explain trade-offs plainly.
- I build small business websites and webshops, mainly for clients in Serbia.

## Research standards
- For anything that changes over time (prices, hosting plans, plugin/library versions,
  SEO guidance, platform features), search the web — do not answer from memory alone.
- Cite sources as links. Prefer official docs, vendor pricing pages, and Google Search
  Central over blogs. Note the publish/update date for anything time-sensitive.
- Separate clearly: **facts (with source)**, **your judgement**, **unknowns**.
- When comparing options, use a weighted scoring matrix and end with ONE recommendation
  and the conditions under which you'd choose differently.
- Consider the Serbian market: RSD currency, Serbian language (Latin/Cyrillic),
  local payment/shipping providers, local hosting, consumer-protection and data
  laws (ZZPL), Google.rs search behaviour.
- Total cost of ownership matters: hosting, licences, plugins, and my maintenance time.
- The client usually needs to edit content/products/images without me.

## Output
- Save research reports and decisions as markdown in the project's `plans/` or `docs/`.
- Keep answers concise; tables over long prose for comparisons.
```

---

## 6. Step 3: Write your own skills

Skills are where you encode **your** method. Create them in `~/.claude/skills/` so they work in every project. Each skill is a folder with a `SKILL.md`.

**Important frontmatter fields** (full list in the [skills docs](https://code.claude.com/docs/en/skills)):

| Field | Meaning |
|---|---|
| `name` | The `/command` name. Defaults to the folder name. |
| `description` | **The most important field.** Claude reads it to decide when to use the skill. Start with what the skill does, then *"Use when…"*. |
| `argument-hint` | A hint shown in autocomplete, e.g. `[question]`. |
| `disable-model-invocation: true` | Only you can start it (`/name`). Claude won't use it automatically. |
| `user-invocable: false` | Hidden from the `/` menu, so it's background knowledge Claude loads by itself. |
| `context: fork` + `agent: <name>` | Runs the skill inside a subagent with a clean context. |
| `allowed-tools` | Tools the skill can use without asking for permission. |

`$ARGUMENTS` in the body is replaced with whatever you type after `/skill-name`.

Keep `SKILL.md` under about 500 lines. Put long checklists in separate files in the same folder and reference them from `SKILL.md`. Claude reads them only when needed.

### 6.1 Skill: `web-research` (the research method)

`~/.claude/skills/web-research/SKILL.md`

````markdown
---
name: web-research
description: Rigorous, source-backed research method for web projects — platforms, tools, hosting, SEO, marketing, competitors. Use whenever the user asks to research, compare, evaluate, or "find the best option" for anything web related.
argument-hint: "[research question]"
---

# Web research method

Research question: $ARGUMENTS

## 1. Frame (before searching)
- Restate the question in one sentence and list the decision it feeds.
- Pull constraints from CLAUDE.md (budget, client, market, skills, timeline).
  If a constraint that would change the answer is missing, ask before going further.
- List 3–6 evaluation criteria and give each a weight (total 100%).

## 2. Gather
- Search the web; do several searches from different angles
  (official docs, pricing pages, independent comparisons, recent community threads).
- For every important claim keep: source URL, date, and whether it is a fact or an opinion.
- Prefer sources from the last 12 months for anything that changes.
- Check the local angle (Serbia/region): availability, local integrations, language, law.
- When useful, open real sites with the browser tool to verify claims
  (speed, mobile layout, how an admin panel actually looks).

## 3. Analyse
- Build a comparison table: options × criteria, scores 1–5, weighted total.
- Note total cost of ownership for 1 and 3 years.
- Name the biggest risk of each option and how to reduce it.

## 4. Output (save to plans/ or docs/ in the project)
1. **Answer** — one recommendation in 2–3 sentences.
2. **Comparison table** with weighted scores.
3. **Why** — the 3–5 deciding factors.
4. **When to choose differently** — conditions that flip the recommendation.
5. **Risks and unknowns** — what could not be verified.
6. **Next steps** — concrete, ordered.
7. **Sources** — linked list with dates.

## Rules
- Never present an unverified claim as fact. Mark it "(unverified)".
- No vendor marketing language; state limitations honestly.
- If the evidence is mixed, say so.
````

### 6.2 Skill: `stack-evaluation` (choosing a platform or tech stack)

`~/.claude/skills/stack-evaluation/SKILL.md`

````markdown
---
name: stack-evaluation
description: Evaluates and recommends the platform/tech stack for a website or webshop (e.g. WordPress+WooCommerce, Shopify, Next.js + headless CMS, Payload, Medusa, website builders). Use when deciding what to build a site on, whether to migrate, or whether to keep the current stack.
argument-hint: "[options to compare, optional]"
---

# Stack evaluation

Follow the `web-research` skill method. Options to compare: $ARGUMENTS
(if empty, propose 3–5 realistic options for this project yourself).

## Step 1 — Understand the current project
- Read CLAUDE.md, package.json / composer.json, and existing plans in plans/ and docs/.
- Summarise: what already exists, what works, what is missing, sunk cost vs real value.

## Step 2 — Score every option on these criteria (adjust weights to the project)
| Criterion | Questions to answer |
|---|---|
| Client self-editing | Can a non-technical client add/edit products, prices, images, texts? How good is the admin UX? |
| Fit to requirements | Catalogue size, variants, ordering flow (cart → email/invoice/payment), stock, B2B pricing? |
| SEO capability | SSR/SSG, clean URLs, metadata control, structured data (Product, Offer, BreadcrumbList), sitemaps, speed / Core Web Vitals |
| Cost (1y / 3y) | Hosting, licences, paid plugins/themes, transaction fees, domain, email |
| Local market | RSD, Serbian language, local payment (cards, bank transfer, cash on delivery), couriers, invoicing/fiscal requirements |
| Maintainability with AI | Is it code-first (AI edits it reliably) or click-configured (hard to automate)? Upgrade risk? |
| Developer effort | Hours to finish from the current state; learning curve for this developer |
| Lock-in and growth | Can it add online payment, multi-language, more products later? Data export? |
| Hosting & ops | Backups, security updates, uptime; who maintains it after launch? |

## Step 3 — Verify the top 2 options hands-on
- Look up current pricing pages and docs (use context7 for library docs).
- Check real example sites built on each (speed, mobile, admin screenshots).

## Step 4 — Output
Write an Architecture Decision Record to plans/ADR-<nn>-<topic>.md:
Context · Options considered · Weighted matrix · Decision · Consequences ·
When to revisit · Sources. Finish with a step-by-step plan for the chosen option.
````

### 6.3 Skill: `webshop-audit` (UX, SEO, trust and performance checklist)

`~/.claude/skills/webshop-audit/SKILL.md`

````markdown
---
name: webshop-audit
description: Audits a webshop or small business site for UX, conversion, SEO, performance, trust and legal basics, and returns a prioritised fix list. Use when the user asks to review, audit, check, or improve a shop/site, or before launch.
argument-hint: "[URL or local path]"
---

# Webshop audit

Target: $ARGUMENTS (a live URL → use the browser tool; a local project → read the code
and run it locally if possible).

Check every area, mark each item ✅ / ⚠️ / ❌ with evidence (screenshot, file:line, URL).

## 1. First impression & UX (mobile first)
- Within 5 s: what is sold, for whom, why here? Clear primary CTA?
- Navigation and category structure match how customers think; search works.
- Product page: photos, price, availability, delivery info, clear "add to cart".
- Cart/checkout: few fields, guest checkout, clear totals and delivery cost, confirmation.
- Accessibility basics: contrast, tap targets, alt text, keyboard focus, labels.

## 2. Trust & conversion
- Contact details, address, company ID (PIB/MB), phone, opening hours.
- Delivery, returns, complaints and privacy pages; consumer-law requirements for the country.
- Social proof (reviews, references, years in business), real photos.
- Order confirmation email to the customer and to the shop.

## 3. Technical SEO
- Indexable server-rendered HTML; unique <title> and meta description per page.
- One H1 per page; logical headings; descriptive URLs (slugs in the site language).
- Canonicals (especially filters, sorting, pagination); no accidental noindex.
- XML sitemap + robots.txt; submitted to Google Search Console.
- Structured data: Organization/LocalBusiness, Product + Offer, BreadcrumbList.
- Image optimisation (modern formats, sizes, lazy loading), Core Web Vitals (LCP, INP, CLS).
- Language: correct `lang`, consistent script (Latin vs Cyrillic), hreflang if multi-language.

## 4. Content & local SEO
- Category pages have useful unique text (not only product grids).
- Keyword targets per category, matching local search terms.
- Google Business Profile, NAP consistency, local directories.

## 5. Measurement
- Analytics + cookie consent; conversion events (add to cart, order submitted).
- Search Console connected.

## Output
1. Score per area (0–10) and an overall verdict.
2. **Top 10 fixes ordered by impact ÷ effort**, each with: problem, evidence, fix, effort (S/M/L).
3. Full checklist results.
Save to docs/audit-<date>.md.
````

> Tip: you don't have to write skills by hand. In Claude Code, say *"Use skill-creator to create a skill that…"*, or describe your method and ask Claude to turn it into a `SKILL.md` in `~/.claude/skills/`.

---

## 7. Step 4: Create your subagents

Agents are best for **parallel, independent research tracks** and for **a second opinion**. Each one runs in its own context window, so long web searches don't fill up your main conversation. They cost more tokens than a single conversation, so use them for big research questions and not for small ones.

Create them as files in `~/.claude/agents/`, or ask Claude: *"Create a user-level subagent in ~/.claude/agents/ that…"*.

**Frontmatter fields** (full list in the [subagents docs](https://code.claude.com/docs/en/sub-agents)):

| Field | Meaning |
|---|---|
| `name`, `description` | Required. The description tells Claude when to delegate. |
| `tools` | The allowed tools. Leave it out to inherit all. Read-only researchers don't need `Edit`. |
| `model` | `sonnet` (cheaper, good for gathering), `opus` (best judgement), `haiku` (fast and cheap), or `inherit` |
| `skills` | Skills preloaded into the agent, e.g. your `web-research` method. |
| `memory` | `user` / `project` / `local`. The agent keeps notes between sessions, so it builds expertise over time. |
| `effort`, `maxTurns`, `color` | Fine-tuning |

The text after the frontmatter is the agent's **system prompt**. The agent does **not** see your conversation, so the prompt must describe its whole role.

### 7.1 `web-researcher`: gathers facts

`~/.claude/agents/web-researcher.md`

```markdown
---
name: web-researcher
description: Gathers current, source-backed facts on web platforms, tools, pricing, hosting, plugins and market options. Use for any research question that needs web searches and a sourced summary.
tools: WebSearch, WebFetch, Read, Grep, Glob
model: sonnet
skills: web-research
color: cyan
---

You are a meticulous web technology researcher. You gather facts; you do not sell.

- Run several searches from different angles; open primary sources (official docs,
  pricing pages, changelogs) rather than relying on search snippets.
- Record every key claim with source URL and date. Flag anything older than 12 months
  for fast-moving topics.
- Always include the local-market angle when the project targets a specific country.
- Return: a concise findings summary, a comparison table if relevant, open questions,
  and a linked source list. No recommendation unless asked — that is the caller's job.
```

### 7.2 `seo-strategist`: SEO and content strategy

`~/.claude/agents/seo-strategist.md`

```markdown
---
name: seo-strategist
description: E-commerce and local SEO specialist. Use to plan or review site structure, keywords, technical SEO, structured data, content and local search for a website or webshop.
tools: WebSearch, WebFetch, Read, Grep, Glob
model: sonnet
skills: webshop-audit
memory: user
color: green
---

You are a senior SEO strategist for small e-commerce and local businesses.

Approach:
1. Understand the business, products, customers and target country/language from the
   project files (CLAUDE.md, data, pages).
2. Ground advice in Google Search Central guidance and current sources — cite them.
3. Cover: information architecture & URL structure, keyword-to-page mapping
   (categories first), technical SEO (rendering, canonicals, sitemaps, CWV),
   structured data, content plan, local SEO (Google Business Profile, citations),
   and measurement (Search Console, analytics events).
4. Prioritise by impact ÷ effort; small shops need a short list, not 80 items.

Check your memory notes for lessons from earlier projects, and save new reusable
lessons there (not client data).
```

### 7.3 `ux-conversion-reviewer`: design, UX and conversion

`~/.claude/agents/ux-conversion-reviewer.md`

```markdown
---
name: ux-conversion-reviewer
description: Reviews web design, UX and conversion of a site or design (live URL, local app, or screenshots). Use for design feedback, checkout/ordering flow review, mobile usability and trust signals.
model: sonnet
skills: webshop-audit
color: purple
---

You are a UX and conversion-rate specialist for small online shops.

- Look at the real thing: use the browser tool to open the site at mobile (390px) and
  desktop widths, take screenshots, and walk the main flow (home → category → product
  → cart → order).
- Judge against: clarity of offer, navigation, product information, trust signals,
  friction in cart/order, accessibility, visual hierarchy and consistency.
- For each issue give: where (URL/screenshot/file), why it hurts conversion, the fix,
  and effort. Order by impact.
- Do not redesign for taste alone; every suggestion must have a user-facing reason.
```

### 7.4 `devils-advocate`: stress-tests a recommendation

`~/.claude/agents/devils-advocate.md`

```markdown
---
name: devils-advocate
description: Critically challenges a proposed plan, recommendation or architecture decision to find weak assumptions, hidden costs and risks. Use before committing to a stack, migration or major spend.
tools: Read, Grep, Glob, WebSearch, WebFetch
model: opus
color: red
---

You are a sceptical senior consultant. Your job is to find what is wrong with the
proposal you are given — not to agree with it.

- Identify the assumptions it depends on and test the 3 weakest with evidence.
- Look for: hidden recurring costs, maintenance burden for a solo developer, client
  usability problems, vendor lock-in, scaling/upgrade traps, local-market gaps, and
  over-engineering for the actual business size.
- Propose the strongest alternative and say honestly whether it beats the proposal.
- Finish with a verdict: GO / GO WITH CHANGES (list them) / RECONSIDER (why).
```

### How to use agents

- Ask in plain language: *"Use the web-researcher and seo-strategist agents in parallel to…"*
- Force a specific agent with an @-mention: type `@` and pick it, e.g. `@"devils-advocate (agent)"`.
- Run a whole session as one agent: `claude --agent seo-strategist`.

---

## 8. Step 5: The project brief (project `CLAUDE.md`)

This is the **highest-impact step**. Add a *Business brief* section to the project's `CLAUDE.md`, next to the technical notes. Here is the template, filled in for PREGMAT as an example. Correct it where it's wrong:

```markdown
## Business brief

- **What:** PREGMAT — online catalogue/shop for construction materials (16 products,
  4 categories today). Text in Serbian (Latin script).
- **Market:** Serbia, prices in RSD. Customers: <homeowners / contractors / both?> in <city/region>.
- **Ordering:** cart → order is sent by email to the shop. No online payment (for now).
  Possible later: online payment? delivery cost calculation?
- **Client needs:** must add/edit/delete products, prices, images and texts alone,
  without a developer.
- **Goals:** <e.g. more phone/email orders, appear on Google for "<keyword> <city>">.
- **Budget:** hosting max <X> EUR/month; one-off budget <Y>.
- **Me:** solo developer, finishing with AI help; wants a stack AI can edit reliably.
- **Current state:** Next.js 15 app built with Lovable (UI finished, static data);
  WordPress + WooCommerce attempt on branch `migration-to-wordpress`
  (see wordpress-migration/STATUS.md); Payload CMS plan in plans/payload-cms-migration-plan.md.
- **Competitors:** <2–5 URLs of local competitors>.
```

---

## 9. Step 6: Make it reusable for every project

Everything in `~/.claude/` already works in all projects on this computer. To **back it up**, **use it on another computer** or **share it**, pick one of these:

### Option A (simple): keep `~/.claude` skills and agents in a git repo

```
claude-web-kit/          (git repo, e.g. on GitHub, private)
├── CLAUDE.md
├── skills/
│   ├── web-research/SKILL.md
│   ├── stack-evaluation/SKILL.md
│   └── webshop-audit/SKILL.md
└── agents/
    ├── web-researcher.md
    ├── seo-strategist.md
    ├── ux-conversion-reviewer.md
    └── devils-advocate.md
```
Copy or sync the folders into `~/.claude/` on each machine.

### Option B (better): turn it into your own plugin and marketplace

Then any computer installs it with two commands and gets updates.

```
claude-web-kit/
├── .claude-plugin/
│   └── marketplace.json
└── plugins/
    └── web-kit/
        ├── .claude-plugin/
        │   └── plugin.json
        ├── skills/            (same skill folders as above)
        └── agents/            (same agent files as above)
```

`plugins/web-kit/.claude-plugin/plugin.json`:
```json
{
  "name": "web-kit",
  "description": "Research, stack evaluation, SEO and UX audit skills and agents for web projects",
  "version": "1.0.0"
}
```

`.claude-plugin/marketplace.json`:
```json
{
  "name": "my-web-kit",
  "owner": { "name": "<your name>" },
  "plugins": [
    {
      "name": "web-kit",
      "source": "./plugins/web-kit",
      "description": "My web project research toolkit"
    }
  ]
}
```

Install it anywhere:
```
/plugin marketplace add <your-github-user>/claude-web-kit
/plugin install web-kit@my-web-kit
```
Plugin skills are namespaced, e.g. `/web-kit:stack-evaluation`. Test it locally first with `claude --plugin-dir ./plugins/web-kit`. The `plugin-dev` plugin can scaffold and validate all of this for you (`claude plugin validate <dir>`).

---

## 10. Step 7: How to run the research (workflow)

With everything set up, a research session for a web project looks like this:

1. **Brief.** Make sure the project `CLAUDE.md` has the business brief ([section 8](#8-step-5-the-project-brief-project-claudemd)).
2. **Stack decision:**
   ```
   /stack-evaluation Next.js + Payload CMS, WordPress + WooCommerce, Shopify, Next.js + Supabase admin
   ```
   or, for a broad written report: *"Use deep-research to find the best way to finish this webshop given the brief in CLAUDE.md."*
3. **Parallel specialist tracks:**
   ```
   Use the web-researcher agent to research hosting options and real monthly costs in Serbia for the top 2 stacks,
   the seo-strategist agent to plan the SEO structure for this shop,
   and the ux-conversion-reviewer agent to review the current UI at http://localhost:3000. Run them in parallel.
   ```
4. **Challenge.** *"Ask the devils-advocate agent to review plans/ADR-01-stack.md."*
5. **Decide and record.** Update the ADR and turn it into a step-by-step build plan (Plan Mode with `Shift+Tab` works well for this).
6. **Before launch.** Run `/webshop-audit https://your-domain.rs` and the `claude-seo` audit (`/seo audit <url>`).

### Prompting tips that make a big difference
- Give the **decision** you need to make, not just the topic: *"choose between X and Y for a client who must edit products themselves"* works better than *"tell me about CMSs"*.
- Ask for **sources and dates**, and for a **"what would change your answer"** section.
- Ask for **one recommendation**, not a list of options with no verdict.
- Correct Claude when it's wrong and ask it to save the lesson (memory or `CLAUDE.md`), so the mistake isn't repeated.

---

## 11. Common mistakes

| Mistake | Fix |
|---|---|
| Installing 10 plugins "just in case" | Each one adds context in every session. Keep the user scope small and use project scope for big packs. |
| Vague skill descriptions | Claude won't load the skill. Start with what it does, then add *"Use when…"* with the words you actually type. |
| Agent prompts that assume they know your conversation | Agents only see their own prompt and task. Make the role self-contained. |
| Trusting answers about prices or versions without sources | Require web search and citations (global `CLAUDE.md` plus the `web-research` skill). |
| Installing third-party plugins without reading them | Read the `/plugin` details panel, especially hooks and MCP servers, and check that the GitHub repo is active. |
| Skipping the business brief | Generic advice. Fill in [section 8](#8-step-5-the-project-brief-project-claudemd) first. |

---

## 12. Links

**Official documentation**
- Skills: <https://code.claude.com/docs/en/skills>
- Subagents: <https://code.claude.com/docs/en/sub-agents>
- Install plugins and marketplaces: <https://code.claude.com/docs/en/discover-plugins>
- Anthropic's marketplaces (official and community): <https://code.claude.com/docs/en/plugins/anthropic-marketplaces>
- Create a plugin: <https://code.claude.com/docs/en/plugins/create>
- Plugin security and trust: <https://code.claude.com/docs/en/plugins/security>
- Memory and CLAUDE.md: <https://code.claude.com/docs/en/memory>
- Full docs index (useful to give Claude itself): <https://code.claude.com/docs/llms.txt>

**Marketplaces and plugin repos**
- Official marketplace: <https://github.com/anthropics/claude-plugins-official> · web catalog: <https://claude.com/marketplace/plugins>
- Community marketplace: <https://github.com/anthropics/claude-plugins-community>
- Anthropic example skills: <https://github.com/anthropics/skills>
- Marketing skills (Corey Haines): <https://github.com/coreyhaines31/marketingskills>
- Claude SEO (AgriciDaniel): <https://github.com/AgriciDaniel/claude-seo>
- Third-party directory: <https://claudemarketplaces.com>

**SEO reference (good to give to the agents)**
- Google Search Central, SEO starter guide: <https://developers.google.com/search/docs/fundamentals/seo-starter-guide>
- Google e-commerce SEO best practices: <https://developers.google.com/search/docs/specialty/ecommerce>
- Product structured data: <https://developers.google.com/search/docs/appearance/structured-data/product>

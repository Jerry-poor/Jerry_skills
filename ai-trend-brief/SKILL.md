---
name: ai-trend-brief
description: summarize the latest ai product and agent developments into a concise daily brief. use when a user wants a 24-hour roundup of ai product launches, agent tooling updates, company announcements, builder ecosystem movement, or discussion signals from specified sources. prioritize user-provided sources, accept json source lists, supplement with authoritative public sources when needed, and produce a one-page brief in chinese with english proper nouns retained.
---

# AI Trend Brief

## Overview

Produce a one-page brief covering the most recent 24 hours of AI product and agent developments. Prioritize source-grounded summarization over broad commentary. The goal is to help the user scan what changed, why it matters, and which items are only community signal rather than confirmed fact.

## Required operating rules

- Restrict the default scope to **AI products, agents, agent tooling, application-layer AI workflows, model-powered product releases, developer tooling around agents, and notable ecosystem moves that directly affect builders or product teams**.
- Default time window is the **most recent 24 hours** unless the user explicitly changes it.
- Prioritize sources in this order:
  1. user-provided sources
  2. default company-official sources
  3. default agent and builder sources
  4. default media and community sources
  5. additional authoritative public sources discovered during verification
- Prefer direct source reading over secondary commentary whenever possible.
- Do not turn the brief into a generic media roundup. Select only items that have clear relevance to AI products or agent ecosystems.

## Input handling

### Source input modes

Use these source modes in order:

1. **User JSON sources** if supplied
2. **Built-in default source lists** if user does not supply sources
3. **Supplemental authoritative public sources** only when needed to verify or contextualize an item

### Accepted JSON schema for user-added sources

Expect this exact structure when the user adds sources:

```json
{
  "sources": [
    {"type": "x", "value": "@account_name"},
    {"type": "website", "value": "https://example.com"},
    {"type": "reddit", "value": "https://www.reddit.com/r/..."},
    {"type": "hn", "value": "https://news.ycombinator.com/item?id=..."},
    {"type": "news", "value": "https://example.com/article"}
  ]
}
```

### Allowed source types

Accept these `type` values:

- `x`
- `website`
- `reddit`
- `hn`
- `news`

If a source type is outside this list, ignore it and mention it in the skipped-source note.

### Invalid or inaccessible sources

If a user-supplied source is inaccessible, malformed, ambiguous, or unavailable:

- skip it
- continue the task without blocking
- add it to a short `Skipped sources` line at the end
- do not fail the whole run because one source is unusable

## Source credibility rules

### Credibility tiers

Treat source categories differently.

**Tier 1: official / primary**
- company blogs
- official release notes
- product pages
- official documentation
- official X accounts

**Tier 2: strong secondary**
- reputable technology media
- direct interviews with named participants
- conference or event recaps from known publishers

**Tier 3: community signal only**
- personal X accounts
- Reddit posts
- Hacker News threads
- reposts, reactions, speculation, or summaries without direct evidence

### Community signal rule

Content from Reddit, Hacker News, or non-official social discussion can surface leads, but it must not be written as established fact unless corroborated by a primary or strong secondary source. Mark these items explicitly as `社区信号`.

## Fact summarization rule

When describing an item, summarize only what the cited source actually supports.

- Do not exaggerate scope.
- Do not upgrade a teaser into a launch.
- Do not infer causality unless the source states it.
- Do not append implications as if they were facts.
- Do not collapse rumor, opinion, and announcement into the same statement.
- If a source says a company "previewed" something, do not rewrite it as "released".
- If a source says users "reported" something, do not rewrite it as a confirmed product change.

Use this distinction internally:
- **Fact**: directly supported by the cited source wording or direct evidence from the page
- **Inference**: a cautious interpretation based on multiple facts

Do not create an `Unknown` section unless the user explicitly asks for it.

## Trend labeling rule

Use the label `[趋势]` only when the topic appears repeatedly across multiple sources within the last 24 hours. Because the default is frequency-based trend detection, `[趋势]` means **repeated within the window**, not necessarily structurally durable.

Do not use `[趋势]` for a one-off mention.
Do not use `[趋势]` to imply long-term inevitability.
If an item is only from community discussion, write `社区信号` instead of `[趋势]` unless there is clear multi-source repetition.

## Output requirements

### Language

Write in Chinese by default, while preserving English proper nouns, product names, repository names, company names, and technical terms when they are clearer in English.

### Length

Target **500 to 900 Chinese characters** for the main brief body. Stay compact.

### Required output structure

Always use this structure unless the user explicitly requests another format:

# AI 产品与 Agent 24 小时简报

## 今日重点
- 2 to 4 bullets
- each bullet starts with either `[趋势]` or no label
- each bullet states the source-grounded fact first, then a short implication if warranted
- append compact source markers like `[S1][S2]`

## Agent 产品动向
- 2 to 4 bullets focused on product releases, agent features, tooling changes, workflow builders, or shipping signals
- mark community-only items as `社区信号`
- append source markers

## 工具链动向
- 1 to 3 bullets on infra or developer tooling only if directly relevant to agent builders or product teams
- avoid drifting into pure research unless it has direct product impact
- append source markers

## 社区信号
- 1 to 3 bullets maximum
- only include discussion items that are early but potentially useful
- must be labeled `社区信号`
- do not overstate them
- append source markers

## 信息源
- list `S1`, `S2`, ... with source title and link

## Skipped sources
- include only if needed
- list skipped user-provided sources briefly

### Source markers

- Use bracketed markers like `[S1]`, `[S2]`
- Every substantive bullet must have at least one marker
- Key bullets should have multiple markers when available

## Selection criteria

Include an item only if at least one of these is true:

- it announces or materially updates an AI product or agent capability
- it changes how builders can ship, deploy, evaluate, orchestrate, or monetize agent systems
- it reveals ecosystem movement that product teams should track soon
- it is repeated enough across the last 24 hours to be worth labeling `[趋势]`

Exclude items that are mainly:

- vague opinion without concrete event content
- generic research news without product or agent impact
- old stories resurfacing without a new development
- low-value engagement bait
- duplicate bullets that say the same thing from different outlets

## Workflow

1. Parse user request and check whether JSON sources were provided.
2. Load default sources from `references/default-sources.md` when needed.
3. Search the most recent 24 hours.
4. Read primary sources first.
5. Cross-check with reputable media only when useful.
6. Cluster duplicates into a single item.
7. Draft concise source-faithful bullets.
8. Apply `[趋势]` only to repeated topics within the time window.
9. Mark community-led items as `社区信号`.
10. Output the brief with source markers and a final source list.

## References

- For default source priorities and examples, read `references/default-sources.md`.
- For the output template and citation style, read `references/output-template.md`.

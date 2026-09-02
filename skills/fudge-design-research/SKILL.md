---
name: fudge-design-research
description: Use Fudge when a user asks Grok Build to find website references, inspect how a captured website is designed, identify fonts or colors, compare design directions, review a website with examples, or apply captured design evidence while coding.
---

# Fudge Design Research

Use Fudge as a searchable library of captured websites and their design details.

## Start with the live guide

When the connected Fudge MCP server exposes `fudge://agent/guide.md`, read it before the first Fudge query in a task. The guide describes the current query contract and available evidence. Do not guess a relation, field, or taxonomy label that the guide does not establish.

## Choose the right workflow

### Find references

For inspiration, critique, or an open-ended design direction:

1. Search two or more meaningfully different angles from the request, such as page purpose, layout, component, typography, or visual treatment.
2. Pool and deduplicate repeated pages and domains.
3. Inspect the strongest available screenshots before describing visible traits.
4. Present a small set of genuinely different references and explain what each contributes.

Do not treat one result list as a complete answer when the request is exploratory.

### Inspect a website

For a named website or saved page, retrieve evidence for the exact page or domain. Answer with the captured details that matter to the request, such as typography, color roles, spacing, layout, components, borders, shadows, gradients, media, or page context.

Make it clear when evidence comes from a saved capture rather than the current live website. Do not fill missing details with assumptions.

### Compare or recommend

Keep hard facts separate from recommendations. Use captured evidence to explain why references differ, then make a recommendation tied to the user's stated goal. Similarity is useful for ranking candidates, not for proving that two designs or fonts are identical.

### Review a design

When the user asks for design feedback, search for relevant references before giving substantial advice unless they explicitly want an attachment-only review. Connect each recommendation to a visible problem and a useful example.

## Present the result

- Show visual results when the MCP response provides screenshots, pin cards, font previews, palettes, or other rendered evidence.
- Keep the explanation close to the evidence it describes.
- Prefer direct language such as "Fudge found", "the capture uses", and "this reference shows".
- State missing, stale, or unavailable evidence plainly.
- Do not expose internal schema names or retrieval mechanics in ordinary user-facing answers.
- Do not infer font licensing from captured usage or visual similarity.

## Boundaries

- Use the connected Fudge MCP server for Fudge data; do not scrape the product site or inspect local source code as a substitute.
- Do not claim that Fudge searched the entire live web. It searches the website references available to the connected Fudge corpus.
- Do not fabricate screenshots, font names, colors, measurements, design tokens, or attribution.
- If Fudge has no useful capture for a requested website, say so and suggest capturing it with the Fudge browser extension when appropriate.

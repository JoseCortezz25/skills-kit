---
name: asd-ste100
description: "Trigger: STE100 rewrite, clean deliverable, plain technical writing, remove AI fluff. Rewrite technical docs with STE100 clarity, realistic scope, intros, and numbered image labels."
license: Apache-2.0
metadata:
  author: "JoseCortezz25"
  version: "1.0.0"
---

## Activation Contract

Use this skill when writing, editing, or auditing:
- Client deliverables, RFP responses, technical proposals, and architecture documents.
- READMEs, specifications, status reports, tool descriptions, or inter-agent instructions.
- Any dense, redundant, or AI-sounding technical text that must be clear and unambiguous.

Do not use this skill for creative or marketing copy where voice, emotion, or persuasion is the goal.

## Hard Rules

- **Preserve document language:** Keep the source language (Spanish, English, or other). Never switch languages unless the user asks.
- **Active voice:** Name the actor and the action ("The site validates the result", not "The result is validated").
- **Short sentences:** Cap instructions at 20 words and descriptions at 25 words. Put one idea per sentence.
- **No semicolons:** Ban `;` completely. Split compound clauses into separate sentences or a bullet list.
- **Verbs over nominalizations:** Write "analyze the log" instead of "perform an analysis of the log".
- **Consistent terminology:** Pick one term per concept and reuse it across the whole document. Never rotate synonyms (*user / client / visitor*).
- **Zero AI fluff:** Delete filler transitions, hedge stacking, and marketing adjectives (*robust, seamless, cutting-edge, comprehensive, leverage, cabe destacar, asimismo, en este sentido*). Replace quality claims with concrete facts or delete them.
- **Preserve modality and facts:** Never turn a hedge or condition (*may, could, requires approval*) into a certainty, and never add facts absent from the source.
- **Scope discipline:** Keep only what the client or task requests. Cut over-engineering, unrequested SLAs, inflated risk impacts, and internal-only debates. Move unresolved internal topics (tentative owners, open phases, pricing assumptions) to a separate `por-debatir` / `open-questions` document instead of committing them in the deliverable.
- **Section introductions:** Open every section and subsection with a short introductory paragraph (1–3 sentences) before any table or list so sections never start abruptly.
- **Numbered image labels:** Every image MUST have a sequential, numbered descriptive label immediately below it in the same direct, neutral, STE-style tone (no filler or marketing adjectives):
  - Spanish: `*Figura 1. <Descripción directa y concreta de lo que muestra la imagen>.*`
  - English: `*Figure 1. <Direct, concrete description of what the image shows>.*`
- **No proprietary dictionary claim:** Apply ASD-STE100 structural rules strictly and treat lexical simplicity as a direction of travel; do not claim certified compliance with ASD's proprietary dictionary.

## Decision Gates

| Situation | Action |
|---|---|
| Procedure, error message, prompt, or safety text | Apply **Strict** mode (enforce all length caps and strict one-term-one-meaning). |
| Deliverable, proposal, README, or explanatory prose | Apply **STE-flavored** mode (enforce all structural rules, scope discipline, intros, and image labels; keep natural plain vocabulary). |
| Unrequested scope, inflated risk, or internal debate | Cut from the deliverable; move open decisions to a separate `por-debatir` / `open-questions` file if worth keeping. |
| Image lacks a caption or uses vague/marketing wording | Add or rewrite a sequential `*Figura N.*` / `*Figure N.*` label describing the concrete content shown. |
| Shortening a sentence would drop a required condition or number | Keep the longer phrasing and flag it in a `Kept as-is:` note. |
| User asks "show diff" or "which rules were violated" | Output a Markdown table (`Rule violated | Original | Simplified`) instead of text alone. |

## Execution Steps

1. Read the full source text and any brief or requirements doc to confirm what is actually requested.
2. Select **Strict** or **STE-flavored** mode internally based on the document type.
3. Audit scope first: cut redundancies, over-engineering, unrequested commitments, and inflated risk ratings; flag or move open internal topics separately.
4. Rewrite sentence by sentence: enforce active voice, sentence length caps, zero semicolons, direct verbs, consistent terms, preserved modality, and zero AI fluff.
5. Verify document structure: ensure every section and subsection opens with a brief introductory paragraph before lists or tables.
6. Audit every image: verify sequential numbering (`Figura 1`, `Figura 2`... or `Figure 1`, `Figure 2`...) and direct, neutral descriptive labels.
7. Run a final pass to confirm zero semicolons, accurate counts/cross-references, and intact facts.

## Output Contract

- **Default:** Update the target file directly (or return the rewritten text alone) without meta-commentary about the skill.
- **Optional exception line:** If a longer phrasing was kept on purpose to preserve precision, add one line prefixed `Kept as-is:` explaining why.
- **On request only:** Return the rule-violation comparison table (`Rule violated | Original | Simplified`) when the user asks to see the diff or reasoning.

## References

- ASD-STE100 Issue 9 structural principles (active voice, sentence length caps, no semicolons, one topic per paragraph, lists for 3+ items, preserved modality).

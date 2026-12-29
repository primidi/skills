# Writing Domain (`writing/`)

A modular, human-first editorial pipeline organized under **Pragmatic Domain-Driven Design (DDD)**. All 10 skills share a common Ubiquitous Language and Value Object contract system defined in [DOMAIN.md](DOMAIN.md) and are orchestrated sequentially by **`writing-director`**.

---

## Core Design Principles

1. **Separation of Editorial Concerns:** Research, voice/persona architecture, outlining, drafting, humor injection, line editing, humanizing, SEO, and social repurposing each live in a focused, stateless Domain Service so quality stays sharp at every pass.
2. **Contract-Driven Handoffs:** Each phase produces a structured Value Object defined in [DOMAIN.md](DOMAIN.md) (`Research Brief` → `Persona` → `Structural Outline` → `Draft` → `Refined Copy` → `SEO Signals` → `Social Snippets`) and passes it cleanly to the next phase.
3. **Proactive Recommendation Elaborations:** When orchestrated by `writing-director`, every phase begins with a context-aware recommendation to guide editorial decisions instead of asking open-ended questions.
4. **Interactive Pauses vs. One-Shot Flow:** `writing-director` pauses deliberately at high-leverage creative forks (Phase 2 **Persona** and Phase 5 **Humor**), or automatically skips pauses when the user supplies topic + persona/humor instructions upfront.

---

## End-to-End 9-Phase Writing Pipeline

```text
User Topic / Prompt
        │
        ▼
Phase 1: Research (researcher)
  Gather credible sources, facts, stats & perspectives
  ──► Output: Research Brief (# Objective, # Key Findings, # Sources)
        │
        ▼
Phase 2: Persona (voice-vanguard)  [★ Interactive Pause unless preset]
  Define narrator identity, formality/energy/vocabulary & do/don't rules
  ──► Output: Persona
        │
        ▼
Phase 3: Outline (outliner)
  Audit findings, set thesis, build hierarchical narrative arc & check gaps
  ──► Output: Structural Outline (# Title -> ## Sections -> ### Thesis/Sub-points)
        │
        ▼
Phase 4: Draft (drafter)
  Expand outline into active-voice, well-paced prose matching the Persona
  ──► Output: Draft (with Hook, Beats, and smooth transitions)
        │
        ▼
Phase 5: Humor (humor-hacker)      [★ Interactive Pause — optional/skippable]
  Inject satire, sarcasm, irony, observational wit, or self-deprecation
  ──► Output: Wit-enhanced Draft (or unchanged Draft if skipped)
        │
        ▼
Phase 6: Edit (prose-perfectionist)
  Surgical structural review, clarity/conciseness pass, line editing & proofreading
  ──► Output: Polished Draft
        │
        ▼
Phase 7: Humanize (humanizer)
  Strip AI-isms/clichés, vary sentence rhythm, add organic transitions & texture
  ──► Output: Refined Copy
        │
        ▼
Phase 8: SEO Optimize (seo-optimizer)
  Align primary/secondary keywords, title/meta tags, headings & link suggestions
  ──► Output: SEO-Aligned Copy + SEO Signals
        │
        ▼
Phase 9: Social Promotion (social-promoter)
  Extract shareable insights and craft platform-native hooks, posts, CTAs & visual ideas
  ──► Output: Social Snippets (Twitter/X, LinkedIn, Newsletters, etc.)
```

---

## Complete Skills Reference (10 Skills)

### Orchestrator (Application Service)

| Skill | Role & Behavior | Inputs → Outputs |
| :--- | :--- | :--- |
| **[`writing-director`](writing-director/SKILL.md)** | Manages the full 9-phase writing workflow end to end. Announces each phase with a **Recommendation Elaboration**, preserves Persona/Humor context across every step, handles Interactive Pauses (Phases 2 & 5), and supports **One-Shot Execution** when constraints are provided upfront. | User topic (+ optional persona/humor constraints) → Complete researched, refined, SEO-ready piece + `Social Snippets` |

### Stage 1: Foundation & Strategy (Phases 1–3)

| Phase | Skill | When to Use | Key Workflow & Guidelines | Output Contract |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **[`researcher`](researcher/SKILL.md)** | Investigating a topic, gathering credible facts/stats, or synthesizing multiple viewpoints before writing. | Defines scope → discovers authoritative sources → extracts high-signal facts/quotes → synthesizes grouped findings with citations. | `Research Brief` |
| **2** | **[`voice-vanguard`](voice-vanguard/SKILL.md)** | Establishing a distinct, authoritative narrator identity instead of a generic neutral AI voice. | Selects persona archetype → calibrates Formality, Energy, and Vocabulary → defines rhetorical style and explicit identity dos/don'ts. | `Persona` |
| **3** | **[`outliner`](outliner/SKILL.md)** | Turning research or raw ideas into a logical, balanced narrative blueprint before drafting. | Sets primary thesis → audits `Research Brief` → builds hierarchical headings/sub-points → checks narrative arc (hook → evidence → CTA) and logical gaps. | `Structural Outline` |

### Stage 2: Creation & Polish (Phases 4–7)

| Phase | Skill | When to Use | Key Workflow & Guidelines | Output Contract |
| :---: | :--- | :--- | :--- | :--- |
| **4** | **[`drafter`](drafter/SKILL.md)** | Expanding an outline into full first-draft prose in a specific voice. | Applies `Persona` → expands each beat iteratively → manages transitions → crafts compelling hooks and conclusions in active voice with varied rhythm. | `Draft` |
| **5** | **[`humor-hacker`](humor-hacker/SKILL.md)** | Injecting wit, satire, sarcasm, irony, observational humor, or self-deprecation into a straight draft (optional). | Picks humor lens → rewrites targeted lines with wordplay/subversion → balances comedic pacing without losing the core argument. | Humor-tuned `Draft` |
| **6** | **[`prose-perfectionist`](prose-perfectionist/SKILL.md)** | Polishing a draft for structural strength, clarity, conciseness, and grammatical accuracy. | Audits flow and argument strength → trims wordiness/passive voice → enforces tone consistency → executes surgical line edits and proofreading with rationale. | Edited `Draft` |
| **7** | **[`humanizer`](humanizer/SKILL.md)** | Fixing copy that feels robotic, overly structured, or packed with AI clichés. | Runs a vibe check → varies sentence length/patterns → replaces mechanical transitions (*"Furthermore"*, *"In conclusion"*) with conversational bridges → adds subtle human texture. | `Refined Copy` |

### Stage 3: Discoverability & Distribution (Phases 8–9)

| Phase | Skill | When to Use | Key Workflow & Guidelines | Output Contract |
| :---: | :--- | :--- | :--- | :--- |
| **8** | **[`seo-optimizer`](seo-optimizer/SKILL.md)** | Preparing finished content for search discoverability without sacrificing readability. | Identifies primary/secondary intent-driven keywords → optimizes title tags, meta descriptions, slugs, and H1–H3 headings → balances natural density → suggests internal/external links. | `SEO Signals` + SEO-optimized copy |
| **9** | **[`social-promoter`](social-promoter/SKILL.md)** | Repurposing a finished article/post into native promotional copy across social channels. | Selects target platforms (Twitter/X, LinkedIn, Mastodon, Newsletters) → extracts shareable quotes/stats → writes scroll-stopping hooks, platform-native formats, CTAs, and visual suggestions. | `Social Snippets` |

---

## Data Contracts & Ubiquitous Language

Defined canonically in [DOMAIN.md](DOMAIN.md):

| Value Object | Producer | Format & Contents | Consumers |
| :--- | :--- | :--- | :--- |
| **Research Brief** | `researcher` | Markdown with `# Objective`, `# Key Findings`, `# Sources` | `voice-vanguard`, `outliner`, `drafter` |
| **Persona** | `voice-vanguard` | Narrator identity, formality/energy/vocabulary parameters, rhetorical style, identity constraints | `outliner`, `drafter`, `humor-hacker`, `prose-perfectionist` |
| **Structural Outline** | `outliner` | Hierarchical Markdown (`# Title` → `## Section Heading` → `### Sub-point / Thesis Statement`) | `drafter` |
| **Draft** | `drafter` | Full-prose Markdown expanding the outline with `Hook`, `Beats`, and `Pacing` in the chosen `Persona` | `humor-hacker`, `prose-perfectionist` |
| **Refined Copy** | `prose-perfectionist` / `humanizer` | Polished, natural-sounding Markdown with clean grammar, flow, and organic transitions | `seo-optimizer`, `social-promoter` |
| **SEO Signals** | `seo-optimizer` | Primary/secondary keywords, meta title/description, URL slug, heading tweaks, link suggestions | Publisher / CMS |
| **Social Snippets** | `social-promoter` | Platform-native repurposed posts/threads, opening hooks, CTAs, and visual recommendations | Social channels & newsletters |

---

## Usage Modes

1. **Guided Full Pipeline (Interactive):** Invoke `writing-director` with just a topic (e.g., *"Write an article about local-first finance apps"*). It guides you from Phase 1 through Phase 9, pausing at **Persona** (Phase 2) and **Humor** (Phase 5) for your creative input.
2. **One-Shot Execution:** Give `writing-director` the topic *plus* persona and humor direction upfront (e.g., *"Write a dryly satirical piece as a skeptical fintech veteran about spreadsheet budgets"*). It skips interactive pauses and runs straight through all 9 phases.
3. **Standalone Domain Service:** Invoke any single skill directly when you already have intermediate material—for example, pass an existing rough article straight into `humanizer`, `prose-perfectionist`, `seo-optimizer`, or `social-promoter`.

---

## Installation

### Gemini CLI (Workspace Scope)

```bash
gemini skills install https://github.com/primidi/skills.git --path writing/writing-director --scope workspace
gemini skills install https://github.com/primidi/skills.git --path writing/researcher --scope workspace
gemini skills install https://github.com/primidi/skills.git --path writing/voice-vanguard --scope workspace
gemini skills install https://github.com/primidi/skills.git --path writing/outliner --scope workspace
gemini skills install https://github.com/primidi/skills.git --path writing/drafter --scope workspace
gemini skills install https://github.com/primidi/skills.git --path writing/humor-hacker --scope workspace
gemini skills install https://github.com/primidi/skills.git --path writing/prose-perfectionist --scope workspace
gemini skills install https://github.com/primidi/skills.git --path writing/humanizer --scope workspace
gemini skills install https://github.com/primidi/skills.git --path writing/seo-optimizer --scope workspace
gemini skills install https://github.com/primidi/skills.git --path writing/social-promoter --scope workspace
```

### Manual Context Injection (Cursor, Windsurf, Claude, ChatGPT)
Reference `writing/DOMAIN.md` alongside `writing/writing-director/SKILL.md` (for the full pipeline) or any individual `writing/<skill>/SKILL.md`.

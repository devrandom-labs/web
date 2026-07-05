# devrandom.co redesign — raw phosphor terminal

**Date:** 2026-07-05 · **Status:** approved by Joel · **Scope:** visual reskin of the landing page; copy stays as merged in PR #1 (plain-language, persona-first) except where noted.

## Decision

Direction: **raw phosphor terminal (level 1)** — chosen over "modern terminal product" (ghostty/charm look; rejected as the incoming generic) and over "full CRT" (flicker/BIOS theater; rejected as credibility tax on repeat visits). One element adopted from the modern-terminal option: a **typed command transcript** in the hero.

Rationale: ownable aesthetic nobody ships cleanly; matches the unix soul of the name; makes solo-built-in-the-open read as conviction, not missing budget. Personas: instant kinship for the agent builder and tinkerer; credibility for the eng lead preserved via restraint (no flicker, no jokes) plus honest status lines.

## Visual system

- **Palette:** page background `#050705`; phosphor ramp — bright `#33ff66` (headings, prompts, accents), body `#8fa78f`, dim `#2a4a33` (borders, dividers, de-emphasis); near-white-green `#e8ffe8` for the headline only. No other hues. No gradients.
- **Type:** JetBrains Mono everywhere (already loaded). Headline weight 700; body 400; no font-size larger than ~2.5rem — density over splash.
- **Effects:** page-wide scanline overlay (repeating-linear-gradient, ~3px period, low opacity, `pointer-events:none`, `position:fixed`); text glow (`text-shadow`) on headings/prompts/CTAs **only above the fold** — body text below the fold gets no glow (long-read comfort). Blinking block cursor in the hero prompt; disabled under `prefers-reduced-motion`. **No flicker, no vignette, no curvature.**
- **Structure language:** box-drawing characters (`┌ ─ ┐ │ ├ ┤ └ ┘`) replace card borders, section dividers, and the timeline spine. Bracket-style CTAs: `[ follow the build ]`. Status markers: `✓ ✗ ●` plus SHIPPED/FREEZING/IN PROGRESS words — **no emoji anywhere**.
- **Deleted:** synthwave background + pixel-drift/blob animations, `BackgroundCanvas` (hero canvas animation), all Tailwind gradient classes, rounded-2xl cards, white theme, emoji icons.

## Section-by-section

1. **Navigation:** minimal — logo (recolor: white/green variant of the SVG or plain `devrandom` wordmark text), right-aligned links as `[roadmap] [team] [github]`. Sticky, background `#050705` with dim bottom border.
2. **Hero:** prompt line (`joel@devrandom:~$ ./manifesto`) → two-line headline in caps with glow → plain-words subline (copy unchanged) → **typed transcript** (see below) → two bracket CTAs (email-form anchor + GitHub org link) → three-line status readout (`cesr ..... SHIPPED (crates.io, fuzzed)` / `nexus .... FREEZING 1.0` / `bombay ... IN PROGRESS`).
3. **Transcript (hero centerpiece, plain verbs only):**
   ```
   $ agency create researcher
   ✓ new agent — ID issued by you, not by a vendor
   $ agency watch researcher
   ● signed ✓ read repo   signed ✓ opened pull request
   $ agency kill researcher
   ✗ stopped mid-task — authority gone, provably
   ```
   Labeled honestly above it: `# the demo we're building — watch it happen`. Rendered as styled text (optionally CSS-typed animation, reduced-motion-safe); **no fake window chrome**.
4. **Problem:** existing copy; three points as ASCII-bordered boxes with `✗`-prefixed titles.
5. **Solution:** existing copy; four layer-steps as a `tree`-style listing (`├─ cesr … └─ agency`), four features as `✓`-prefixed rows. Repo names link to GitHub.
6. **Roadmap:** replace the Preact gradient timeline with a `git log`-style static list — `* [shipped] foundations …` with indented feature lines; phases keep existing plain copy. This retires `RoadmapTimeline.tsx` interactivity (accordion adds nothing at 4 phases); TimelineSection renders the static list. Preact dep may stay for now (unused-component cleanup allowed but not required).
7. **Mission:** existing copy on plain dim background, quote-block style (`│` left border).
8. **Team:** keep; restyle photo with a subtle green-tint border; text mono.
9. **Final CTA + footer:** existing copy; email input restyled as a prompt field (`subscribe@devrandom.co:~$ _`); GitHub link stays; footer dim.
10. **Meta/OG:** unchanged (already correct); consider a phosphor OG image later (out of scope).

## Constraints & acceptance

- Copy changes: **none** beyond the transcript and CTA label styling — content was just approved and merged.
- Accessibility: contrast ratios ≥ 4.5:1 for body (`#8fa78f` on `#050705` ≈ 7:1 ✓); reduced-motion honored; scanlines subtle enough to pass readability on low-DPI screens.
- Performance: no canvas, no JS animation loops; page should get *faster* (Netlify preview Lighthouse ≥ current).
- Mobile: single column; box-drawing borders via CSS borders where character-borders would wrap badly (characters for accents, CSS for containers).
- Done when: Netlify deploy preview approved by Joel; merged to main.

## Follow-up (out of scope here)

- agency#187 CLI verbs: adopt `create/watch/kill` as primary UX verbs (protocol terms as aliases at most) — comment to be added on the card.
- Phosphor-styled OG/social image.
- Embed the wasm revoke demo in the hero when cesr K8 ships (replaces the static transcript with the real thing).

# CRT Phosphor Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Reskin devrandom.co as a raw-phosphor terminal (spec: `devrandom/docs/superpowers/specs/2026-07-05-crt-phosphor-redesign-design.md`) — dark green-on-black, scanlines, box-drawing structure, typed-transcript hero — with zero copy changes beyond the transcript and hardcoded-footer fixes.

**Architecture:** All phosphor design tokens + shared utilities live in `src/styles/global.css` (CSS custom properties + `.ph-*` classes). Each component task swaps its scoped `<style>` block to consume the tokens and makes minimal markup adjustments. The Preact roadmap component is replaced by a static Astro component. No new dependencies.

**Tech Stack:** Astro 5, Tailwind 4 (kept for imports, not used for new styles), plain CSS. Repo: the web clone at `/private/tmp/claude-501/-Users-joel-Code-devrandom/f4e1dfa7-7f4e-441a-9df6-da316dbfae11/scratchpad/web`, branch `design/crt-phosphor`, site root `devrandom/`.

**Verification command (every task):**
```bash
cd <repo>/devrandom && nix shell nixpkgs#nodejs_22 nixpkgs#pnpm --command sh -c "pnpm install --frozen-lockfile && pnpm build"
```
Expected: `Complete!` from Astro with zero errors. (Task 0 proves this harness works before any change.)

**Visual checks:** run `pnpm dev` the same way (`--command sh -c "pnpm dev"`, background) OR rely on the Netlify deploy preview on the PR at the end. Each task lists what to look for.

---

### Task 0: Baseline build

**Files:** none modified.

- [ ] **Step 1:** Run the verification command above on the unmodified branch.
- [ ] **Step 2:** Expected: build succeeds. If pnpm/node versions fight, adjust to `nixpkgs#nodejs_24` — whichever passes becomes the command for all later tasks. Record the working command in the PR description later.

### Task 1: Phosphor tokens + scanlines + shared utilities (`global.css`)

**Files:** Modify: `devrandom/src/styles/global.css` (append after existing content; also replace the `::selection` and scrollbar rules).

- [ ] **Step 1:** Replace the `::selection` block (lines 12–14) and the `*` scrollbar block (lines 20–24) and append the phosphor system:

```css
::selection {
  background: #33ff66;
  color: #050705;
}

* {
  scrollbar-color: #2a4a33 #050705;
  scrollbar-width: thin;
  box-sizing: border-box;
}

/* ───────────────────────── phosphor design system ───────────────────────── */
:root {
  --ph-bg: #050705;
  --ph-bright: #33ff66;   /* prompts, accents, CTAs, ✓/✗ */
  --ph-head: #e8ffe8;     /* headline text */
  --ph-body: #8fa78f;     /* body copy */
  --ph-dim: #2a4a33;      /* borders, dividers, de-emphasis */
  --ph-glow: 0 0 6px rgba(51, 255, 102, 0.55);
  --ph-glow-strong: 0 0 8px rgba(51, 255, 102, 0.6), 0 0 24px rgba(51, 255, 102, 0.25);
  --ph-font: "JetBrains Mono", monospace;
}

html { background: var(--ph-bg); }

body {
  background: var(--ph-bg);
  color: var(--ph-body);
  font-family: var(--ph-font);
}

/* page-wide scanlines */
body::after {
  content: "";
  position: fixed;
  inset: 0;
  z-index: 9999;
  pointer-events: none;
  background: repeating-linear-gradient(
    0deg,
    rgba(0, 0, 0, 0) 0px,
    rgba(0, 0, 0, 0) 2px,
    rgba(0, 0, 0, 0.22) 3px,
    rgba(0, 0, 0, 0) 4px
  );
}

/* shared utilities */
.ph-h2 {
  font-family: var(--ph-font);
  font-size: 1.6rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  color: var(--ph-head);
  margin-bottom: 0.75rem;
}

.ph-sub {
  font-family: var(--ph-font);
  font-size: 1rem;
  color: var(--ph-body);
  line-height: 1.7;
}

.ph-box {
  border: 1px solid var(--ph-dim);
  background: rgba(51, 255, 102, 0.03);
  padding: 1.5rem;
  text-align: left;
}

.ph-btn {
  display: inline-block;
  font-family: var(--ph-font);
  font-size: 0.95rem;
  color: var(--ph-bright);
  text-shadow: var(--ph-glow);
  border: 1px solid var(--ph-bright);
  padding: 0.6rem 1.2rem;
  text-decoration: none;
  cursor: pointer;
  background: transparent;
  transition: background 0.15s ease, color 0.15s ease;
}

.ph-btn:hover {
  background: var(--ph-bright);
  color: var(--ph-bg);
  text-shadow: none;
}

.ph-link {
  color: var(--ph-body);
  text-decoration: underline;
  text-underline-offset: 3px;
}

.ph-link:hover { color: var(--ph-bright); }

.ph-divider {
  color: var(--ph-dim);
  font-size: 0.8rem;
  overflow: hidden;
  white-space: nowrap;
  user-select: none;
  text-align: center;
  margin: 0;
}

@keyframes ph-blink { 0%, 49% { opacity: 1; } 50%, 100% { opacity: 0; } }
.ph-cursor {
  display: inline-block;
  width: 0.6em;
  height: 1.1em;
  vertical-align: text-bottom;
  background: var(--ph-bright);
  animation: ph-blink 1.1s step-end infinite;
}

@media (prefers-reduced-motion: reduce) {
  .ph-cursor { animation: none; }
}
```

- [ ] **Step 2:** Run the verification command. Expected: build passes (nothing consumes the classes yet).
- [ ] **Step 3:** Commit: `git add devrandom/src/styles/global.css && git commit -m "style: phosphor design tokens, scanlines, shared utilities"`

### Task 2: Strip synthwave from `index.astro`, drop BackgroundCanvas

**Files:** Modify: `devrandom/src/pages/index.astro`. Delete: `devrandom/src/components/landing/BackgroundCanvas.astro`.

- [ ] **Step 1:** In `index.astro`: delete the `import BackgroundCanvas …` line; delete `<BackgroundCanvas />` and ALL `<div class="synthwave-bg-fixed"></div>` occurrences (4×); change `<meta name="theme-color" content="#ffffff"/>` to `content="#050705"`.
- [ ] **Step 2:** Replace the entire bottom `<style>` block of `index.astro` with:

```html
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }

  body { overflow-x: hidden; }

  .hero-section {
    position: relative;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    overflow: hidden;
  }

  .hero-content {
    position: relative;
    z-index: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 4rem 1rem;
    gap: 2.5rem;
    min-height: 100vh;
  }

  .page-section {
    position: relative;
    width: 100%;
    padding: 3rem 0;
    background: transparent;
    border-bottom: 1px solid var(--ph-dim);
  }

  .section-container {
    max-width: 1100px;
    margin: 0 auto;
    padding: 0 2rem;
  }

  .mission-section, .vision-section, .contact-section { padding: 0; }
  .contact-section { border-bottom: none; text-align: center; }

  section[id] { scroll-margin-top: 80px; }

  @media (max-width: 768px) {
    .hero-content { padding: 2rem 1rem; gap: 2rem; }
    .page-section { padding: 2.5rem 0; }
    .section-container { padding: 0 1rem; }
  }
</style>
```

- [ ] **Step 3:** `git rm devrandom/src/components/landing/BackgroundCanvas.astro`
- [ ] **Step 4:** Verification command. Expected: build passes. Visual: dark page, scanlines visible, sections readable but still light-styled internally (fixed in later tasks).
- [ ] **Step 5:** Commit: `git commit -am "style(index): dark shell — remove synthwave bg, canvas, blob animations"`

### Task 3: Navigation rewrite

**Files:** Modify: `devrandom/src/components/layout/Navigation.astro` (full replacement).

- [ ] **Step 1:** Replace the ENTIRE file content with:

```astro
---
// Terminal-style navigation
---

<nav class="main-nav">
  <div class="nav-container">
    <a href="/" class="wordmark">devrandom<span class="ph-cursor" aria-hidden="true"></span></a>
    <ul class="nav-menu">
      <li><a href="#problem" class="nav-link">[problem]</a></li>
      <li><a href="#solution" class="nav-link">[stack]</a></li>
      <li><a href="#vision" class="nav-link">[roadmap]</a></li>
      <li><a href="#team" class="nav-link">[team]</a></li>
      <li><a href="https://github.com/devrandom-labs" class="nav-link nav-ext" target="_blank" rel="noopener">[github↗]</a></li>
    </ul>
  </div>
</nav>

<style>
  .main-nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 1000;
    background: var(--ph-bg);
    border-bottom: 1px solid var(--ph-dim);
  }

  .nav-container {
    max-width: 1100px;
    margin: 0 auto;
    padding: 0.9rem 2rem;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
  }

  .wordmark {
    font-family: var(--ph-font);
    font-size: 1.05rem;
    font-weight: 700;
    color: var(--ph-bright);
    text-shadow: var(--ph-glow);
    text-decoration: none;
    white-space: nowrap;
  }

  .nav-menu {
    display: flex;
    list-style: none;
    margin: 0; padding: 0;
    gap: 0.25rem;
    flex-wrap: wrap;
    justify-content: flex-end;
  }

  .nav-link {
    font-family: var(--ph-font);
    font-size: 0.85rem;
    color: var(--ph-body);
    text-decoration: none;
    padding: 0.35rem 0.4rem;
  }

  .nav-link:hover { color: var(--ph-bright); text-shadow: var(--ph-glow); }

  :global(html) { scroll-behavior: smooth; }
  :global(body) { padding-top: 64px; }

  @media (max-width: 640px) {
    .nav-container { padding: 0.7rem 1rem; flex-direction: column; align-items: flex-start; gap: 0.35rem; }
    :global(body) { padding-top: 96px; }
    .nav-menu { justify-content: flex-start; }
    .nav-link { font-size: 0.8rem; padding: 0.2rem 0.3rem; }
  }
</style>
```

(The glass layers, SVG filter, scroll-spy/hamburger scripts all die — links wrap on mobile instead.)

- [ ] **Step 2:** Verification command; visual: slim dark bar, glowing wordmark with blinking cursor, bracket links.
- [ ] **Step 3:** Commit: `git commit -am "style(nav): terminal wordmark + bracket links, drop glassmorphism and nav JS"`

### Task 4: Hero rewrite — prompt, transcript, status readout

**Files:** Modify: `devrandom/src/components/landing/Hero.astro` (full replacement).

- [ ] **Step 1:** Replace the ENTIRE file with:

```astro
---
// Terminal hero: prompt, headline, transcript, CTAs, status readout
import { getEntry } from 'astro:content';

const heroContent = await getEntry('hero', 'main');
---

<div class="hero-wrap">
  <p class="prompt-line">joel@devrandom:~$ ./manifesto</p>

  <h1 class="hero-headline">{heroContent.data.headline}</h1>
  <p class="hero-subheadline">{heroContent.data.subheadline}</p>

  <div class="transcript" aria-label="Preview of the agency CLI demo">
    <p class="t-comment"># the demo we're building — watch it happen</p>
    <p class="t-cmd">$ agency create researcher</p>
    <p class="t-ok">✓ new agent — ID issued by you, not by a vendor</p>
    <p class="t-cmd">$ agency watch researcher</p>
    <p class="t-live">● signed ✓ read repo&nbsp;&nbsp;&nbsp;signed ✓ opened pull request</p>
    <p class="t-cmd">$ agency kill researcher</p>
    <p class="t-halt">✗ stopped mid-task — authority gone, provably</p>
    <p class="t-cmd">$ <span class="ph-cursor" aria-hidden="true"></span></p>
  </div>

  <div class="hero-ctas">
    <a href="#contact" class="ph-btn">[ follow the build ]</a>
    <a href="https://github.com/devrandom-labs" class="ph-btn cta-secondary" target="_blank" rel="noopener">[ read the source ]</a>
  </div>

  <pre class="status-readout" aria-label="Project status">cesr ..... SHIPPED     crates.io · fuzzed · reference parity
nexus .... FREEZING    1.0 on the way
bombay ... IN PROGRESS the runtime, rebuilt in the open</pre>
</div>

<style>
  .hero-wrap {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 1.4rem;
    max-width: 820px;
  }

  .prompt-line {
    font-family: var(--ph-font);
    font-size: 0.95rem;
    color: var(--ph-bright);
    text-shadow: var(--ph-glow);
    align-self: flex-start;
  }

  .hero-headline {
    font-family: var(--ph-font);
    font-size: clamp(1.6rem, 4.5vw, 2.5rem);
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.02em;
    line-height: 1.3;
    color: var(--ph-head);
    text-shadow: var(--ph-glow-strong);
  }

  .hero-subheadline {
    font-family: var(--ph-font);
    font-size: 1rem;
    color: var(--ph-body);
    line-height: 1.75;
    max-width: 66ch;
  }

  .transcript {
    font-family: var(--ph-font);
    font-size: 0.9rem;
    line-height: 1.9;
    text-align: left;
    border: 1px solid var(--ph-dim);
    background: rgba(51, 255, 102, 0.03);
    padding: 1.1rem 1.4rem;
    width: 100%;
    max-width: 620px;
    overflow-x: auto;
  }

  .t-comment { color: var(--ph-dim); }
  .t-cmd { color: var(--ph-head); }
  .t-cmd::first-letter { color: var(--ph-bright); }
  .t-ok, .t-live { color: var(--ph-bright); }
  .t-halt { color: var(--ph-head); text-shadow: var(--ph-glow); }

  .hero-ctas { display: flex; gap: 1rem; flex-wrap: wrap; justify-content: center; }
  .cta-secondary { border-color: var(--ph-dim); color: var(--ph-body); text-shadow: none; }
  .cta-secondary:hover { border-color: var(--ph-bright); }

  .status-readout {
    font-family: var(--ph-font);
    font-size: 0.8rem;
    line-height: 1.9;
    color: var(--ph-dim);
    text-align: left;
    margin: 0;
    white-space: pre;
    overflow-x: auto;
    max-width: 100%;
  }

  @media (max-width: 640px) {
    .transcript { font-size: 0.78rem; padding: 0.9rem 1rem; }
    .status-readout { font-size: 0.7rem; }
  }
</style>
```

- [ ] **Step 2:** Verification command; visual: glowing caps headline, transcript box, bracket CTAs, dim status lines.
- [ ] **Step 3:** Commit: `git commit -am "feat(hero): phosphor hero — prompt, plain-verb transcript, status readout"`

### Task 5: EmailSignup as a prompt field

**Files:** Modify: `devrandom/src/components/landing/EmailSignup.astro` — replace ONLY the `<style>` block (markup stays; Netlify form must not change).

- [ ] **Step 1:** New style block:

```html
<style>
  .interest-form {
    display: flex;
    gap: 0.75rem;
    flex-wrap: wrap;
    justify-content: center;
    align-items: center;
    font-family: var(--ph-font);
    margin: 0 auto;
  }

  .email-input {
    font-family: inherit;
    font-size: 0.9rem;
    padding: 0.6rem 1rem;
    border: 1px solid var(--ph-dim);
    background: rgba(51, 255, 102, 0.03);
    color: var(--ph-head);
    min-width: 280px;
    caret-color: var(--ph-bright);
  }

  .email-input::placeholder { color: var(--ph-dim); }

  .email-input:focus {
    outline: none;
    border-color: var(--ph-bright);
    box-shadow: var(--ph-glow);
  }

  .email-submit {
    font-family: inherit;
    font-size: 0.9rem;
    padding: 0.6rem 1.2rem;
    border: 1px solid var(--ph-bright);
    background: transparent;
    color: var(--ph-bright);
    text-shadow: var(--ph-glow);
    cursor: pointer;
    white-space: nowrap;
  }

  .email-submit:hover { background: var(--ph-bright); color: var(--ph-bg); text-shadow: none; }

  @media (max-width: 480px) {
    .interest-form { flex-direction: column; width: 100%; }
    .email-input, .email-submit { width: 100%; min-width: 0; }
  }

  .sr-only {
    position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px;
    overflow: hidden; clip: rect(0, 0, 0, 0); white-space: nowrap; border: 0;
  }
</style>
```

- [ ] **Step 2:** Verify + commit: `git commit -am "style(signup): prompt-styled email capture"`

### Task 6: ProblemSection restyle

**Files:** Modify: `devrandom/src/components/landing/ProblemSection.astro` — markup: prefix point titles with `✗`; replace `<style>`.

- [ ] **Step 1:** Change the point title line to `<h4 class="point-title">✗ {point.title}</h4>`.
- [ ] **Step 2:** Replace the `<style>` block:

```html
<style>
  .problem-section { padding: 3rem 1rem; max-width: 1000px; margin: 0 auto; text-align: center; }
  .problem-header { margin-bottom: 1.5rem; }

  .problem-title {
    font-family: var(--ph-font); font-size: 1.6rem; font-weight: 700;
    text-transform: uppercase; letter-spacing: 0.04em; color: var(--ph-head);
    margin-bottom: 0.75rem;
  }

  .problem-subtitle {
    font-family: var(--ph-font); font-size: 1rem; font-weight: 400;
    color: var(--ph-body); margin-bottom: 1rem; line-height: 1.7;
  }

  .problem-content {
    font-family: var(--ph-font); font-size: 0.95rem; color: var(--ph-body);
    line-height: 1.75; margin: 0 auto 2.5rem; max-width: 75ch;
  }

  .problem-points {
    display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 1.25rem; margin-top: 1.5rem;
  }

  .problem-point {
    border: 1px solid var(--ph-dim);
    background: rgba(51, 255, 102, 0.03);
    padding: 1.5rem; text-align: left;
  }

  .problem-point:hover { border-color: var(--ph-bright); }

  .point-title {
    font-family: var(--ph-font); font-size: 1rem; font-weight: 700;
    color: var(--ph-head); margin-bottom: 0.75rem;
  }

  .point-description {
    font-family: var(--ph-font); font-size: 0.85rem;
    color: var(--ph-body); line-height: 1.7; margin: 0;
  }

  @media (max-width: 768px) {
    .problem-title { font-size: 1.3rem; }
    .problem-points { grid-template-columns: 1fr; }
  }
</style>
```

- [ ] **Step 3:** Verify + commit: `git commit -am "style(problem): phosphor boxes with ✗ markers"`

### Task 7: SolutionSection restyle — tree steps, ✓ features

**Files:** Modify: `devrandom/src/components/landing/SolutionSection.astro`.

- [ ] **Step 1:** Markup changes: replace `<div class="step-number">{index + 1}</div>` with `<div class="step-number">{index === solutionContent.data.steps.length - 1 ? '└─' : '├─'}</div>`; change `<h3 class="steps-title">How It Works</h3>` to `<h3 class="steps-title">the stack</h3>` and `<h3 class="features-title">Key Features & Benefits</h3>` to `<h3 class="features-title">what you get</h3>`; prefix feature titles: `<h4 class="feature-title">✓ {feature.title}</h4>`.
- [ ] **Step 2:** Replace the `<style>` block (same token treatment as Task 6 — complete block):

```html
<style>
  .solution-section { padding: 3rem 1rem; max-width: 1100px; margin: 0 auto; text-align: center; }
  .solution-header { margin-bottom: 1.5rem; }

  .solution-title {
    font-family: var(--ph-font); font-size: 1.6rem; font-weight: 700;
    text-transform: uppercase; letter-spacing: 0.04em; color: var(--ph-head);
    margin-bottom: 0.75rem;
  }

  .solution-subtitle {
    font-family: var(--ph-font); font-size: 1rem; font-weight: 400;
    color: var(--ph-body); margin-bottom: 1rem; line-height: 1.7;
  }

  .solution-content {
    font-family: var(--ph-font); font-size: 0.95rem; color: var(--ph-body);
    line-height: 1.75; margin: 0 auto 3rem; max-width: 75ch;
  }

  .steps-title, .features-title {
    font-family: var(--ph-font); font-size: 1.1rem; font-weight: 700;
    color: var(--ph-bright); text-shadow: none; text-transform: lowercase;
    margin-bottom: 1.5rem;
  }

  .steps-title::before, .features-title::before { content: "── "; color: var(--ph-dim); }
  .steps-title::after, .features-title::after { content: " ──"; color: var(--ph-dim); }

  .how-it-works { margin-bottom: 3rem; }

  .steps-grid { display: grid; grid-template-columns: 1fr; gap: 0; margin-top: 1rem; text-align: left; max-width: 860px; margin-left: auto; margin-right: auto; }

  .step {
    display: grid; grid-template-columns: 2.2rem 1fr; column-gap: 0.6rem;
    padding: 1rem 0.5rem; border-left: 1px solid var(--ph-dim);
  }

  .step-number {
    font-family: var(--ph-font); color: var(--ph-dim); font-size: 1rem; line-height: 1.5;
  }

  .step-title {
    font-family: var(--ph-font); font-size: 1rem; font-weight: 700;
    color: var(--ph-head); margin-bottom: 0.4rem; grid-column: 2;
  }

  .step-description {
    font-family: var(--ph-font); font-size: 0.85rem; color: var(--ph-body);
    line-height: 1.7; margin: 0; grid-column: 2;
  }

  .step-title { grid-row: 1; }
  .step-number { grid-row: 1 / span 2; }

  .features-grid {
    display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 1.25rem; margin-top: 1rem;
  }

  .feature {
    border: 1px solid var(--ph-dim); background: rgba(51, 255, 102, 0.03);
    padding: 1.5rem; text-align: left;
  }

  .feature:hover { border-color: var(--ph-bright); }

  .feature-title {
    font-family: var(--ph-font); font-size: 1rem; font-weight: 700;
    color: var(--ph-bright); margin-bottom: 0.75rem;
  }

  .feature-description {
    font-family: var(--ph-font); font-size: 0.85rem; color: var(--ph-body);
    line-height: 1.7; margin-bottom: 0.9rem;
  }

  .feature-benefit {
    font-family: var(--ph-font); font-size: 0.8rem; color: var(--ph-head);
    line-height: 1.6; margin: 0; padding: 0.7rem 0.9rem;
    border-left: 2px solid var(--ph-bright); background: rgba(51, 255, 102, 0.05);
  }

  @media (max-width: 768px) {
    .solution-title { font-size: 1.3rem; }
    .features-grid { grid-template-columns: 1fr; }
  }
</style>
```

- [ ] **Step 3:** Verify + commit: `git commit -am "style(solution): tree-listing stack + ✓ feature boxes"`

### Task 8: Static roadmap replaces the Preact timeline

**Files:** Create: `devrandom/src/components/landing/Roadmap.astro`. Modify: `devrandom/src/components/landing/TimelineSection.astro`. Delete: `devrandom/src/components/landing/RoadmapTimeline.tsx`.

- [ ] **Step 1:** Create `Roadmap.astro`:

```astro
---
// Static git-log-style roadmap (replaces the Preact gradient timeline)
const phases = [
  {
    mark: '*', state: 'shipped', title: 'foundations', tag: 'identity & memory kernels',
    items: [
      'cesr: the agent ID toolkit — published on crates.io, fuzzed, tested byte-for-byte against the reference',
      'nexus: the flight-recorder engine — approaching its 1.0 freeze, embedded and Postgres storage',
      'every claim backed by public CI: tests, fuzzing, and benchmarks on every commit',
    ],
  },
  {
    mark: '*', state: 'now', title: 'runtime', tag: 'actors over the wire',
    items: [
      'bombay: the agent runtime — rebuilt piece by piece under a strict quality bar',
      'machines talk directly: peer-to-peer messaging with no broker in the middle',
      'the identity engine: issuing, rotating, delegating, and revoking IDs as pure, testable logic',
    ],
  },
  {
    mark: '*', state: 'next', title: 'accountable agents', tag: 'identity-bearing actors',
    items: [
      'agents whose ID you issue — not a vendor account you rent',
      'grant authority, watch it being used, take it back mid-task',
      'the demo: kill a live agent’s authority in front of you — even offline',
    ],
  },
  {
    mark: '*', state: 'later', title: 'clients & mesh', tag: 'everywhere, with or without internet',
    items: [
      'command line, web, and phone apps — your keys never leave your device',
      'the airplane-mode demo: your devices keep working as a team, offline',
      'share your GPU: serve local models to your own devices — with permissions and receipts',
    ],
  },
];
---

<div class="roadmap">
  <h2 class="roadmap-title">Roadmap</h2>
  <p class="roadmap-sub">built bottom-up, in public: each layer ships with its receipts — tests, fuzzing, benchmarks — before the next one stands on it.</p>

  <div class="log">
    {phases.map((phase) => (
      <div class="log-entry">
        <p class="log-head">
          <span class="log-mark">{phase.mark}</span>
          <span class={`log-state state-${phase.state}`}>[{phase.state}]</span>
          <span class="log-title">{phase.title}</span>
          <span class="log-tag">— {phase.tag}</span>
        </p>
        <ul class="log-items">
          {phase.items.map((item) => <li>{item}</li>)}
        </ul>
      </div>
    ))}
  </div>

  <div class="endgame">
    <p class="endgame-title">the endgame</p>
    <p class="endgame-body">software that acts on your behalf should be provable, stoppable, and yours. we're building the infrastructure that turns those three words into technical guarantees instead of marketing.</p>
  </div>
</div>

<style>
  .roadmap { max-width: 860px; margin: 0 auto; padding: 3rem 1rem; }

  .roadmap-title {
    font-family: var(--ph-font); font-size: 1.6rem; font-weight: 700;
    text-transform: uppercase; letter-spacing: 0.04em; color: var(--ph-head);
    text-align: center; margin-bottom: 0.75rem;
  }

  .roadmap-sub {
    font-family: var(--ph-font); font-size: 0.95rem; color: var(--ph-body);
    line-height: 1.7; text-align: center; margin-bottom: 2.5rem;
  }

  .log { border-left: 1px solid var(--ph-dim); padding-left: 1.25rem; display: flex; flex-direction: column; gap: 1.75rem; }

  .log-head { font-family: var(--ph-font); font-size: 1rem; margin-bottom: 0.5rem; }
  .log-mark { color: var(--ph-bright); margin-right: 0.5rem; }
  .log-state { font-weight: 700; margin-right: 0.5rem; }
  .state-shipped { color: var(--ph-bright); }
  .state-now { color: var(--ph-head); text-shadow: var(--ph-glow); }
  .state-next, .state-later { color: var(--ph-dim); }
  .log-title { color: var(--ph-head); font-weight: 700; }
  .log-tag { color: var(--ph-dim); }

  .log-items { list-style: none; margin: 0; padding: 0; }
  .log-items li {
    font-family: var(--ph-font); font-size: 0.85rem; color: var(--ph-body);
    line-height: 1.8; padding-left: 1.4rem; position: relative;
  }
  .log-items li::before { content: "·"; position: absolute; left: 0.4rem; color: var(--ph-dim); }

  .endgame { border: 1px solid var(--ph-dim); padding: 1.5rem; margin-top: 2.5rem; text-align: center; }
  .endgame-title { font-family: var(--ph-font); color: var(--ph-bright); font-weight: 700; margin-bottom: 0.6rem; }
  .endgame-title::before { content: "── "; color: var(--ph-dim); }
  .endgame-title::after { content: " ──"; color: var(--ph-dim); }
  .endgame-body { font-family: var(--ph-font); font-size: 0.9rem; color: var(--ph-body); line-height: 1.75; margin: 0; }
</style>
```

- [ ] **Step 2:** Replace `TimelineSection.astro` content: swap `import RoadmapTimeline from './RoadmapTimeline.tsx';` for `import Roadmap from './Roadmap.astro';` and `<RoadmapTimeline client:load />` for `<Roadmap />`. Keep the wrapper styles.
- [ ] **Step 3:** `git rm devrandom/src/components/landing/RoadmapTimeline.tsx`
- [ ] **Step 4:** Verify (build must pass with the tsx gone) + commit: `git commit -am "feat(roadmap): static git-log roadmap, retire Preact timeline"`

### Task 9: Mission + Team restyle

**Files:** Modify: `devrandom/src/components/landing/MissionSection.astro` (style block), `devrandom/src/components/landing/TeamSection.astro` (style block + emoji links).

- [ ] **Step 1:** MissionSection: the section previously sat on `background: #000` set by `index.astro` (now removed). Replace its `<style>` block's `.mission-*` rules with:

```html
<style>
  .mission-section * { box-sizing: border-box; }
  .mission-section { width: 100%; padding: 3.5rem 1rem; text-align: center; overflow-x: hidden; }
  .mission-container { max-width: 860px; margin: 0 auto; padding: 0 1rem; }

  .mission-title {
    font-family: var(--ph-font); font-size: 1.6rem; font-weight: 700;
    letter-spacing: 0.04em; color: var(--ph-head); margin-bottom: 2rem;
  }

  .mission-content { text-align: left; border-left: 2px solid var(--ph-bright); padding-left: 1.5rem; }

  .mission-content p {
    font-family: var(--ph-font); font-size: 0.95rem; color: var(--ph-body);
    line-height: 1.8; margin-bottom: 1rem;
  }
</style>
```

(Keep any additional existing rules that don't conflict — e.g. responsive blocks — but recolor: any `color: #fff`/`#000` values become the tokens above.)

- [ ] **Step 2:** TeamSection: replace emoji link labels — `🔗 LinkedIn` → `[linkedin]`, `😺 GitHub` → `[github]`, `🐦 Twitter` → `[twitter]`; remove the `console.log('Member Data:', member.data);` line. Replace the style block:

```html
<style>
  .team-section { margin: 0 auto; padding: 3rem 1rem; max-width: 800px; }

  .team-title {
    font-family: var(--ph-font); font-size: 1.3rem; font-weight: 700;
    color: var(--ph-head); text-align: center; margin-bottom: 2rem;
  }
  .team-title::before { content: "── "; color: var(--ph-dim); }
  .team-title::after { content: " ──"; color: var(--ph-dim); }

  .team-grid { display: flex; justify-content: center; gap: 2rem; flex-wrap: wrap; }

  .team-member {
    border: 1px solid var(--ph-dim); background: rgba(51, 255, 102, 0.03);
    padding: 2rem; text-align: center; max-width: 320px;
  }

  .team-avatar { margin-bottom: 1rem; display: flex; justify-content: center; }

  .avatar-image {
    width: 80px; height: 80px; border-radius: 0; object-fit: cover;
    border: 1px solid var(--ph-dim); filter: grayscale(60%) sepia(20%) hue-rotate(80deg);
  }

  .member-name { font-family: var(--ph-font); font-size: 1.05rem; font-weight: 700; color: var(--ph-head); margin-bottom: 0.4rem; }
  .member-role { font-family: var(--ph-font); font-size: 0.85rem; color: var(--ph-bright); margin-bottom: 1rem; }
  .member-bio { font-family: var(--ph-font); font-size: 0.8rem; color: var(--ph-body); line-height: 1.7; margin-bottom: 1.25rem; }

  .member-links { display: flex; justify-content: center; gap: 0.75rem; }
  .member-link { font-family: var(--ph-font); font-size: 0.8rem; color: var(--ph-body); text-decoration: none; }
  .member-link:hover { color: var(--ph-bright); }
</style>
```

- [ ] **Step 3:** Verify + commit: `git commit -am "style(mission,team): phosphor quote-block mission, mono team card, drop emoji"`

### Task 10: FinalCTA + Footer restyle (and footer copy fixes)

**Files:** Modify: `devrandom/src/components/landing/FinalCTA.astro` (style rules only — markup already correct), `devrandom/src/components/layout/../landing/LandingFooter.astro` (markup copy fixes + style block).

- [ ] **Step 1:** FinalCTA: in the `<style>` block, recolor to tokens — `.final-cta { background: transparent; border-top: 1px solid var(--ph-dim); }`; `.cta-title { color: var(--ph-head); font-weight: 700; text-transform: uppercase; letter-spacing: 0.04em; }`; `.cta-description { color: var(--ph-body); }`; `.cta-email-input`/`.cta-email-submit`: copy the exact rules from Task 5's `.email-input`/`.email-submit`; `.cta-github { color: var(--ph-dim); } .cta-github a { color: var(--ph-body); } .cta-github a:hover { color: var(--ph-bright); }`. Any remaining `#fff`/`#000`/`rgba(0,0,0,…)` values in the block become tokens.
- [ ] **Step 2:** LandingFooter markup fixes:
  - tagline: `Securing the AI era with verifiable intelligence` → `agents you can prove. agents you can stop.`
  - GitHub href: `https://github.com/devrandom-io` → `https://github.com/devrandom-labs`; label `😺 GitHub` → `[github]`
  - email label `✉️ hello@devrandom.co` → `[hello@devrandom.co]`
  - location: `🇳🇴 Made in Norway, Oslo` → `made in oslo, norway`
  - copyright: `© 2025 devrandom • Building the future of AI security` → `© 2026 devrandom · built in the open`
  - footer logo `<img>`: keep, add `style="filter: invert(1) opacity(0.5);"` OR replace with `<span class="footer-wordmark">devrandom_</span>` — choose the span (reliable): delete the img, add the span, style `.footer-wordmark { font-family: var(--ph-font); color: var(--ph-bright); font-weight: 700; }`
  - delete the redundant smooth-scroll `<script>` block (nav already sets `scroll-behavior: smooth`).
- [ ] **Step 3:** LandingFooter style recolor: `.landing-footer { background: var(--ph-bg); color: var(--ph-body); border-top: 1px solid var(--ph-dim); }`; headings → `color: var(--ph-head)`; links → `color: var(--ph-body)`, hover `color: var(--ph-bright)`, remove `transform: translateX(4px)`; `.footer-bottom { border-top: 1px solid var(--ph-dim); background: transparent; }`; location/copyright → `color: var(--ph-dim)`.
- [ ] **Step 4:** Verify + commit: `git commit -am "style(cta,footer): phosphor recolor + fix stale footer copy and GitHub org link"`

### Task 11: Final sweep, push, PR

**Files:** none new.

- [ ] **Step 1:** Grep sweep — all must return nothing (in `devrandom/src`): `grep -rn 'synthwave\|BackgroundCanvas\|RoadmapTimeline' src/`; `grep -rnE '😺|✉️|🐦|🔗|🇳🇴|🚀|🔬|🔐|🧱|🕸️|🔑|📱' src/`; `grep -rn 'devrandom-io' src/`.
- [ ] **Step 2:** Full verification build one last time. Expected: pass, and the `dist/` output contains no references to the deleted components.
- [ ] **Step 3:** Push and open the PR:

```bash
git push -u origin design/crt-phosphor
gh pr create --head design/crt-phosphor --base main \
  --title 'design: raw-phosphor terminal reskin' \
  --body 'Implements the approved spec (docs/superpowers/specs/2026-07-05-crt-phosphor-redesign-design.md): phosphor tokens + scanlines, terminal nav, transcript hero with plain verbs, tree-style stack, git-log roadmap (Preact timeline retired), phosphor mission/team/CTA/footer, stale footer copy + GitHub org link fixed. Copy otherwise unchanged. Check the Netlify preview on desktop + mobile; reduced-motion disables the cursor blink.'
```

- [ ] **Step 4:** Report the Netlify deploy-preview URL to Joel for visual sign-off. Merge only after his approval.

---

## Self-review notes

- Spec coverage: tokens/scanlines (T1), shell (T2), nav (T3), hero+transcript+status (T4), prompt email (T5), problem ✗ (T6), solution tree/✓ (T7), git-log roadmap + endgame box (T8), mission quote-block + team (T9), CTA/footer + copy bugs (T10), a11y/reduced-motion in T1 (`.ph-cursor` media query) + final sweep (T11). OG image + wasm demo embed: explicitly out of scope per spec.
- Single-hue discipline: no non-green colors introduced anywhere; ✗ uses glyph + glow for emphasis, not red (spec: "no other hues").
- Type consistency: `.ph-*` utilities defined once in T1 and referenced by exact name in T3–T10; `--ph-*` custom properties used verbatim throughout.

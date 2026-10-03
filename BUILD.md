# BUILD.md — Souraverse Execution & Implementation Specification

## 1. Purpose & Build Philosophy

This document is the practical build specification for **Souraverse v0.1 → v1.0**. It translates `SOURAVERSE.md` (identity & philosophy) and `ARCHITECTURE.md` (structure & visitor flow) into concrete visual, interactive, and technical instructions.

### Core Build Rules
1. **Two Sides of the Same Coin (100% Shared Architecture):**
   - **Dark World (*Velvet Night Studio*)** and **Light World (*Golden Daydream*)** use the exact same DOM structure, layout, section order, and interactive mechanics.
   - Visitors can switch between Dark and Light **at will, at any scroll position**, via the persistent Möbius/Coin-Flip switcher (after first encountering both faces in the Möbius Loader).
2. **Art-Directed & Warm—Never Cold Brutalist:**
   - Avoid harsh brutalist grids, raw system tables, or sterile corporate templates.
   - Use layered depth, tactile grain, expressive serif + geometric sans + hand-drawn marginalia typography, and organic motion.
3. **Zero-Code Ownership for Sourav:**
   - All portfolio text, project entries, career milestones, thoughts, and image/SVG asset paths must be cleanly separated into a single structured data file (`data/souraverseData.js`) so Sourav can update copy, swap cutout images, or add projects without touching animation code.
4. **No Unapproved Content Invention:**
   - Where final project images, cutout portraits, or personal copy are not yet supplied, use **explicitly marked, art-directed Souraverse placeholders** (`[PLACEHOLDER: ...]`) that visually demonstrate the exact composition and interaction until swapped.

---

## 2. Visual System: Two Manifestations of One World

### 2.1 Color Tokens

Both worlds use CSS custom properties swapped instantaneously (with a smooth visual morph/flip transition) on the root element (`[data-world="dark"]` vs. `[data-world="light"]`).

| Semantic Token | Dark World: *Velvet Night Studio* | Light World: *Golden Daydream* | Usage |
|---|---|---|---|
| `--bg-primary` | `#121116` (Deep Velvet Obsidian) | `#FAF5EC` (Warm Daydream Parchment) | Main canvas background |
| `--bg-elevated` | `#191820` (Lifted Charcoal Velvet) | `#F2E9DC` (Sunlit Studio Paper) | Section & card surfaces |
| `--bg-deep` | `#131B2E` (Midnight Indigo-Navy) | `#EDE0CE` (Warm Sand / Soft Clay) | Contact & deep atmospheric backdrops |
| `--text-primary` | `#F5F0E6` (Pearl Bone) | `#1C1A17` (Deep Charcoal Ink) | Headlines & primary copy |
| `--text-secondary` | `#A39E93` (Warm Pewter) | `#5C554B` (Warm Graphite) | Body copy & descriptions |
| `--text-muted` | `#6E6A63` (Muted Ash) | `#8C8275` (Muted Stone) | Captions, metadata, timestamps |
| `--accent-primary` | `#D4AF37` (Aged Warm Gold) | `#E07A5F` (Vibrant Terracotta / Coral) | Primary interactive highlights, eyebrows, active markers |
| `--accent-secondary` | `#4F7CFF` (Electric Cobalt Glow) | `#52B788` / `#8E7DBE` (Mint & Lavender Pop) | Orbital glow, secondary badges, squiggle highlights |
| `--border-subtle` | `rgba(245, 240, 230, 0.10)` | `rgba(28, 26, 23, 0.10)` | Hairline dividers & card borders |

### 2.2 Typography System

Three complementary voices that work across both worlds:

1. **Display / Philosophical Voice (`--font-display`):**
   - **Font:** *Instrument Serif* or *DM Serif Display* (Regular & Italic)
   - **Usage:** `SOURAVERSE` hero display, section titles, philosophical statements, large stat numerals, Contact headline.
2. **UI & Body Voice (`--font-sans`):**
   - **Font:** *Space Grotesk* or *Plus Jakarta Sans* (300, 400, 500, 600)
   - **Usage:** Role positioning, body paragraphs, project metadata, navigation rail, buttons, case study copy.
3. **Hand-Drawn / Marginalia Voice (`--font-hand`):**
   - **Font:** *Caveat* or *Reenie Beanie* (paired with custom hand-drawn SVG squiggles/arrows)
   - **Usage:** Orbiting thought annotations, sketchbook-style callouts around the portrait, candid notes in the Thoughts & Case Study layers.

---

## 3. Section-by-Section Build Specification

### 3.1 `00` — Threshold: The Dual-World Möbius Loader
- **What renders:**
  - Full-screen overlay showing a 3D-styled SVG **Möbius Strip** in the center of the viewport.
  - One surface of the ribbon is rendered in *Velvet Night* tones (obsidian & warm gold); the twisted inner/opposite surface is rendered in *Golden Daydream* tones (warm cream, coral, lavender).
  - A luminous point travels continuously along the path of the Möbius strip, seamlessly crossing from Dark to Light and back.
  - Subtle progress counter (`00 → 100%`) + whispered line: *"Two sides of the same mind..."*
- **Exit Transition (~1.4s total):**
  - The Möbius ribbon scales up, untwists, and locks into the **tilted 3D elliptical orbit track** of the Landing section as the curtain dissolves.

---

### 3.2 `01` — Landing: Philosophical Cutout + 3D Tilted Orbit + Living Squiggles

#### Layer Stack (Back to Front in Z-Space)
1. **Layer 1 (Atmosphere):** Velvet radial glow (or warm sunlit pastel glow in Light Mode) + subtle tactile film grain (3.5% opacity).
2. **Layer 2 (Giant Background Type):** Colossal stroked/outlined **`SOURAVERSE`** display typography spanning behind the portrait.
3. **Layer 3 (Back Half of the 3D Orbit):** Orbiting artifacts on the far arc of the tilted elliptical ring (passing *behind* Sourav's head and shoulders).
4. **Layer 4 (Center Anchor — The Cutout Portrait):**
   - High-contrast cutout of Sourav in a classical philosophical posture.
   - **Dark Mode treatment:** Monochrome / duotone charcoal-and-bone cutout with dramatic rim lighting and subtle gold/cobalt shadow cast.
   - **Light Mode treatment:** Same portrait architecture treated with warm sunlit paper collage tones, vibrant halftone/pastel accents, and playful hand-drawn crown/doodle overlays.
5. **Layer 5 (Front Half of the 3D Orbit + Living Squiggles):**
   - Orbiting artifacts on the near arc of the tilted ring (passing *in front* of the cutout) + SVG **hand-drawn squiggled lines** with a subtle "boiling line" (frame-by-frame hand-drawn jitter) animation.
   - **7–9 Orbiting Elements:**
     1. *Bezier Pen & Control Handles* (Craft / Vector precision)
     2. *Monstera Leaf Fragment* (Organic beauty / Personal relic)
     3. *Classical Skull / Memento Mori* (Impermanence / Stoicism)
     4. *Playful Flamingo / Nostalgic Totem* (Absurdity / Fun)
     5. *Typography / Linguistic Glyph Scrap* (Language → Visuals)
     6. *Motion Keyframe / Play Prism* (Kinetic storytelling)
     7. *Folded Paper / Sketch Fragment* (Unfinished thoughts)
     8. *Hand-Drawn Squiggle Cluster* (Raw creative chaos)
6. **Layer 6 (Extreme Foreground Depth):** 2 softly blurred floating fragments near viewport edges for strong camera depth.

#### Interactions on the Landing
- **Mouse Movement (3D Parallax + Orbit Disturbance):**
  - Moving the cursor tilts the camera perspective across all 6 Z-layers (foreground shifts opposite to background).
  - Hovering near an orbiting relic gently pushes it, speeds up its local squiggle boil, and reveals a tiny handwritten marginalia whisper (e.g., *"form vs. shadow"*, *"6+ yrs of visual chaos"*, *"meaning is made"*).
- **Scroll Beat 0 (`0%` Scroll):**
  - Pure key visual: Giant stroked `SOURAVERSE` + Cutout Portrait + 3D Tilted Orbit. No clutter.
- **Scroll Beat 1 (`10%–35%` Scroll — Identity Reveal):**
  - As the user scrolls, the foreground blur elements drift past the camera, the orbital ring widens slightly, and the professional identity locks into crisp focus beside/below the portrait:
    - **Headline:** `SOURAV BARUA`
    - **Positioning Eyebrow:** `SENIOR VISUALIZER & ART DIRECTION · DHAKA`
    - **Sub-line:** A concise one-line hook + quick CTA pill (`Explore Selected Work ↓` / `Flip World ◐`).

---

### 3.3 Navigation & World-Switching System

1. **Vertical Section Rail (Right or Left Viewport Edge):**
   - Minimal vertical track with nodes for:
     - `01 · Orbit` (Landing)
     - `02 · Self` (Intro)
     - `03 · Works` (Selected Work)
     - `04 · Mind` (Thoughts)
     - `05 · Path` (Career)
     - `06 · Signal` (Contact)
   - Active node expands with a warm gold (Dark) or coral (Light) indicator; clicking any node smooth-scrolls to that section.
2. **Persistent Top-Right / Corner Utility Dock:**
   - **Möbius World Switcher Button (`◐ Velvet Night` / `◑ Golden Daydream`):**
     - Features a mini animated Möbius loop icon.
     - Clicking flips `data-world="dark"` ↔ `data-world="light"` in place with a smooth rotational/ripple veil so the visitor can inspect any section in both worlds immediately.
   - **Quick Route Triggers:** `Work Archive` · `Solutions` · `CV`

---

### 3.4 `02` — Personal Introduction (About)
- **Layout:** Asymmetric two-column editorial composition.
  - **Left Column:** Expressive display statement introducing Sourav's dual nature—a Senior Visualizer & Art Director with a background in linguistics who approaches design by turning abstract language and philosophy into striking visual systems.
  - **Right Column:** Interactive "Dual-Identity Card" + 3 core pillars (*Visual Direction*, *Conceptual Systems*, *Motion & Campaign Craft*) with handwritten marginalia notes that shift tone between Dark and Light modes.

---

### 3.5 `03` — Selected Work (4–5 Curated Projects)
- **Layout Rhythm (Asymmetric Editorial Grid):**
  - **Project 01 (Flagship):** Full-width immersive stage card (e.g., *Sustainable Jute Bag Corporate Gift Experience* or primary flagship campaign—with interactive floating component preview).
  - **Projects 02 & 03:** Asymmetric 7-col / 5-col staggered pair.
  - **Project 04:** Full-width horizontal showcase (Motion / Brand Campaign).
  - **Project 05 (Optional 5th slot):** Editorial feature card + direct bridge to **"Explore Full Categorized Archive (All Works) →"**.
- **Card Information Hierarchy:**
  - Discipline Tag(s) + Year
  - Project Title (Display Serif)
  - Client / Brand + **My Role** badge
  - 1-sentence conceptual hook
- **Clicking a Project → Case Study View (Drawer / Dedicated Route):**
  - Opens a rich, distraction-free Case Study view containing:
    1. Full-bleed hero visual
    2. Title + Mandatory Metadata Bar (**Client · Year · My Role · Deliverables**)
    3. **The Brief / Problem**
    4. **The Thinking & Concept** (plus optional *Project-Specific Interactive Breakdown*, such as deconstructing the Jute Bag gift components)
    5. **Execution Gallery**
    6. **Outcome / Impact**
    7. **Next Project →** & **← Back to Souraverse** navigation.

---

### 3.6 `04` — Thoughts & Worldview (Interactive Mind Canvas)
- **Purpose:** Express Sourav's philosophical backbone (Plato, impermanence, stoicism, *anatta*, *karuna*, Camus/Sisyphus) without turning the site into an academic essay.
- **Structure:** An interactive constellation/board of **5–6 Thought Nodes / Cards** that visitors can hover, drag slightly, or click to flip/expand:
  - *Node 01 — Shadows & Forms (Plato):* Looking past the surface brief to find the real idea.
  - *Node 02 — The Happy Sisyphus (Camus & Craft):* Why the work is never "finished," only submitted—and finding joy in pushing the boulder.
  - *Node 03 — Impermanence & Karuna:* Designing with empathy in a world where everything changes.
  - *Node 04 — Language Before Image:* How linguistics shapes visual storytelling.
  - *Node 05 — The Permission to Play:* Why serious craft and nostalgic absurdity belong in the same mind.
- **Dark vs. Light Expression:**
  - In **Dark Mode**, each node foregrounds the poetic/philosophical lens on design.
  - In **Light Mode**, the exact same nodes foreground the candid, playful, real-life studio version of that thought.

---

### 3.7 `05` — Career & Credibility
- **Top Strip (Verified Impact Metrics):**
  - 3–4 clean typographic stat blocks with hairline rules (e.g., `6+ Years Experience`, `Brands & Campaigns`, `Art Direction & Visual Systems`, `∞ Unfinished Thoughts`).
- **Career Progression Timeline:**
  - Scroll-revealed vertical/stepped timeline showing progression across roles, responsibilities, and creative leadership.
- **CV Integration:**
  - Prominent action bar: **View Interactive CV** (opens clean modal/route) + **Download CV (PDF)**.

---

### 3.8 `06` — Contact & Supporting Destinations
- **Contact Section (Main Scroll Resolution):**
  - Deep atmospheric surface (`--bg-deep`).
  - Dual path:
    1. **For Hirers / Creative Directors:** Direct one-click email copy, LinkedIn, Behance, and CV download.
    2. **For Clients / Commissions:** Quick interactive **"Start a Project / Solutions"** inquiry trigger (Name, Email, Project Type chips, Message).
- **Separate Supporting Destinations (Accessible via Dock & CTAs without losing state):**
  1. **Categorized Work Archive View:** Filterable grid by *All*, *Branding & Identity*, *Campaign & Advertising*, *Social & Digital*, *Motion & 3D*, *Experimental*.
  2. **Services / Design Solutions View:** Problem → Solution packages (*Brand World & Identity*, *Campaign Art Direction*, *Social & Motion Systems*, *Event & Experiential Visuals*) mapped to proof projects.
  3. **CV / Resume View:** Clean, print-ready and web-readable curriculum vitae.

---

## 4. Technical Stack & Free Deployment Strategy

- **Recommended Stack:** Clean, modular **HTML5 / CSS3 / Vanilla JS (or lightweight Vite bundle)** with hardware-accelerated CSS 3D transforms + SVG animation.
  - *Why:* Zero lock-in, instant loading, easy to export/host anywhere for free (GitHub Pages, Netlify, Vercel, Cloudflare Pages), and 100% editable via a single `data.js` file without complex build failures.
- **Responsive Breakpoints:**
  - Desktop (`1200px+`): Full 3D cursor parallax + tilted orbital ring + vertical rail.
  - Tablet (`768px–1199px`): Scaled orbital ring + touch/scroll parallax.
  - Mobile (`<768px`): Preserves cutout + orbiting elements (driven by scroll & gentle autonomous float instead of mouse hover) + bottom/compact navigation bar with instant Dark/Light Coin-Flip button.

---

## 5. Build Milestones

- **Milestone 1 (v0.1 Interactive Prototype):**
  - Build the complete architectural skeleton with the **Dual-World Möbius Loader**, **Cutout + 3D Tilted Orbit + Living Squiggles Landing**, **In-Place Dark ↔ Light Coin-Flip Switcher**, **Main 6-Section Scroll**, **Interactive Jute-Bag Flagship Case Study Demo**, **Filterable Archive Modal**, **Solutions Modal**, and **CV View**.
- **Milestone 2 (Content & Asset Injection):**
  - Replace the cutout placeholder with Sourav's actual portrait cutout(s), plug in real project imagery/videos, verify career timeline details, and refine copy.
- **Milestone 3 (Polish & Free Launch):**
  - Fine-tune orbital speeds, squiggle boil, mobile touch feel, and deploy to a free live URL + custom domain setup.

---

## 6. v0.1 Prototype Status — Built

The first working skeleton is available in the workspace root:

- `index.html` — page structure, Möbius threshold, six-section journey, accessible dialog shell, and mobile quick-destination dock.
- `styles.css` — responsive art direction, both theme token sets, CSS-built project scenes, orbital depth, transitions, and reduced-motion handling. It deliberately uses local/system font stacks and inline/CSS art so the preview does not depend on network-loaded resources.
- `app.js` — vanilla-JS rendering, theme switching, orbit interactions, scroll rail, case-study/archive/services/CV dialogs, thought-card expansion, and the prototype form behavior.
- `data/souraverseData.js` — the single editable source for demo content, project entries, thoughts, career placeholders, service concepts, and orbital notes.

### Working in the prototype

- One shared page structure for *Velvet Night* and *Golden Daydream*, switchable in place at any scroll position.
- Brief, skippable Dual-World Möbius threshold; responsive cutout-portrait placeholder, orbital relics, hand-drawn SVG squiggles, pointer parallax, and first-scroll identity reveal.
- Six main sections, desktop section rail, and a mobile quick-destination dock.
- Five demo case-study cards, including an interactive component breakdown for the flagship sample; filterable archive; service-package dialog; printable CV placeholder; expandable worldview cards.
- The contact form is intentionally front-end-only and displays a notice; it does not transmit user data.

### Before any public launch

Everything marked or covered by the visible prototype notice is illustrative demo content—not a verified Sourav biography, work history, client list, outcome, statistic, or offer. Replace it with Sourav's approved wording, real portrait and project assets, verified employers/dates/metrics, real social/profile URLs, a supplied CV PDF, and a configured contact endpoint. The silhouette is an abstract placeholder, not Sourav's portrait. Do not publish sample claims as facts.

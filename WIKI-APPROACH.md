# Wiki Refactoring Approach

Working document for the ongoing wiki refactoring project. Covers the methodology established across the Mod Features pages, to be carried forward into Game Features and beyond.

---

## Per-Page Approach

**1. Read before anything else**
Read the existing wiki page, any archive chapters, and the relevant docs/source files before forming an opinion. Never propose changes to content you haven't read.

**2. Assess the page type**
Decide whether the page warrants substantial content or is better as a slim pointer page. Most Mod Features pages earned substantial treatment. A page only gets content it can actually support.

**3. Source hierarchy for accuracy**
- `docs/features/basics.md` — authoritative for keybinds in v2
- `data/input.lua` — ground truth for whether a keybind is registered
- `control.lua` — ground truth for what a keybind actually does
- Feature-specific scripts — ground truth for behavior and constants
- Archive chapters — v1.1 context only; may be outdated
- AI-generated stubs — trusted for nothing; verified against code before use

**4. Prose-first writing**
Explain how and why, not just what. Keys are mentioned inline as supporting detail, not listed as the primary content. No keybind-list sections followed by "see basics.md for details."

**5. Strip AI padding**
Remove: tips/best practices lists, limitations lists, "special behaviors" subsections, comparison tables, checklists, and any section whose content is "Content to add." These are placeholders dressed as content.

**6. Accuracy over completeness**
If something cannot be verified in the current code, don't include it confidently. The inaccuracies banner at the top covers residual uncertainty; it does not excuse stating things that are known to be wrong or unverified.

**7. Standard furniture**
- Inaccuracy banner at top (always, on all content pages)
- No "Under Construction" banner
- No broken local path links (`../FactorioAccess/docs/...`)
- No "see basics.md" cop-outs
- Related Pages section at the bottom linking to other wiki pages

**8. Verify then push**
After writing, confirm keybinds and behavior claims against source before committing. Push only when confident.

---

## Game Features Pages

Source hierarchy shifts for game feature pages: the base game is largely the same from 1.1 to 2.0, so archive chapters and the official Factorio wiki are more reliable. Code verification is less critical than for mod-specific features. The writing philosophy — prose-first, no padding, explain the why — stays the same.

---

## Pages Completed

### Mod Features
- Mod Cursor Features
- Scanner Tool
- Travel Points
- Kruise Kontrol
- Audio Features
- Syntrax Language

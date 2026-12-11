# Deskside™ — BNDR

A calm, offline-first workspace that turns messy notes, links, and dumps into tidy categories and a focused 3-or-5-task queue—kept privately on your device with explicit opt-in local storage.

Static Progressive Web App (PWA) unifying **Focus Queue** and **Note Sorter** in a single zero-dependency shell deployable directly from a GitHub Pages repository root.

## Files

| File | Purpose |
| :--- | :--- |
| `index.html` | Self-contained application (HTML, tokenized CSS, vanilla JS, opt-in `bndr_unified_v1` IndexedDB + `localStorage` fallback, inline Blob Web Worker, O(n) lexer/normalizer, inverted index, online learners, 3D interactive guide, file upload/export, SEO metadata, and PWA lifecycle hooks). |
| `manifest.webmanifest` | Web App Manifest (`id: "./"`, `start_url: "./"`, `scope: "./"`, `display: "standalone"`, `display_override: ["standalone", "minimal-ui"]`, Papyrus `#f6f4f1` theme/background colors, BNDR icons). |
| `sw.js` | Offline-first Service Worker (`CACHE_NAME = 'deskside-bndr-pwa-v8'`, precaches `./`, `./index.html`, `./manifest.webmanifest`, network-first navigation with OK-only caching and offline fallback, stale-while-revalidate static assets with `waitUntil`). |
| `README.md` | Source-faithful technical documentation and deployment instructions. |

## Architecture & Behavior

### 1. Opt-In Local Storage, Zero-Storage Mode & Data Safety
- **Opt-In Consent First (`#consentModal`):** On a fresh profile with no prior consent (`bndr_deskside_save_v1` absent), Deskside™ presents a plain-language storage choice (**Yes, Save (Recommended)** vs. **No Thanks**) before writing a single byte to device storage and before starting the walkthrough.
- **Strict Session-Only Mode ("No Thanks"):** Hard-gates `persistAll()`, `idbPutDump()`, and `pruneUnusedDumps()` so zero keys are written to `localStorage` or `IndexedDB`, and keeps the header `#syncStatus` indicator unlit (`Not saving`). Switching from saving ON to **Don't save (session only)** in Settings purges all local `IndexedDB` and `localStorage` records after confirmation.
- **IndexedDB Primary + Automatic Fallback ("Yes, Save"):** Stores data asynchronously across 6 object stores (`meta`, `tasks`, `notes`, `categories`, `dumps`, `learner`) in `bndr_unified_v1`, requests persistent storage via `navigator.storage.persist()`, and falls back automatically to `localStorage` (`bndr_unified_v1_fallback`) if IndexedDB is unavailable.
- **Zero Silent Save Failures:** If both IndexedDB and `localStorage` fail (e.g. `QuotaExceededError`), `#syncStatus` switches immediately to `data-sync="error"` (`Storage full` / `Save failed`) and `#snackBar` surfaces an actionable **Export backup** button.
- **Clear Data & Keep Saving:** Settings includes a dedicated **Clear data & keep saving** action that wipes all tasks, notes, categories, and dumps while keeping local persistence active.
- **Universal Confirmation Modal (`#confirmModal`):** Every destructive or reset action (deleting a task/note/category, clearing completed or all tasks/notes, resetting the Pomodoro timer, restoring a backup, clearing data while keeping saving, or disabling local storage) requires confirmation through the same token-matched dialog before mutating state.
- **On-Demand Raw Dumps & Full-Length Inputs:** Original raw dumps live in the `dumps` store keyed by `rawId`, load on demand for **Original** view or backup exports, and prune when unreferenced. Task and note bodies preserve 100% of characters untouched (folding cleanly above 600 characters with **Show more / Show less**).

### 2. Hardened O(n) Ingestion, Lexer, Blob Worker & Inverted Index
- **Single-Pass State-Machine Lexer (`segmentDump` / `isomorphicNormalize`):** Strips UTF-8 BOM (`\uFEFF`), null bytes (`\u0000`), and ECMA-48 ANSI CSI escape sequences; normalizes line endings; and parses:
  - String-escape-aware JSON objects/arrays (with depth-32 recursion guard) and NDJSON/JSONL streams.
  - RFC-4180 CSV, TSV, and semicolon-delimited blocks—including multi-line quoted cells, escaped `""` quotes, literal mid-cell inch marks (e.g. `24" IPS`), and trimmed trailing empty TSV columns.
  - GFM Markdown tables (1-dash, 2-dash, and colon-aligned separators) with backslash-escaped `\|` and backtick-enclosed `` `a | b` `` pipes preserved cleanly.
  - Nested fenced code blocks (`` ``` `` / `~~~`), YAML frontmatter, balanced-parenthesis Markdown links, task lists (`[x]` / `[ ]`), headings, blockquotes, and multi-turn transcripts (role labels, named speakers, `[HH:MM:SS]` timestamps, and SRT/WebVTT cues).
- **Unicode Multiset Isomorphism Guard (`verifyIsomorphism`):** Verifies Unicode alphanumeric token frequencies (`/[\p{L}\p{N}]+/gu`) via `Map<token, count>` across Latin and non-Latin scripts, falling back to raw text if any token deficit is detected.
- **ReDoS & Prototype-Pollution Hardening:** All hoisted regexes are linear-time bounded; custom category regexes reject nested quantifiers via `compileSafeRegex()`; learner dictionaries guard against `__proto__`, `constructor`, and `prototype` collisions via `isSafeKey()` and `Object.prototype.hasOwnProperty.call`.
- **Inline Blob Web Worker:** Offloads Note Sorter preview segmentation, normalization, and scoring when input exceeds 8 KB (`8192` chars) or stored notes exceed `50`, with automatic main-thread fallback.
- **Incremental Inverted Token Index (`createInvertedIndex`) & Cached Models:** Maintains `token -> Map<catId, tf>`, category document frequency (`tokenDf`), document counts/lengths, and structural `formatTags` incrementally on note mutations, paired with signature-cached compiled category models.

### 3. Client-Side Online Learning
- **Note Sorter (`notesLearner`):** Combines online Multinomial Naive Bayes (Laplace-smoothed log-likelihood lift + class priors), BM25-weighted TF-IDF centroids via the inverted index, positional heading/keyword hits, dynamic structural format signatures, evidence breadth, signal density, and total-mass dominance. Updates deterministically on manual refiles, **Confirm** approvals on `Uncertain match` notes, manual category creation, and preview merges (`mergeBoundaries`).
- **Focus Queue (`queueLearner`):** Online bounded L2-regularized perceptron/delta rule (`LR = 0.15`, weights clamped to `[0.2, 6.0]`) over `[survival, structural, maintenance, discretionary, timeAnchor, deferral]` plus a guarded term-to-tier/signal bias table. Keeps isolated urgency buzzwords neutral and prompts clarification for bare 1–2 word inputs.

### 4. Unified Shell, Always-On Exports, Visual System & Mobile Ergonomics
- **Single-Column View Switch & Bidirectional Handoff:** Header `.vt` switch (`Queue | Notes`, synced via `#queue` / `#notes` hash) pairs with Queue's `3 | 5` toggle and Notes' **Categories** panel. `→ Queue` spawns scored tasks linked via `sourceNoteId`; `→ Notes` routes tasks into Note Sorter preview.
- **File Upload & Always-On Structured Exports:** Upload or drag-and-drop `.txt`, `.md`, `.markdown`, `.json`, `.jsonl`, `.ndjson`, `.csv`, `.tsv`, `.log`, `.yaml`, `.yml`, `.xml`, or `.html` files (up to 5 MB each). **Download HTML**, **Download JSON**, and **Copy JSON** work anytime regardless of local storage opt-in status. **Restore…** accepts pasted JSON or uploaded `.json` files across `bndr-unified`, `bndr-note-sorter`, `note-sorter`, and `bndr-focus-queue` formats.
- **Studio Pomodoro Timer & 3D Guide:** Slim focus bar above Queue (25m Focus / 5m Break, etched progress ruler, 5-bar stepped Web Audio chime, live header countdown pill in Notes) plus an 8-step interactive spotlight walkthrough (**Guide** in the footer) and direct developer contact link.
- **Globalized Neon & Papyrus Token System:** 100% CSS-variable tokenized colors, shadows, and fonts across `Light (Papyrus)`, `Dark`, and `System` modes and all 4 accents (`Blue` `#00F0FF`, `Purple` `#9D00FF`, `Lime` `#CCFF00`, `Slate`), with automatic Papyrus contrast (`--on-accent: #0a0a0a` on bright neon), accent-matched `#syncStatus` indicator dot, and accent-synced scrollbars (`scrollbar-color` + `::-webkit-scrollbar-thumb`).
- **Mobile-First PWA Ergonomics:** Pinch-zoom locked viewport (`maximum-scale=1,minimum-scale=1,user-scalable=no,viewport-fit=cover`) reinforced by `touch-action: pan-x pan-y` and multi-touch/gesture/ctrl+wheel guards, `env(safe-area-inset-*)` padding, `100dvh` sizing, `16px` touch input floor across all `input,select,textarea` elements to prevent iOS Safari auto-zoom, and `44px` coarse-pointer tap targets.

## Hosting on GitHub Pages

1. Place `index.html`, `manifest.webmanifest`, `sw.js`, and `README.md` in the repository root.
2. Open **Settings → Pages → Build and deployment → Source: Deploy from a branch** (`main`, `/ (root)`).
3. Visit the published HTTPS URL and select **Install** or **Add to Home Screen**.

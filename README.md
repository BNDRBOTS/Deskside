# Deskside™ — BNDR

A calm, offline-first workspace that turns messy notes, links, and dumps into tidy categories and a focused 3-or-5-task queue—stored privately and locally on your device for fast daily clarity.

Static Progressive Web App (PWA) unifying **Focus Queue** and **Note Sorter** in a single shell deployable directly from a public GitHub Pages repository root.

## Files

| File | Purpose |
| :--- | :--- |
| `index.html` | Self-contained application (HTML, CSS, vanilla JS, `bndr_unified_v1` IndexedDB storage, inline Blob Web Worker, O(n) lexer/normalizer, inverted index, online learners, 3D interactive guide, file upload/export, SEO metadata, and PWA lifecycle hooks). |
| `manifest.webmanifest` | Web App Manifest (`id: "./"`, `start_url: "./"`, `scope: "./"`, `display: "standalone"`, `display_override: ["standalone", "minimal-ui"]`, BNDR icons). |
| `sw.js` | Offline-first Service Worker (`CACHE_NAME = 'deskside-bndr-pwa-v4'`, precaches `./`, `./index.html`, `./manifest.webmanifest`, network-first navigation with OK-only caching and cached fallback, stale-while-revalidate static assets with `waitUntil`). |
| `README.md` | Source-faithful technical documentation and deployment instructions. |

## Architecture & Behavior

### 1. Local Storage & Full-Length Inputs
- **IndexedDB (`bndr_unified_v1`):** Asynchronous local storage across 6 object stores (`meta`, `tasks`, `notes`, `categories`, `dumps`, `learner`), calling `navigator.storage.persist()` on boot and falling back to `localStorage` (`bndr_unified_v1_fallback`) when IndexedDB is unavailable.
- **One-Time Legacy Migration:** On initial boot with an empty database (`!meta.migrated`), imports existing records from legacy `localStorage` keys (`bndr_focus_queue_v1`, `fq3`, `bndr_note_sorter_v1`, `ns1`) while keeping legacy keys intact.
- **On-Demand Raw Dumps:** Original raw source dumps live exclusively in the `dumps` store keyed by `rawId`, load into memory on demand when clicking **Original** or exporting backups, and prune automatically when referencing notes are removed.
- **Graceful Quota Handling:** Catches `QuotaExceededError` on storage writes and displays an in-app snack notification.
- **Full-Length Content:** Task and note bodies store 100% of characters untouched (short metadata fields remain bounded at `id <= 40`, category `name <= 40`, and keyword entries `<= 40` chars / up to `120` per category). Items over 600 characters fold cleanly with **Show more / Show less**.

### 2. High-Throughput Ingestion, O(n) Lexer, Blob Worker & Inverted Index
- **Single-Pass State-Machine Lexer (`segmentDump` / `isomorphicNormalize`):** Strips UTF-8 BOM, normalizes line endings, and parses string-escape-aware JSON objects/arrays, NDJSON/JSONL records, YAML frontmatter, RFC-4180 CSV/TSV blocks, nested fenced code blocks (`` ``` `` / `~~~`), Markdown headings bound forward to their body, Markdown tables, lists, blockquotes, and multi-turn transcripts.
- **Multiset Isomorphism Guard (`verifyIsomorphism`):** Verifies alphanumeric token frequencies via `Map<token, count>` and retains raw text whenever a frequency deficit is detected.
- **Inline Blob Web Worker:** Offloads Note Sorter preview segmentation, normalization, and scoring when input exceeds 8 KB (`8192` chars) or stored notes exceed `50`, with automatic main-thread fallback.
- **Incremental Inverted Token Index (`createInvertedIndex`) & Cached Models:** Maintains `token -> Map<catId, tf>`, category document frequency (`tokenDf`), document counts/lengths, and structural `formatTags` incrementally on note add/edit/refile/delete, paired with signature-cached compiled category models.

### 3. Client-Side Online Learning
- **Note Sorter (`notesLearner`):** Combines online Multinomial Naive Bayes (Laplace-smoothed log-likelihood lift + class priors), BM25-weighted TF-IDF centroids via the inverted index, positional heading/keyword hits, dynamic structural format signatures, evidence breadth, signal density, and total-mass dominance. Updates deterministically on manual refiles, **Confirm** approvals on `Uncertain match` notes, manual category creation, and preview merges (`mergeBoundaries`).
- **Focus Queue (`queueLearner`):** Online bounded L2-regularized perceptron/delta rule (`LR = 0.15`, weights clamped to `[0.2, 6.0]`) over `[survival, structural, maintenance, discretionary, timeAnchor, deferral]` plus a term-to-tier/signal bias table. Updates on explicit tier overrides or `Urgent`/`Important` toggles, keeping isolated signal words neutral and prompting clarification for bare 1–2 word inputs.

### 4. Unified Shell, File Upload, Visual Export & Interactive Guide
- **Single-Column View Switch:** Header `.vt` switch (`Queue | Notes`, synced via `#queue` / `#notes` URL hash) pairs with Queue's `3 | 5` toggle and Notes' **Categories** panel.
- **Bidirectional Handoff:** `→ Queue` on previewed notes, saved notes, and individual bullet lines spawns scored tasks linked via `sourceNoteId` (**Source note** jump pill); `→ Notes` inside task menus and completed rows routes tasks straight into Note Sorter preview.
- **Upload Files as Notes:** Click **Upload file** or drag and drop `.txt`, `.md`, `.json`, `.jsonl`, `.csv`, `.tsv`, `.log`, `.yaml`, `.xml`, or `.html` files directly into Note Sorter preview.
- **Structured Data Downloads & Restore:** **Download HTML** exports a complete, self-contained visual snapshot of all active/completed tasks, categorized notes, keywords, and original dumps; **Download JSON** exports a lossless `bndr-unified` backup. **Restore…** accepts pasted JSON or uploaded `.json` files across `bndr-unified`, `bndr-note-sorter`, `note-sorter`, and `bndr-focus-queue` formats.
- **Studio Pomodoro Timer:** Slim horizontal focus bar above the Queue with 25-minute Focus / 5-minute Break modes, etched micro-tick progress ruler, 5-bar stepped acoustic volume control, soft synthesized Web Audio harmonic chime, and a live header countdown pill when working in Notes.
- **Interactive 3D Guide & Contact:** Click **Guide** in the footer for an 8-step spotlight walkthrough across both views (with keyboard navigation and **Skip**). **Contact developer** opens a direct email to `bndrlabs@gmail.com`.
- **Settings Modal:** Theme mode (`Light (Papyrus)`, `Dark`, `System`), accent palette (`Sage`, `Plum`, `Rose`, `Slate`), quick data export actions (`Download HTML`, `Download JSON`, `Copy JSON` with inline fallback), and walkthrough replay.
- **Mobile-First PWA Ergonomics:** WCAG-compliant zoomable viewport with `touch-action: manipulation`, safe-area insets, `16px` touch input floor, and `44px` coarse-pointer tap targets.

## Hosting on GitHub Pages

1. Place `index.html`, `manifest.webmanifest`, `sw.js`, and `README.md` in the repository root.
2. Open **Settings → Pages → Build and deployment → Source: Deploy from a branch** (`main`, `/ (root)`).
3. Visit the published HTTPS URL and select **Install** or **Add to Home Screen**.

# User Study Personas: Group 1 (Applied & Enterprise Scientists)

# G1-1 — Experienced Clinical Bioinformatician

> Provenance: the coordinator wrote this report from direct code inspection, because the independent agent hit its quota. Every finding below was checked in the source. The scores are coordinator estimates.

*Profile: Clinical data, Galaxy, biological databases, RStudio, MATLAB/Octave.*

## 1. Scores (1.0–5.0)
| ux | learnability | reliability | feature_fit |
|---|---|---|---|
| 3.6 | 3.8 | 3.4 | 3.5 |

## 2. Bugs & errors
1. **Galaxy API key load failures are silently swallowed.** In `src/bridges/galaxy_client.vala:209-218`, `load_api_key_async` catches `GLib.Error` with only the comment *"Secret service may be absent"*. No log, toast, or panel state change follows. If the keyring is locked or unavailable, the user sees an authenticated-looking panel, and the next API call fails with a confusing error.
2. **Bridge resolvers reject gene symbols and lowercase IDs**, as also found by the independent G2-3 agent. The causes are `src/bridges/yavanna/BioEntityPopover.vala:271-280, 356-361` and `src/bridges/taniquetil/AlphaFoldBridgePopover.vala:281-292`. Clinical bioinformaticians routinely type `TP53`, `brca1`, or `ensg…`.
3. **The bridges generate invalid Quarto Python chunk headers** (`{python yavanna-…}`) at `BioEntityPopover.vala:457` and `AlphaFoldBridgePopover.vala:392`. This breaks `quarto render` on Jupyter-engine documents.

## 3. UX friction
- **No MATLAB/Octave engine at all.** `grep -i "octave\|matlab"` over `src/` returns no matches. `.m` scripts and ```` ```{octave} ```` chunks cannot be run. This persona's legacy signal-processing and statistics scripts have no home.
- **Galaxy, Yavanna, Taniquetil, and Elbereth sit in nested header-bar popovers** (`src/Window.vala:286-395`). They are not dockable panels, so a database lookup cannot stay open next to the analysis.
- **No CSV/TSV import preview.** Clinical extracts open as raw text (`src/ui/PersistentPanelRegistry.vala:1004-1006`).

## 4. Missing features
- **`[PLUGIN]` Octave/MATLAB execution engine** (`octave-cli` via `PlatformUtils.resolve_runtime`). Only part of the user base needs it, and it fits the existing `PluginManager` well.
- **`[CORE]` CSV/TSV import wizard into `DataGridViewer`.** Data intake is basic functionality for every analysis persona.
- **`[CORE]` Gene-symbol resolution and case normalisation** in the bio-entity bridges.
- **`[PLUGIN]` Clinical database connectors** (REDCap, OMOP/SQL, cBioPortal). These are specialised and institution-specific.

## 5. Worked well
- The Galaxy bridge with keyring-stored credentials and generated workflow chunks (`src/bridges/galaxy_chunk_generator.vala`).
- The Elbereth clinical biostatistics templates and power curves.
- The provenance attestation (SHA-256 manifests) gives a GxP-style audit trail for clinical reports.


---

# G1-2 — MD in Clinical Research (Non-Technical Reviewer)

> Provenance: the coordinator wrote this report from direct code inspection, because the independent agent hit its quota. Every finding below was checked in the source. The scores are coordinator estimates.

*Profile: Genetics and disease clinician with limited technical background. Reviews notebooks and reports prepared by her assistants.*

## 1. Scores (1.0–5.0)
| ux | learnability | reliability | feature_fit |
|---|---|---|---|
| 2.6 | 2.4 | 3.2 | 2.8 |

## 2. Bugs & errors
1. **🔴 Results saved in assistants' Jupyter notebooks are never shown.** `src/core/notebook_serializer.vala` never reads the `outputs` array of `.ipynb` cells. The only reference to `outputs` is at line 530, and that is on the *write* path. When the MD opens an assistant's executed notebook, she sees code with **no tables, plots, or printed results**. She would have to re-run code she does not understand, possibly without the required data or packages. For a reviewer this is a workflow blocker.
2. **🔴 Saving a notebook wipes its outputs.** `notebook_serializer.vala:530-532` always writes `"outputs": []`. Pressing Ctrl+S on a colleague's notebook silently deletes every result stored in it. This is data loss.
3. **The "System Libraries (Non-Portable)" modal appears on every export** (`src/Window.vala:1337-1352`), as also found by the independent G2-1 agent. Its technical wording means nothing to a clinician.

## 3. UX friction
- **There is no read-only, review, or annotation mode.** `grep -i "read_only\|review\|annotation"` returns only one unrelated comment. A reviewer can accidentally edit or execute the assistant's code, and she has no way to leave margin comments.
- **The first screen is overwhelming.** It shows 3 toolbar tiers, a 4-quadrant dock with more than 13 tabs, and Tolkien-named tools (as G2-2 also reported). Nothing offers a simple "just read this report" layout.
- Rendered HTML/PDF previews are good, but she has to know that she should switch to the preview pane or the Publish ribbon.

## 4. Missing features
- **`[CORE]` Display stored `.ipynb` outputs (text, tables, images) and keep them on save.** Every Jupyter user depends on this.
- **`[CORE]` Read-only "Review mode"**: a single toggle that locks editing, hides the console and environment, and shows the rendered preview full-width.
- **`[PLUGIN]` Review comments and annotations** stored as a sidecar file and exportable as a review report.
- **`[CORE]` A plain-language export flow**: one "Share as PDF/Word" button with no technical modals.

## 5. Worked well
- Native WebKit preview of HTML, Markdown, and Quarto, with offline math rendering.
- Export to PDF, ODT (opens in Word/LibreOffice), and RTF, with offline fallbacks.
- Crash recovery restores unsaved work on the next launch (`src/Window.vala:711`).


---

# G1-3 — Linux & RStudio Pro (Statistics / Finance)

> Provenance: the coordinator wrote this report from direct code inspection, because the independent agent hit its quota. Every finding below was checked in the source. The scores are coordinator estimates.

*Profile: Expert, keyboard-driven RStudio user. Works on statistical modelling, time series, renv, and RMarkdown/Quarto.*

## 1. Scores (1.0–5.0)
| ux | learnability | reliability | feature_fit |
|---|---|---|---|
| 3.5 | 4.0 | 3.6 | 3.7 |

## 2. Bugs & errors
1. **Shortcut collisions with RStudio muscle memory** (`src/Application.vala:132-159`):
   - `Ctrl+Shift+M` is bound to `app.insert_image` (line 143). In RStudio this key inserts the pipe (`|>` / `%>%`), and an R pro presses it hundreds of times a day.
   - `Ctrl+Alt+I` is bound to `app.insert_image` (line 143). In RStudio it means **Insert Code Chunk**.
   - `Ctrl+N` opens the *New Project* modal (line 132). In RStudio it creates a new untitled script.
2. **Toggle comment is missing** (`Ctrl+Shift+C`). `grep "toggle_comment"` returns no matches.
3. **The citations panel overwrites the whole buffer** (`src/ui/PersistentPanelRegistry.vala:174`), as also found by the independent G2-1 agent. The undo history is lost.

## 3. UX friction
- RStudio's core keys **do** work: `Ctrl+Enter` runs the current line, `Ctrl+Shift+Enter` runs the chunk, `Ctrl+Alt+R` runs all, `Ctrl+Alt+P` runs chunks above, `Ctrl+Shift+F10` restarts, `Ctrl+L` clears the console, and `Ctrl+Shift+K` renders. That is why learnability scores high. But the three collisions above break flow constantly.
- There are no pane-focus shortcuts (`Ctrl+1` editor, `Ctrl+2` console) and no `Alt+-` for the `<-` assignment operator.
- R execution was rebuilt in this cycle (`R --slave` driver with `withVisible`). It now handles auto-printed ggplots and incomplete expressions correctly. That raises reliability.

## 4. Missing features
- **`[CORE]` RStudio keymap compatibility**: `Ctrl+Shift+M` → pipe, `Ctrl+Alt+I` → insert chunk, `Ctrl+N` → new script, `Ctrl+Shift+C` → toggle comment, `Alt+-` → `<-`.
- **`[CORE]` A selectable keymap preset** (RStudio / Jupyter / VS Code) in Preferences.
- **`[PLUGIN]` Time-series and econometrics templates** (forecast, tsibble, quantmod). These suit a specialised audience.

## 5. Worked well
- A faithful RStudio 4-pane layout with Environment, `View(df)` DataGridViewer, plots, and `?help`.
- Mallorn/renv sandboxed projects and snapshot/restore.
- The Packages ribbon for CRAN install and management.


---

# G1-4 — Senior, Change-Reluctant Colab & Jupyter Veteran

> Provenance: the coordinator wrote this report from direct code inspection, because the independent agent hit its quota. Every finding below was checked in the source. The scores are coordinator estimates.

*Profile: Has always used Colab and Jupyter. Python expert working in genetics and molecular biology. Reluctant to learn new tools.*

## 1. Scores (1.0–5.0)
| ux | learnability | reliability | feature_fit |
|---|---|---|---|
| 3.0 | 2.9 | 2.8 | 3.2 |

## 2. Bugs & errors
1. **🔴 Saving `.ipynb` deletes every cell output** (`src/core/notebook_serializer.vala:530-532` always writes an empty `outputs` array). A notebook carefully executed in Colab loses all its figures and results after one save in Imladris. For this persona that is a trust-breaking incident.
2. **🔴 Stored outputs are never displayed when a notebook is opened.** `outputs` is never parsed on load, so opening any existing notebook shows code only.
3. The Python REPL used to hang because of a `SyntaxError` in the `python3 -i` driver. That was **fixed in this cycle** (single-line base64 driver, verified on Python 3.14.10).

## 3. UX friction
- **The notebook is shown as a single Markdown text buffer**, not as cells. There are no cell borders, no `+ Code` / `+ Text` buttons, and no per-cell run button or execution counter. Everything a Colab user relies on to find their way around is missing.
- `Shift+Enter` does run the cell and move to the next one (`src/DocumentPage.vala:437-444`), but only when the cursor is inside a fenced chunk. Outside a chunk it just inserts a newline. That is inconsistent with Jupyter.
- Jupyter command-mode keys (`A`/`B` insert a cell, `DD` deletes it, `M`/`Y` switch type) are missing.

## 4. Missing features
- **`[CORE]` Load, show, and preserve `.ipynb` outputs** (stream, `execute_result`, `display_data` with PNG, `text/html` tables).
- **`[CORE]` A "Notebook view" for `.ipynb`**: cell cards with run buttons, execution counts, and add-cell controls, built on top of the existing chunk parser.
- **`[CORE]` Jupyter keymap preset** (command-mode `A`/`B`/`DD`/`M`/`Y`).
- **`[PLUGIN]` Colab/Drive import and `!pip` magic shim.** It is a migration aid and not needed by everyone.

## 5. Worked well
- `.ipynb` opens natively without a Jupyter server, and code round-trips as valid JSON.
- Python state persists between cells, and matplotlib figures appear in the Plots pane.
- One-click toolchain setup installs Python and Jupyter without any terminal work.


---

# G1-5 — Senior Computational Biologist & Enterprise Biostatistician

> Provenance: the coordinator wrote this report from direct code inspection, because the independent agent hit its quota. Every finding below was checked in the source. The scores are coordinator estimates.

*Profile: Works at a large company and uses VS Code. Writes custom scripts and produces audited reports for business, hospitals, and clients.*

## 1. Scores (1.0–5.0)
| ux | learnability | reliability | feature_fit |
|---|---|---|---|
| 3.4 | 3.9 | 3.5 | 3.6 |

## 2. Bugs & errors
1. **Mermaid diagrams are not rendered in the live preview.** `src/adapters/DocumentAdapter.vala` and `src/DocumentPage.vala` contain no Mermaid handling (`grep -i mermaid` returns no matches), and no `mermaid.js` is bundled. Architecture and process diagrams in client reports show up as raw code until a full Quarto render.
2. **There are two export paths with different behaviour.** The header `Render` button uses QuartoExportEngine; the `Publish` ribbon uses ExportService and opens Save-As first (`src/Window.vala:230-255` vs `2040-2050`, as also found by G2-1). Output location and behaviour differ depending on which one is clicked, which is a reproducibility risk.
3. **A non-portable warning modal appears on every export** (`src/Window.vala:1337-1352`). It blocks scripted and batch-style workflows.

## 3. UX friction
- **There is no Git integration.** `grep '"git"'` over `src/` returns no matches. There is no diff, stage, commit, or branch indicator. A VS Code user expects version control to be built in, especially for audited client deliverables.
- The command palette exists (`Ctrl+Shift+P` / `Ctrl+K`, `src/ui/CommandPaletteDialog.vala`), which is good, but it lists actions only. There is no fuzzy file open (`Ctrl+P`).
- There is no headless or CLI render mode (`imladris --render report.qmd --to pdf`) for CI pipelines.

## 4. Missing features
- **`[CORE]` Offline Mermaid rendering in the WebKit preview** (bundled `mermaid.min.js` in GResource).
- **`[CORE]` One unified export pipeline**, plus a per-project "don't ask again" option for the portability warning.
- **`[PLUGIN]` Git panel** (status, diff, commit, branch). It is valuable, but many users already use external Git tools.
- **`[PLUGIN]` Corporate report templates and branding** (logo, colour theme, disclaimer footer, CSS/LaTeX class packs).
- **`[CORE]` Headless CLI render** (`--render`), which makes CI and automation possible.

## 5. Worked well
- `ProvenanceAttestationService` writes SHA-256 manifests of sources, environments, and lockfiles, giving a strong audit story for regulated clients.
- The MCP server makes the editor scriptable and controllable by AI agents.
- HTML+CSS+LaTeX authoring and native PDF/ODT/RTF export with offline fallbacks.


---

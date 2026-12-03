# Changelog

**English** | [Русский](CHANGELOG.ru.md)

## Unreleased

- Owner-authored changes can reach main without a PR after CI on the exact commit; outside contributions still require owner review.

- Documented using the Siemens SCL fork alongside the project explorer, with language-mode selection and compatibility requirements.

- Added English/Russian contribution guides, README links, CODEOWNERS and a pull-request template. Repository changes use PRs with owner review and CI; the owner can merge their own PR after CI without needing a second account.

## 0.1.5 – 2026-11-25

- Added an extension-card icon, rasterized at 256×256 from the existing step7.svg. The sidebar keeps the original SVG icon.
- Reworked the repository landing page with concise EN/RU introductions, release/license/platform badges, quick links and a real demonstration screenshot. Updated GitHub About with a short description, search topics and a quick-start documentation link.

- Refined the extension category to Programming Languages and added Siemens, STEP 7, SCL, AWL/STL, PLC, project-explorer and AI-workflow search keywords. Repository, homepage, issues and MIT license metadata are retained; no new prominent README link section is added.
- Clarified why the editable project view exists: work with code and references in VS Code, and use AI agents for study, review, creation and refinement. Updated both README introductions and replaced their em dashes with en dashes.
- Renamed the displayed product to Step7ProjectExplorer in the README files, extension settings, explorer, diagnostics and generated agent guide. Highlighted VS Code and AI workflows in both introductions and mentioned Remote SSH; the Russian text is the reference for the English version.

## 0.1.4 — 2026-11-24

- Fixed archive verification for VSCE's standard LICENSE.txt filename while preserving checks for modified or missing license text.
- Local VSIX packaging now runs the technical license audit without requiring completion of the separate distribution review. Original code remains MIT; dependency licenses, notices and open findings are retained. Tag automation prepares drafts for review and does not publish them.
- Reworked both README openings around the editable view of an original STEP 7 project, a quick start with explicit view-folder placement, and a feature overview. Kept the Step 7 Project Explorer name in English across interface languages.
- Fixed Windows PowerShell child environments inherited through Node from PowerShell 7, preventing legacy module-autoload failures in the native bridge and test harnesses.

- Added English-default and Russian README/changelog files with language links. Agent instructions remain a single English AGENTS.md to avoid conflicting copies.
- Made the agent usage guide, translation guide and generated project AGENTS.md English by default, retaining Russian guide companions. Automatic selection includes saved personal translations, falls back to English for unsupported locales, and preserves explicit choices.
- Added version-tag and draft-release automation with Windows build/test checks, VSIX verification and SHA-256 checksums. Release packaging remains subject to the Toolbox licensing review.
- Added MIT and third-party license links and a trademark/independence disclaimer at the end of README. Product names identify compatibility.
- Moved translation sources to `language/interface_en_us.json` and `interface_ru_ru.json`. Bundled languages are discovered during builds; `package.nls*.json` is generated from those sources.
- Added interface language selection and personal translation import without rebuilding. Missing translations fall back to English. User translations live outside the installation directory; invalid JSON and placeholders are rejected.
- Fixed settings dropdown labels while preserving their stored technical values.
- Routed VSIX output to `releases/` and updated package/upgrade verification paths.
- Attributed original MIT code to Cody / Svyatogor3757; added AUTHORS.md, licensing guidance and dependency attribution.
- Preserved complete upstream license/notice files and a separate development-tool collection. Added NuGet/npm inventory and DLL/legal-file hashes; development-only notices are excluded from VSIX.
- Disabled Git text normalization for third-party legal files to preserve original CRLF/BOM bytes and checksums.
- Pinned Toolbox 4.4.10 source as a submodule. Documented per-component MIT/LGPL/Library GPL/CPOL notices and nuances. Identified the original Brian Duke DBF code as CPOL 1.02 from archived primary sources and preserved the license. Compatibility and corresponding-source distribution remain open review items; creating a local VSIX does not resolve them.

## 0.1.3 — 2026-11-24

- Native-project and project-view links now open VS Code Explorer. The most specific existing containing workspace root is reused, or the required folder is added without replacing other roots.
- Folder navigation waits for VS Code confirmation. Pending navigation can survive an Extension Host restart from an empty or single-folder window. Cancelled or removed folders are not reopened automatically.
- Fixed active-view selection after adding a folder. Missing locations report an error instead of revealing an unrelated root.
- Removing the last workspace folder containing a view closes its project connection. Closed projects are not retained outside the workspace. Windows Explorer remains an explicit context action.

## 0.1.2 — 2026-11-23

- Removed the permanent “Save files → Check changes…” banner above the tree.
- Added Show Project Controls to the command palette and tree toolbar, revealing controls without resetting other VS Code panels.
- Explicitly localized both view titles and verified startup with a profile previously used by 0.1.0.
- Clarified Reload Window after a VSIX update; project Refresh does not reload registered extension views.

## 0.1.1 — 2026-11-23

- Removed the Step7Project command prefix and added English/Russian localization following VS Code's display language.
- Introduced separate Project Controls and Project views with all five primary actions available as rows.
- Displayed the active native project and view with full-path tooltips, navigation and path-copy actions. Multiple projects support explicit selection and switching by the active editor.
- Automatically discover workspace views using step7project.json. Open accepts a native project or a view manifest; known mappings are stored only in extension user state.
- New views prefer relative native-project paths where possible. Added relative/absolute path settings and CLI configuration while preserving existing absolute references. Generated launchers are rebound without overwriting custom scripts.
- Simplified new Symbols filenames to Symbols.csv/ASC. Legacy names can be migrated by reselecting their format after closing editors, preserving pending changes and refusing existing destinations.
- Strengthened source-name checks: 24-character limit, Windows names/characters and program-local duplicates. Source renaming preserves block numbers and code references. Fixed DB creation after cancelling its type selection.

## 0.1.0 — 2026-11-21

- Added the Step7Project sidebar for CPU programs, Sources, Blocks and Symbols.
- Added UTF-8 project-view files, agent-friendly paths, CLI and AGENTS.md instructions.
- Added OB/FC/FB/DB/UDT source creation, compilation, source renaming and explicit deletion.
- Added CSV/ASC and a Symbols table editor, including VAT references without a data type.
- Added backup schedules, restore-to-new-folder, staging, conflicts and recovery barriers.
- Added the x86 STEP 7 Classic backend and interactive-desktop bridge for Windows Remote SSH.
- Added per-project English/German AWL mnemonics.
- Protected symbol tables with additional native attributes through read-only access to avoid data loss.

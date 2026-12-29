# Internal Detailed Changelog: Very Dark Black Home Assistant Theme

All changes to this project will be documented in this file. This is the detailed changelog, to include non user facing changes and intra-release changes.

> [!IMPORTANT]
>
> ## Authoring Rules for AI Agents & Maintainers (`changelog_format.md`)
>
> 1. **Header Titles (`CF-101`)**: Must be direct, technical noun phrases in the format `Subsystem: Action and Outcome`.
>    - **Banned**: Narrative riddles, poetic titles, full sentences, or literary abstractions ("Establishment", "Overhaul", "A Dead Field", "Advent").
> 2. **Bullet Points (`CF-202`)**: Lead with bold outcome/verdict first (`- **[Subject/Verdict]**: [concrete technical explanation]`).
>    - **Banned**: Conversational storytelling, journey narration ("We noticed...", "After looking into..."), or burying the fix at the end.
> 3. **Voice & Register**: Direct, objective systems engineering prose (US spelling).
> 4. **Granular Bumps Invariance**: Dependency updates must use individual bullets (`- **Validate Bump**: Update <pkg> from <v1> to <v2>`). Never collapse or summarize multiple bumps into one prose sentence.
> 5. **Standard Headings Only (`CF-201`)**: Open with `### Summary`, then use only: Added, Changed, Fixed, Removed, Security, Deprecated, Bumps, Tests, Verified, Notes, Documentation, Deferred, Declined, Known, Records. Never invent synonyms.
> 6. **Problem-First Summary (`CF-203`)**: The `### Summary` opens with what was wrong or missing and why the change was made, then what changed. A bump-only entry or a release entry (`Release:` or `Release -` in its title) is excepted.

---

- [Internal Detailed Changelog: Very Dark Black Home Assistant Theme](#internal-detailed-changelog-very-dark-black-home-assistant-theme)
  - [\[1.4.4-dev3\] - 2026-12-29 - Agent Instructions: Steps After a Modification Point to the Shared Conventions](#144-dev3---2026-12-29---agent-instructions-steps-after-a-modification-point-to-the-shared-conventions)
  - [\[1.4.4-dev2\] - 2026-12-29 - Tooling \& Changelogs: Schema Timestamp, Pylint Bump, Codespell Ignore, Pre-Commit Task Fix, and Lineage Tags](#144-dev2---2026-12-29---tooling--changelogs-schema-timestamp-pylint-bump-codespell-ignore-pre-commit-task-fix-and-lineage-tags)
  - [\[1.4.4-dev1\] - 2026-12-28 - Agent Instructions: Version Table Moved to the Compatibility Ledger](#144-dev1---2026-12-28---agent-instructions-version-table-moved-to-the-compatibility-ledger)
  - [\[1.4.3\] - 2026-12-28 - Release: Contrast Fixes, Surface Outlines, and Refreshed README](#143---2026-12-28---release-contrast-fixes-surface-outlines-and-refreshed-readme)
  - [\[1.4.3-dev22\] - 2026-12-28 - Release Preparation: Theme File Header, CI Pin and Documentation](#143-dev22---2026-12-28---release-preparation-theme-file-header-ci-pin-and-documentation)
  - [\[1.4.3-dev21\] - 2026-12-27 - README: Shorter Installation Steps and Review Corrections](#143-dev21---2026-12-27---readme-shorter-installation-steps-and-review-corrections)
  - [\[1.4.3-dev20\] - 2026-12-27 - Screenshots: Social Preview Created by the Script](#143-dev20---2026-12-27---screenshots-social-preview-created-by-the-script)
  - [\[1.4.3-dev19\] - 2026-12-27 - Devcontainer: Showcase Dashboard and Wider Test Coverage](#143-dev19---2026-12-27---devcontainer-showcase-dashboard-and-wider-test-coverage)
  - [\[1.4.3-dev18\] - 2026-12-26 - Changelog: Seven Version Bumps Recorded](#143-dev18---2026-12-26---changelog-seven-version-bumps-recorded)
  - [\[1.4.3-dev17\] - 2026-12-25 - Theme Rule: Category B Tokens Added Only When the Main Color Is Wrong](#143-dev17---2026-12-25---theme-rule-category-b-tokens-added-only-when-the-main-color-is-wrong)
  - [\[1.4.3-dev16\] - 2026-12-24 - Theme Colors: Readable Selected Rows and Unlocked Lock Icon](#143-dev16---2026-12-24---theme-colors-readable-selected-rows-and-unlocked-lock-icon)
  - [\[1.4.3-dev15\] - 2026-12-24 - Theme Colors: Readable Assist Chat on Black with Silver](#143-dev15---2026-12-24---theme-colors-readable-assist-chat-on-black-with-silver)
  - [\[1.4.3-dev14\] - 2026-12-24 - Card Styling and README: Dead button-card Selector Removed, Install Steps Hidden on the Marketplace Page](#143-dev14---2026-12-24---card-styling-and-readme-dead-button-card-selector-removed-install-steps-hidden-on-the-marketplace-page)
  - [\[1.4.3-dev13\] - 2026-12-23 - Theme Tokens and Release Workflow: Surface Outlines, Gray Input Edges, 2027.1 Colors and No Release Asset](#143-dev13---2026-12-23---theme-tokens-and-release-workflow-surface-outlines-gray-input-edges-20271-colors-and-no-release-asset)
  - [\[1.4.3-dev12\] - 2026-12-23 - Theme Colors: Black with White Main Color and Readable Text on Light Accents](#143-dev12---2026-12-23---theme-colors-black-with-white-main-color-and-readable-text-on-light-accents)
  - [\[1.4.3-dev11\] - 2026-12-23 - Release Workflow: Theme YAML Attached to Each Release](#143-dev11---2026-12-23---release-workflow-theme-yaml-attached-to-each-release)
  - [\[1.4.3-dev10\] - 2026-12-23 - Black with White Reference: Limits, Rejected Fixes and Change Rules](#143-dev10---2026-12-23---black-with-white-reference-limits-rejected-fixes-and-change-rules)
  - [\[1.4.3-dev9\] - 2026-12-22 - Test Dashboard, Tooling \& Docs: View 6 Verification, Token Tasks, Bumps, and README Star Callout](#143-dev9---2026-12-22---test-dashboard-tooling--docs-view-6-verification-token-tasks-bumps-and-readme-star-callout)
  - [\[1.4.3-dev8\] - 2026-12-19 - Test Dashboard \& Devcontainer Setup: Area/Calendar Cards, Marketplace Parity, and Resource Cleanup](#143-dev8---2026-12-19---test-dashboard--devcontainer-setup-areacalendar-cards-marketplace-parity-and-resource-cleanup)
  - [\[1.4.3-dev7\] - 2026-12-18 - Review and Triage Process: Maintenance Session Reference Document](#143-dev7---2026-12-18---review-and-triage-process-maintenance-session-reference-document)
  - [\[1.4.3-dev6\] - 2026-12-18 - Reference Sources \& Docs: HA LCARS Added to Theme Review Tracker and DEVELOPMENT.md Synced](#143-dev6---2026-12-18---reference-sources--docs-ha-lcars-added-to-theme-review-tracker-and-developmentmd-synced)
  - [\[1.4.3-dev5\] - 2026-12-18 - Test Fixtures \& Dashboard: Energy Sensors, Price Helpers, and Expanded Card Coverage](#143-dev5---2026-12-18---test-fixtures--dashboard-energy-sensors-price-helpers-and-expanded-card-coverage)
  - [\[1.4.3-dev4\] - 2026-12-18 - Test Dashboard \& Devcontainer Validation: View 6 Custom Cards, Synced Theme Checks, and Follow-Up Task](#143-dev4---2026-12-18---test-dashboard--devcontainer-validation-view-6-custom-cards-synced-theme-checks-and-follow-up-task)
  - [\[1.4.3-dev3\] - 2026-12-16 - Test Fixture \& Devcontainer Tooling: Weather Template Keys, Config Cleanup, and Ruff Skip Stubs](#143-dev3---2026-12-16---test-fixture--devcontainer-tooling-weather-template-keys-config-cleanup-and-ruff-skip-stubs)
  - [\[1.4.3-dev2\] - 2026-12-16 - Compatibility, Docs \& Tooling: HA 2026.12 Audit, README Updates, and Shared Validation Sync](#143-dev2---2026-12-16---compatibility-docs--tooling-ha-202612-audit-readme-updates-and-shared-validation-sync)
  - [\[1.4.3-dev1\] - 2026-11-14 - Docs \& Changelogs: Line Citations, Orange Override Note, and Screenshot Scope Aligned](#143-dev1---2026-11-14---docs--changelogs-line-citations-orange-override-note-and-screenshot-scope-aligned)
  - [\[1.4.2\] - 2026-11-14 - Release: Unknown Picker Contrast Fix and Marketplace Docs](#142---2026-11-14---release-unknown-picker-contrast-fix-and-marketplace-docs)
  - [\[1.4.2-dev12\] - 2026-11-14 - Docs, Screenshots \& Test Fixture: README Fixes, Profile Picker Screenshots, and Broken-State Checker](#142-dev12---2026-11-14---docs-screenshots--test-fixture-readme-fixes-profile-picker-screenshots-and-broken-state-checker)
  - [\[1.4.2-dev11\] - 2026-11-14 - Theme \& Test Dashboard: Quiet Status Fills and Broken View Added](#142-dev11---2026-11-14---theme--test-dashboard-quiet-status-fills-and-broken-view-added)
  - [\[1.4.2-dev10\] - 2026-11-14 - Docs \& Changelog: Marketplace Migration and Format Alignment](#142-dev10---2026-11-14---docs--changelog-marketplace-migration-and-format-alignment)
  - [\[1.4.2-dev9\] - 2026-11-13 - Docs \& Notes: Capabilities Dossier Added and .notes Reorganized](#142-dev9---2026-11-13---docs--notes-capabilities-dossier-added-and-notes-reorganized)
  - [\[1.4.2-dev8\] - 2026-11-13 - Tooling \& Docs: Shared CI, Validation Suite Tasks, and Schemas Synced](#142-dev8---2026-11-13---tooling--docs-shared-ci-validation-suite-tasks-and-schemas-synced)
  - [\[1.4.2-dev7\] - 2026-11-02 - Docs: Home Assistant Compatibility Dossier Added](#142-dev7---2026-11-02---docs-home-assistant-compatibility-dossier-added)
  - [\[1.4.2-dev6\] - 2026-09-23 - AGENTS.md: Junction Links Converted to Inline Code](#142-dev6---2026-09-23---agentsmd-junction-links-converted-to-inline-code)
  - [\[1.4.2-dev5\] - 2026-08-14 - Tooling \& Docs: Zizmor and JSONSchema Bumps; AGENTS.md Linting Note; CHANGELOG Tone](#142-dev5---2026-08-14---tooling--docs-zizmor-and-jsonschema-bumps-agentsmd-linting-note-changelog-tone)
  - [\[1.4.2-dev4\] - 2026-08-07 - Test Dashboard: HA 2026.8 color: state Migration](#142-dev4---2026-08-07---test-dashboard-ha-20268-color-state-migration)
  - [\[1.4.2-dev3\] - 2026-08-07 - Compatibility: HA 2026.8 Frontend Blog Review Recorded](#142-dev3---2026-08-07---compatibility-ha-20268-frontend-blog-review-recorded)
  - [\[1.4.2-dev2\] - 2026-08-07 - Tooling \& Docs: Shared CI v2.0.10 Bump; US Spelling and Git-Safety Clarifications](#142-dev2---2026-08-07---tooling--docs-shared-ci-v2010-bump-us-spelling-and-git-safety-clarifications)
  - [\[1.4.2-dev1\] - 2026-08-03 - Documentation: Minor README and AGENTS.md Updates](#142-dev1---2026-08-03---documentation-minor-readme-and-agentsmd-updates)
  - [\[1.4.1\] - 2026-08-02 - Visible Controls on the No-Accent Theme](#141---2026-08-02---visible-controls-on-the-no-accent-theme)
  - [\[1.4.1-dev9\] - 2026-08-02 - Theme Review Process; YAML Quoting Rule; Token Documentation](#141-dev9---2026-08-02---theme-review-process-yaml-quoting-rule-token-documentation)
  - [\[1.4.1-dev8\] - 2026-08-02 - Primary Color Scale \& Control Fallbacks; Subtitle Accent Docs](#141-dev8---2026-08-02---primary-color-scale--control-fallbacks-subtitle-accent-docs)
  - [\[1.4.1-dev7\] - 2026-08-02 - Shared CI Bump to v2.0.9](#141-dev7---2026-08-02---shared-ci-bump-to-v209)
  - [\[1.4.1-dev6\] - 2026-08-02 - README Documentation Accuracy; Changelog ToC Added](#141-dev6---2026-08-02---readme-documentation-accuracy-changelog-toc-added)
  - [\[1.4.1-dev5\] - 2026-07-26 - Ruff Bump 0.15.21 → 0.15.22](#141-dev5---2026-07-26---ruff-bump-01521--01522)
  - [\[1.4.1-dev4\] - 2026-07-26 - README Logo and Collapsible Sections; AGENTS Synced](#141-dev4---2026-07-26---readme-logo-and-collapsible-sections-agents-synced)
  - [\[1.4.1-dev3\] - 2026-07-12 - Codespell Alignment Across Docs](#141-dev3---2026-07-12---codespell-alignment-across-docs)
  - [\[1.4.1-dev2\] - 2026-07-12 - PHACC Bump; Codespell Alignment](#141-dev2---2026-07-12---phacc-bump-codespell-alignment)
  - [\[1.4.1-dev1\] - 2026-07-06 - Shared CI v2.0.6; Ruff and IQS Checks Extended](#141-dev1---2026-07-06---shared-ci-v206-ruff-and-iqs-checks-extended)
  - [\[1.4.0\] - 2026-07-04 - Release - Eleven Theme Variants; Violet and Pink Renamed](#140---2026-07-04---release---eleven-theme-variants-violet-and-pink-renamed)
  - [\[1.4.0-dev9\] - 2026-07-04 - Neutral Ramp: Single-Source Neutral Tokens](#140-dev9---2026-07-04---neutral-ramp-single-source-neutral-tokens)
  - [\[1.4.0-dev8\] - 2026-07-04 - Optional Accent Emphasis, Section 4b](#140-dev8---2026-07-04---optional-accent-emphasis-section-4b)
  - [\[1.4.0-dev7\] - 2026-07-04 - Four Tokens Adopted From ha-lcars; Lock State Colors](#140-dev7---2026-07-04---four-tokens-adopted-from-ha-lcars-lock-state-colors)
  - [\[1.4.0-dev6\] - 2026-07-04 - README Aligned With the Integration Projects](#140-dev6---2026-07-04---readme-aligned-with-the-integration-projects)
  - [\[1.4.0-dev5\] - 2026-07-04 - Ruff and PHACC Bumps](#140-dev5---2026-07-04---ruff-and-phacc-bumps)
  - [\[1.4.0-dev4\] - 2026-07-03 - Shared CI Bump v2.0.4 → v2.0.5](#140-dev4---2026-07-03---shared-ci-bump-v204--v205)
  - [\[1.4.0-dev3\] - 2026-06-27 - First Screenshot Batch for the Eleven Variants](#140-dev3---2026-06-27---first-screenshot-batch-for-the-eleven-variants)
  - [\[1.4.0-dev2\] - 2026-06-27 - YAML Lint Aligned With Home Assistant](#140-dev2---2026-06-27---yaml-lint-aligned-with-home-assistant)
  - [\[1.4.0-dev1\] - 2026-06-26 - Nine Themes to Eleven; Blue and Emerald Added](#140-dev1---2026-06-26---nine-themes-to-eleven-blue-and-emerald-added)
  - [\[1.3.8\] - 2026-06-25 - Release - Black with White Base Theme](#138---2026-06-25---release---black-with-white-base-theme)
  - [\[1.3.8-dev9\] - 2026-06-25 - Base Theme Consolidated and Renamed to Black with White](#138-dev9---2026-06-25---base-theme-consolidated-and-renamed-to-black-with-white)
  - [\[1.3.8-dev6\] - 2026-06-25 - Theme Test Dashboard and Mock Entities](#138-dev6---2026-06-25---theme-test-dashboard-and-mock-entities)
  - [\[1.3.8-dev3\] - 2026-06-25 - Invisible Controls Fixed on the Base Themes](#138-dev3---2026-06-25---invisible-controls-fixed-on-the-base-themes)
  - [\[1.3.8-dev2\] - 2026-06-25 - Theme Test Dashboard Created](#138-dev2---2026-06-25---theme-test-dashboard-created)
  - [\[1.3.8-dev1\] - 2026-06-25 - Code-Review Changes; Sections Renumbered](#138-dev1---2026-06-25---code-review-changes-sections-renumbered)
  - [\[1.3.7\] - 2026-06-24 - Release - HACS Listing; WCAG AA Contrast Fixes](#137---2026-06-24---release---hacs-listing-wcag-aa-contrast-fixes)
  - [\[1.3.7-dev10\] - 2026-06-24 - Danger and Warning Foreground Colors Fixed](#137-dev10---2026-06-24---danger-and-warning-foreground-colors-fixed)
  - [\[1.3.7-dev9\] - 2026-06-24 - RGB Primitive Tokens for `rgba()` Variants](#137-dev9---2026-06-24---rgb-primitive-tokens-for-rgba-variants)
  - [\[1.3.7-dev8\] - 2026-06-24 - Tooltip and Tag-Fill Contrast; Label Badges Darkened](#137-dev8---2026-06-24---tooltip-and-tag-fill-contrast-label-badges-darkened)
  - [\[1.3.7-dev7\] - 2026-06-24 - Shared CI v2.0.4; Ruff Bump](#137-dev7---2026-06-24---shared-ci-v204-ruff-bump)
  - [\[1.3.7-dev6\] - 2026-06-20 - README Updated for the HACS Listing](#137-dev6---2026-06-20---readme-updated-for-the-hacs-listing)
  - [\[1.3.7-dev4\] - 2026-06-18 - CI \& Validation: Dev-Workbench Migration, CodeQL Permissions, and Shared CI v2.0.3](#137-dev4---2026-06-18---ci--validation-dev-workbench-migration-codeql-permissions-and-shared-ci-v203)
  - [\[1.3.6\] - 2026-06-15 - CI Validation Test Release](#136---2026-06-15---ci-validation-test-release)
  - [\[1.3.6-dev5\] - 2026-06-15 - Shared CI and Local Validation Sync](#136-dev5---2026-06-15---shared-ci-and-local-validation-sync)
  - [\[1.3.6-dev4\] - 2026-06-15 - Prettier Config as JSON; AGENTS.md Added](#136-dev4---2026-06-15---prettier-config-as-json-agentsmd-added)
  - [\[1.3.6-dev3\] - 2026-06-11 - Validation Tooling Sync; Dependabot Added](#136-dev3---2026-06-11---validation-tooling-sync-dependabot-added)
  - [\[1.3.5\] - 2026-06-05 - HA 2026.6 Radio Tokens; README Use Cases](#135---2026-06-05---ha-20266-radio-tokens-readme-use-cases)
  - [\[1.3.5-dev4\] - 2026-06-05 - README Use Cases and Apply-Scope Sections](#135-dev4---2026-06-05---readme-use-cases-and-apply-scope-sections)
  - [\[1.3.5-dev3\] - 2026-06-05 - HA 2026.6 Web Awesome Radio Tokens](#135-dev3---2026-06-05---ha-20266-web-awesome-radio-tokens)
  - [\[1.3.5-dev2\] - 2026-06-04 - Devcontainer Aligned With Other Projects](#135-dev2---2026-06-04---devcontainer-aligned-with-other-projects)
  - [\[1.3.5-dev1\] - 2026-05-24 - README Use Cases and FAQ; CI Hardening](#135-dev1---2026-05-24---readme-use-cases-and-faq-ci-hardening)
  - [\[1.3.4\] - 2026-05-20 - HA 2026.5 Web Awesome Tokens](#134---2026-05-20---ha-20265-web-awesome-tokens)
  - [\[1.3.4-dev3\] - 2026-05-20 - HA 2026.5 Web Awesome and Shadow Tokens](#134-dev3---2026-05-20---ha-20265-web-awesome-and-shadow-tokens)
  - [\[1.3.4-dev2\] - 2026-05-08 - Devcontainer Folder Mapping and Prettier](#134-dev2---2026-05-08---devcontainer-folder-mapping-and-prettier)
  - [\[1.3.3\] - 2026-05-02 - M3 and Web Awesome Tokens; Energy and Graph Palettes](#133---2026-05-02---m3-and-web-awesome-tokens-energy-and-graph-palettes)
  - [\[1.3.3-dev13\] - 2026-05-01 - Black (Background Only) Renamed; Two Test Themes Removed](#133-dev13---2026-05-01---black-background-only-renamed-two-test-themes-removed)
  - [\[1.3.3-dev12\] - 2026-05-01 - Black More More Added; Black More Contrast Redesigned](#133-dev12---2026-05-01---black-more-more-added-black-more-contrast-redesigned)
  - [\[1.3.3-dev11\] - 2026-05-01 - Utility Themes Renamed; card-mod Names and Primary Scale Corrected](#133-dev11---2026-05-01---utility-themes-renamed-card-mod-names-and-primary-scale-corrected)
  - [\[1.3.3-dev9\] - 2026-05-01 - Black More Contrast Added; HA 2026.4 Element Expansion](#133-dev9---2026-05-01---black-more-contrast-added-ha-20264-element-expansion)
  - [\[1.3.2\] - 2026-04-03 - Drop-down Placeholder Color Fixed](#132---2026-04-03---drop-down-placeholder-color-fixed)
  - [\[1.3.1\] - 2026-04-01 - Purple, Indigo and Silver Variants](#131---2026-04-01---purple-indigo-and-silver-variants)
  - [\[1.2.2\] - 2026-03-30 - Initial GitHub Release](#122---2026-03-30---initial-github-release)
  - [\[1.2.1\] - 2026-01-16 - TEST Visibility Marker](#121---2026-01-16---test-visibility-marker)
  - [\[1.1.1\] - 2025-12-04 - Green, Red, Fuchsia and Orange Variants](#111---2025-12-04---green-red-fuchsia-and-orange-variants)
  - [\[1.0.1\] - 2025-11-18 - Initial Release, Cyan Accent](#101---2025-11-18---initial-release-cyan-accent)
  - [Document Audit Status](#document-audit-status)

---

## [1.4.4-dev3] - 2026-12-29 - Agent Instructions: Steps After a Modification Point to the Shared Conventions

### Summary

`AGENTS.md` repeated a scope table for the checks after a change, and the prompt behind that table is retired. The file now points to the steps in the shared conventions. No theme YAML changed.

### Documentation

- **Steps after a modification (`AGENTS.md`)**: Refers to "After any modification" in the shared conventions, §3 (`dev-workbench` v399). The matching change to `Pre-commit: Fix + Check All` is recorded in `[1.4.4-dev2]`.

## [1.4.4-dev2] - 2026-12-29 - Tooling & Changelogs: Schema Timestamp, Pylint Bump, Codespell Ignore, Pre-Commit Task Fix, and Lineage Tags

### Summary

Shared tooling refreshes from `dev-workbench` (`[v396]`), a synced `Pre-commit: Fix + Check All` task update, and four optional lineage tags added to `CHANGELOG.md` left five uncommitted files outside `[1.4.4-dev1]`. This entry records those updates; the theme YAML is unchanged.

### Changed

- **Schema timestamp (`.validate/schema_timestamp.txt`)**: Updated from `2026-12-08` to `2026-12-28` (`dev-workbench` `[v396]`).
- **Codespell ignore list (`pyproject.toml`)**: Added `astroid` to `[tool.codespell] ignore-words-list` (`"hass"` → `"hass,astroid"`, `dev-workbench` `[v396]`).
- **Pre-commit task output & check (`.vscode/tasks.json`)**: Synced `Pre-commit: Fix + Check All` (integration branch) to pipe via `tee /dev/stderr | sed` and require `(Passed|Skipped)$` without `Failed|error has occurred` (skipped on theme repos).

### Bumps

- **Validate Bump**: Update `pylint` from `4.2.0` to `4.2.1` (`.validate/version_matrix.json`, `dev-workbench` `[v396]`).

### Documentation

- **`CHANGELOG.md` lineage tags**: Added lineage tags (`verified in 1.3.1` / `from 1.3.1`) to the `Installation and removal steps` and `Screenshots & social preview` bullets in `1.4.3`, and the `Marketplace installation & alert example` and `Theme-picker screenshots` bullets in `1.4.2`.

## [1.4.4-dev1] - 2026-12-28 - Agent Instructions: Version Table Moved to the Compatibility Ledger

### Summary

`AGENTS.md` held a table of frontend features by Home Assistant version, separate from the compatibility ledger. The table is now in the ledger. The theme file did not change.

### Documentation

- **Version table (`docs/ha_compatibility.md`)**: All eight rows and the last verification note moved from `AGENTS.md`, which keeps a link and the `hsl(from ...)` requirement.

## [1.4.3] - 2026-12-28 - Release: Contrast Fixes, Surface Outlines, and Refreshed README

### Summary

- **Easier-to-Read Text and Icons**: Fixes the missing main color on **Black with White**, and faint text on badges, buttons and chat bubbles in the two monochrome variants. Selected list rows and unlocked lock icons are clearer in all variants.
- **Clearer Edges**: Adds thin gray outlines to dialogs, drawers and tooltips, softens input underlines, and adds two colors for Home Assistant `2027.1`.
- **README**: Shorter install steps, separate removal instructions and new screenshots.

### Fixed

- **Black with White main color** *(refines Black with White, introduced in 1.3.8)*: `Black with White` now has its own main color, a soft gray. Twelve theme settings that depend on it had no value before (`primary-color: "#aaaaaa"`, `accent-color: "#e0e0e0"`).
- **Text and icons on light-accent fills**: Switches foreground text on the sidebar Settings badge and filled buttons to black when the background is light (`Black with White` and `Black with Silver`), leaving the other nine variants white (`text-accent-color`, `ha-color-on-primary-loud`).
- **Assist chat bubble readability**: Sets the user message bubble to `#444444` on `Black with Silver`, where white text on light gray had a contrast of 1.3:1. `Black with White` uses the same color to suit its new main color (`chat-background-color-user`).
- **Selected list row contrast**: Darkens the active row fill in dialogs and the automation editor "By type" list so text meets at least 4.7:1 contrast across all 11 variants (`ha-color-fill-primary-normal-active`).
- **Unlocked lock icon contrast** *(refines Lock entity colors, introduced in 1.4.0)*: Adjusts the unlocked, locking, unlocking, and open lock states from `#a8a8a8` to `#949494` so the white More Info icon meets 3:1 contrast (`state-lock-unlocked-color`).

### Added

- **Dialog, drawer, and tooltip outlines**: Adds a 1px `#333333` outline so floating surfaces stand out clearly against pure black. Toasts, pop-up panels, floating buttons and the energy date bar gain the same outline (`ha-tooltip-box-shadow`, `dialog-box-shadow`, `ha-box-shadow-l`).
- **Softer idle input edges**: Replaces near-white idle input, picker, and textarea underlines with `#444444` to match checkboxes and radio buttons (`ha-color-border-neutral-loud`).
- **Home Assistant `2027.1` colors**: Sets the energy heat source to pink (`energy-heat-color: "#ec4899"`) and sets the active resize handle explicitly to the variant accent (`ha-resize-handle-active-color`).

### Changed

- **Installation and removal steps**: Moves the `configuration.yaml` check and the restart note into the FAQ, and separates removal instructions for Marketplace, HACS and manual installs. The install steps are hidden on the Marketplace page, which has its own install button (`ha-marketplace:exclude`).
- **README content**: Adds a **Contrast and Readability** section, shortens the compatibility section, and explains that automated theme changes need "Use default theme" in each user's profile. The monochrome variants are now labeled `Silver (Monochrome, brighter)` and `White (Monochrome, softer)`.
- **Screenshots & social preview**: Replaces README preview images and the social preview with reproducible captures from a dedicated Showcase dashboard.

### Under the hood

- **Automated theme validation**: Expanded the test dashboard to cover every tile control category and added a separate Showcase dashboard; `check_theme_ui` passed `55` pages with `0` issues on both Home Assistant `2026.12.3` and the `2027.1` development build.
- **Dead selector cleanup**: Removed the unused `:host(custom-button-card) ha-card` rule from `card-mod-card` (no visual change; `button-card` keeps its black background and border).
- **HA `2026.12` compatibility**: Audited `2026.12` frontend changes (`mwc-list` removal); no theme token changes were required.

## [1.4.3-dev22] - 2026-12-28 - Release Preparation: Theme File Header, CI Pin and Documentation

### Summary

The theme file header named the wrong Home Assistant versions, and several documents still described the theme as it was before `1.4.3`. The header and the documents are corrected, and the public release entry is written. No theme setting changed.

### Changed

- **Theme file header (`themes/very_dark_black_ha_theme.yaml`)**: The supported Home Assistant versions are now "2022.11 and later", the same as `README.md` and `hacs.json`. The date is updated from 2026-07-04. Only comments changed, so the theme values are the same.
- **CI Bump**: Update `PlayFaster/.github` from `v2.0.24` to `v2.0.25` in `.github/workflows/validate.yaml`, committed with `[1.4.3-dev19]`.

### Documentation

- **Public changelog (`CHANGELOG.md`)**: Added the `[1.4.3]` release entry.
- **Capabilities (`docs/CAPABILITIES.md`)**: Updated to `1.4.3`. `button-card` is removed from the transparent cards, and the number of quoted color values is corrected from 20 to 39.
- **Agent instructions (`AGENTS.md`)**: A theme chosen in a profile applies to the user on all of their devices since Home Assistant 2026.2, not to one device. Added the three `Theme: Token` tasks and the 2027.1 colors, and updated the last verified versions.
- **Development reference (`docs/DEVELOPMENT.md` 1.13.0)**: Icon colors are defined once in the shared block. The text advised defining them in each variant, which logs duplicate key warnings. Added the glance card to the transparent cards and corrected the link to the emoji table.
- **Compatibility ledger (`docs/ha_compatibility.md` 1.2.1)**: Updated the YAML line references.
- **Project structure (`.notes/proj_structure.md` 1.0.12)**: Added the Showcase files and three notes, and corrected the main color of `Black with White` and the line-length rule.
- **Internal notes (`.notes/`)**: `theme_setting_options.md` and `theme_loading.md` separate a theme switch, which takes effect at once, from an edit of the stored default theme file, which needs a restart. The completed `v1.4.3` build order is removed from `todo.md`.

---

## [1.4.3-dev21] - 2026-12-27 - README: Shorter Installation Steps and Review Corrections

### Summary

The install steps asked every reader to check `configuration.yaml` for the `frontend: themes:` block and to restart Home Assistant. New installations have contained the block since Home Assistant 2022.11, the minimum version of the theme. Both instructions are now in one FAQ entry.

### Documentation

- **Installation (`README.md`)**: The block, the restart and the sub-folder warning are removed from the install steps. The first step is the optional `card-mod`, and a tip after the steps links to the FAQ entry.
- **FAQ (`README.md`)**: "Theme does not appear in the picker" is the first entry and holds the reload, the block, the restart and the file location. "Theme fails to apply" is removed, because it repeated the same advice.
- **Automated switching (`README.md`)**: The setup text explains that a theme chosen in a profile takes priority, and that each user needs "Use default theme" selected.
- **Profile page (`README.md`)**: The automation setup and Removal sections name the "Theme" setting, and "User preferences" for older Home Assistant versions.
- **Removal (`README.md`)**: Marketplace, HACS and manual removal are three separate entries.
- **Compatibility (`README.md`)**: A short statement of the Home Assistant and browser versions replaces the list of additions per version. The additions are recorded in `docs/CAPABILITIES.md` Section 3.1.
- **Automation examples (`README.md`)**: The advice to replace the theme names is above the examples, and bold text in two summaries is shown as bold.
- **Known limitations (`README.md`)**: The Color Picker entry states that the "Custom colors" setting is not available, because the theme sets both colors. "Base Themes in Picker" is removed, because `Black with White` is a full variant. New entries cover the state colors left at the Home Assistant default and the accepted contrast limits.
- **Wording and layout (`README.md`)**: "Accent colors" replaces "primary colors", links to the automation section use its title, Violet is no longer described as subtle, and a line separates all main sections.
- **Project list (`README.md`)**: UniFi Network Monitor is removed.
- **Theme loading (`docs/DEVELOPMENT.md` Section 2, `.notes/info/theme_loading.md`)**: Record how theme files are loaded, what `frontend.reload_themes` reads, the related Home Assistant pull requests, the tests and the instructions of 19 other themes.
- **README decisions (`AGENTS.md`)**: The block and the restart belong in the FAQ only.

---

## [1.4.3-dev20] - 2026-12-27 - Screenshots: Social Preview Created by the Script

### Summary

The social preview image was put together outside the screenshot script, so it could not be made again after a change to the theme. The script now creates it with the other images.

### Documentation

- **Screenshots (`docs/DEVELOPMENT.md` Section 7)**: The script saves seven images. The new image `social` is `vdbt_social_preview.png`, which is copied by hand like the others and also uploaded in the GitHub settings. The script change is in `dev-workbench` v394.

### Verified

- **Screenshot script**: A full run gives the same seven images as `.github/images/`, apart from the times on the graphs.

---

## [1.4.3-dev19] - 2026-12-27 - Devcontainer: Showcase Dashboard and Wider Test Coverage

### Summary

The README screenshots showed no complete dashboard, and there was no way to take the same picture again on a later version. A separate Showcase dashboard with its own demo devices is now the source of the screenshots. A comparison with Home Assistant's own list of cards also showed that the test dashboard used 4 of 53 tile controls, and that its brightness sliders never appeared because the test light cannot be dimmed. The test dashboard now has one example of each kind of control. The README uses the new images. The theme values are not changed.

### Added

- **Showcase dashboard (`.ha/ui-showcase.yaml`)**: Three views: a dashboard with four accents, a grid of all accents, and a dashboard in the selected accent with a list of switches. No view uses the large thermostat dial, because its heating color does not follow the accent. It is separate from `.ha/ui-theme-test.yaml`, so a change to a screenshot does not remove a test.
- **Showcase devices (`.ha/showcase_package.yaml`)**: 25 entities with fixed values, so a difference between two sets of screenshots comes from the theme or from Home Assistant. Each entity ID starts with `vdbt_showcase_`.
- **Tile controls (`.ha/ui-theme-test.yaml`, View 2)**: Tiles in the accent color with light color, selector, toggle, fan speed, media, lock, timer, graph, gauge and forecast controls. Two controls and one badge are new in Home Assistant 2027.1 and show an error on older releases.
- **Everyday cards (`.ha/ui-theme-test.yaml`, Views 2 and 6)**: Light, humidifier, statistic, clock, date, shortcut, distribution, toggle group and picture elements cards, a shortcut badge and a heading button.
- **Test devices (`.ha/mock_package.yaml`)**: A color light, a fan with speeds, a humidifier, a weather entity with a forecast, and a gas and a water device for the Energy pages.

### Fixed

- **Brightness sliders (`.ha/ui-theme-test.yaml`)**: The three "Light + Brightness" tiles use the new color light, so the slider appears and is tested.

### Documentation

- **README (`README.md`, `.github/images/`)**: A dashboard in one accent is shown near the top, followed by mixed accents, all accents, phones and Settings under Screenshots, and the theme picker under Apply Theme. A new "Contrast and Readability" section states the approach and asks for reports of hard-to-read items.
- **Social preview (`.github/images/vdbt_social_preview.png`)**: Shows three phones in three accents with different cards, and names the Marketplace instead of HACS.
- **Validation guide (`.notes/info/theme_validation.md`)**: Describes every script, task, report and prompt that validates the theme, what each does not cover, and how to add a card, device or page.
- **Setup (`docs/DEVELOPMENT.md` Section 7)**: Lists the `configuration.yaml` lines for the Showcase, how to take the screenshots, and the Energy devices.
- **State colors (`docs/DEVELOPMENT.md` Section 3)**: Thermostat modes and the icon of an active switch keep the Home Assistant colors. The thermostat decision was reviewed and confirmed.
- **Accepted limit (`docs/DEVELOPMENT.md` Section 3, `docs/black_with_white.md` Section 5)**: The icon or text on the active part of a toggle or selector is faint in `Black with White` and `Black with Silver`, because Home Assistant draws it in fixed white. It has the same cause as the accepted padlock icon.

### Verified

- **Theme UI check**: Passed on Home Assistant 2026.12.3 and on the 2027.1 development version, with 55 pages and 0 issues on each. The checker changes are in `dev-workbench` v394.

---

## [1.4.3-dev18] - 2026-12-26 - Changelog: Seven Version Bumps Recorded

### Summary

Seven version bumps were committed with `[1.4.3-dev4]`, `[1.4.3-dev14]` and `[1.4.3-dev17]`, but no entry recorded them. A maintainer could not tell from this file when a tool version changed. The bumps are listed here, each with the version it was committed with, and the earlier entries stay as written.

### Bumps

- **Validate Bump**: Update `hypothesis` from `6.175.0` to `6.177.1` (`.validate/version_matrix.json`), committed with `[1.4.3-dev4]`.
- **Validate Bump**: Update `mypy` from `2.4.1` to `2.5.0` (`.validate/version_matrix.json`), committed with `[1.4.3-dev4]`.
- **Validate Bump**: Update `ruff` from `0.17.6` to `0.17.7` (`.validate/version_matrix.json`, `.validate/pyproject_common.toml` `required-version`), committed with `[1.4.3-dev4]`.
- **CI Bump**: Update `PlayFaster/.github` from `v2.0.22` to `v2.0.24` in `.github/workflows/validate.yaml`, committed with `[1.4.3-dev14]`.
- **Validate Bump**: Update `hypothesis` from `6.177.3` to `6.177.5` (`.validate/version_matrix.json`), committed with `[1.4.3-dev14]`.
- **Validate Bump**: Update `hypothesis` from `6.177.5` to `6.179.0` (`.validate/version_matrix.json`), committed with `[1.4.3-dev17]`.
- **Validate Bump**: Update `ruff` from `0.17.7` to `0.17.8` (`.validate/version_matrix.json`, `.validate/pyproject_common.toml` `required-version`), committed with `[1.4.3-dev17]`.

---

## [1.4.3-dev17] - 2026-12-25 - Theme Rule: Category B Tokens Added Only When the Main Color Is Wrong

### Summary

The theme rule said to add every token that defaults to the main color, and `Theme: Token Drift` failed on 12 of them although each item already showed the right color. The rule now adds such a token only when the main color is wrong for the item. The theme checks in `dev-workbench` v386 follow the same rule. No theme setting changed.

### Changed

- **Category B rule (`AGENTS.md`, `docs/DEVELOPMENT.md` section 5)**: A token that defaults to `var(--primary-color)` is added only when the main color is wrong for that item.
- **Saved results**: `Theme: UI Check` and `Theme: Token Preview Check` fail when a theme value changed after the saved run. A changed comment does not expire a result. `.vscode/tasks.json` passes the theme file to both checks.

### Documentation

- **Accepted limits (`docs/black_with_white.md` section 5)**: White text and icons on the main color of Cyan, Green and Orange are recorded as accepted. The section names the constant that the UI check reads.

---

## [1.4.3-dev16] - 2026-12-24 - Theme Colors: Readable Selected Rows and Unlocked Lock Icon

### Summary

The text of a selected list row had a contrast of 2.4:1 to 3.7:1, and the white icon of an unlocked lock in More Info had 2.4:1. Both now reach the minimum for their type on all eleven variants: 4.5:1 for text and 3:1 for icons. Three other low-contrast items have no fix without a side effect and are recorded as known issues.

### Fixed

- **Selected list row**: `ha-color-fill-primary-normal-active` changes from `var(--ha-color-primary-30)` to `hsl(from var(--primary-color, #aaaaaa) h s calc(l * 0.45))`. This is the background of the selected row in the Add Integration dialog and in the "By type" list of the automation editor. The text has a contrast of 4.70:1 to 6.22:1.
- **Unlocked lock icon**: `state-lock-unlocked-color` changes from `var(--secondary-text-color)` (`#a8a8a8`) to `#949494`. The locking, unlocking and open colors read `var(--state-lock-unlocked-color)`. The white icon has a contrast of 3.03:1 in the four states.

### Documentation

- **`docs/DEVELOPMENT.md` 1.9.0**: Section 3 has the rule for text and icons on a fill, and the list of known issues that will not be fixed.
- **`docs/black_with_white.md` 1.3.0**: Sections 5 and 7 record the toggle helper and locked lock icons.
- **`docs/CAPABILITIES.md`**: Section 3.2 records both colors.

### Verified

- **Installed theme, Home Assistant `2026.12.3`**: The selected row "All brands" and the four lock states were measured on all eleven variants after a theme reload. The reload logs no warning.
- **Installed theme, all pages**: Text, icon and border contrast on the same 49 pages, two widths and eleven variants, before and after the change. No new low-contrast item comes from the theme.
- **UI check**: `0` issues on Home Assistant `2026.12.3`. It was not run again on the `2027.1` development version.
- **`Validate All`**: Passes except `Theme: Token Drift` and `Theme: Token Preview Check`. Both also failed before this change, and the queued theme validation task corrects them.
- **Page comparison before the change**: 49 pages at 1440 and 390 pixels wide, on all eleven variants, with the candidate values applied in the browser only. The lock candidate was `#767676`. The lock tile on the test dashboard was the only element that changed. The final `#949494` was then measured in the lock dialog and on that tile.
- **Lock tile icon**: 6.92:1 on black. It was 8.83:1.
- **Pressed button with a tinted fill**: Uses the selected-row color and is darker than before while pressed. It stays different from the hover color.
- **Automation editor, "By target" list**: The selected row uses another color and is unchanged.
- **Home Assistant `2027.1` development version**: Compared in source only. The selected-row and neutral fill tokens have the same uses as in `2026.12.3`, apart from one renamed selector. The lock colors were not compared.

### Declined

- **Selected row at 50% of the main color lightness**: The text reaches 4.11:1 on the lowest variant, below 4.5:1.
- **Selected row at 40%**: Identical to the hover color, so a pressed button shows no change.
- **Unlocked lock at `#767676`**: 4.54:1 for the icon, but the lock tile icon on dashboards drops to 4.6:1.

### Known

- **"Disabled" label in the automation editor**: White on `#dadada`, 1.4:1, on all eleven variants. The label background is `ha-color-fill-neutral-loud-resting`, which Home Assistant also uses for icons on the integration pages. `#767676` gives the label 4.54:1 and dims the icons from 15.0:1 to 4.6:1. `#949494` gives the label 3.03:1, below the minimum for text. The text color, `ha-color-on-neutral-loud`, is also the text color of toast messages on a dark background. Not fixed.
- **Power icon of an active toggle helper in More Info**: White on `#e0e0e0`, 1.32:1, on `Black with Silver`. Home Assistant draws the icon in fixed `#fff`. With `state-active-color` at `#8a8a8a` the icon reaches 3.45:1, and active icons drop from `#e0e0e0` to a gray close to the inactive `#9e9e9e`. `Black with White` has 1.63:1 on Home Assistant's amber, the same as the default theme. Not fixed.
- **Padlock icon of a locked lock in More Info**: White on the main color, 1.32:1 on `Black with Silver` and 2.32:1 on `Black with White`. The lightest gray that gives the icon 3:1 is `#949494`, the color of an unlocked lock. This follows from the color values and was not tried in the browser. Not fixed.

## [1.4.3-dev15] - 2026-12-24 - Theme Colors: Readable Assist Chat on Black with Silver

### Summary

On `Black with Silver`, the user's own messages in the Assist chat were white text on `#e0e0e0`, with a contrast of 1.3:1. The chat bubble is now `#444444`, as on `Black with White`. The other variants are unchanged.

### Fixed

- **`Black with Silver` chat bubble**: Added `chat-background-color-user: "#444444"`.

### Documentation

- **`docs/black_with_white.md` 1.2.0**: Records the setting on `Black with Silver`.
- **`docs/CAPABILITIES.md`**: YAML line reference updated.

### Verified

- **Chat bubble, Home Assistant `2026.12.3`**: White text on `rgb(68, 68, 68)` on `Black with Silver`, with a contrast of 9.7:1. It was 1.3:1. The other ten variants measure the same as before. The themes reload without a warning.

## [1.4.3-dev14] - 2026-12-24 - Card Styling and README: Dead button-card Selector Removed, Install Steps Hidden on the Marketplace Page

### Summary

The card-mod rule for transparent cards named `custom-button-card`, an element that does not exist, and the theme documents and the UI check described button cards as transparent. The selector is removed. Button cards keep their black background and border, so nothing changes on screen.

The Marketplace page of the theme repeated the installation steps below its own install button. Those README sections are now marked as hidden there. GitHub still shows them.

### Changed

- **`README.md` installation sections**: `ha-marketplace:exclude` markers around the Marketplace / HACS and Manual Installation subsections. Home Assistant 2026.12 and later hides the marked text on the Marketplace page. Prerequisites and Updating stay visible.

### Fixed

- **README link check (`.validate/.mlc_config.json`)**: Synced from `dev-workbench` `v383`. Status 429 (too many requests) counts as a working link. The `v1.4.3-dev13` run on GitHub failed because `github.com` answered the Last Commit badge link with 429.

### Removed

- **`:host(custom-button-card) ha-card` (Section 20, `card-mod-card`)**: The card registers as `button-card`, so the selector matched nothing. It is not corrected, because a matching selector would remove the border and any background image set by the user.

### Documentation

- **`README.md`**: The custom card use case names the cards with a transparent background: Mushroom title and chips cards, and Bubble cards.
- **`AGENTS.md`**: `custom-button-card` removed from the transparent card list, with the reason button cards keep a border. The exclusion markers are recorded under README Known Decisions.
- **`docs/DEVELOPMENT.md`**: `custom-button-card` removed from the exclusion list.
- **`docs/CAPABILITIES.md`**: YAML line references updated.

### Verified

- **Cards, Home Assistant `2026.12.3`**: Background, border and shadow of every card on `theme-test/0` and `theme-test/5` are identical before and after, on `Black with White` and `Black with Orange`. The button card stays `rgb(0, 0, 0)` with a 1px border.
- **Cards, Home Assistant `2027.1.0.dev202612210216`**: The button card has the same background and border. Mushroom title and chips cards and Bubble cards are transparent.
- **UI check**: `0` issues on both versions; `1` before (`opaque_custom_card`). `dev-workbench` `v384` corrects the expectation.
- **Exclusion markers**: The marker function of the Home Assistant `2026.12.3` and `2027.1.0.dev202612210216` frontends, run on this `README.md`, hides the two subsections and nothing else.

### Known

- **Marketplace page**: The published page is not checked. It reads the README from GitHub and shows the result after the release.
- **Manual Installation link**: The Updating section links to Manual Installation, which is hidden on the Marketplace page. The link has no effect there and works on GitHub.

## [1.4.3-dev13] - 2026-12-23 - Theme Tokens and Release Workflow: Surface Outlines, Gray Input Edges, 2027.1 Colors and No Release Asset

### Summary

Dialogs, the mobile side drawer and tooltips had no visible edge on a black page, and idle input fields had a near-white underline. Dialogs, drawers and tooltips now have a 1px `#333333` outline, and idle inputs use the `#444444` of checkboxes and radio buttons. The heat energy source and the resize handle of Home Assistant 2027.1 take theme colors.

The release workflow added in `v1.4.3-dev11` is removed before its first run. The Home Assistant Marketplace never requests the YAML file it would have attached. HACS cannot run on Home Assistant 2026.11 or later, so the download count would have missed most installs.

### Added

- **`ha-tooltip-box-shadow`**: A 1px `#333333` outline around tooltips.
- **`ha-color-border-neutral-loud`**: `#444444` for idle input, picker and textarea underlines, outlined Web Awesome buttons, and the connectors of paths not taken in automation traces.
- **`energy-heat-color`**: `#ec4899` (`acc_pink`) in place of the Home Assistant default `#e65100`, which is close to the solar color.
- **`ha-resize-handle-active-color`**: `var(--primary-color, #aaaaaa)`, the same color as the Home Assistant default, set explicitly.

### Changed

- **`dialog-box-shadow` and `ha-box-shadow-l`**: Changed from `none` to a 1px `#333333` outline. The second also reaches side drawers, toasts, pop-up panels, floating buttons and the energy date bar.

### Removed

- **Release workflow (`.github/workflows/release.yaml`)**: Deleted. It called the theme mode of the shared `release.yaml`, which `PlayFaster/.github` `v2.0.23` removes. HACS and the Marketplace install the theme from the repository, as in `v1.4.2`.

### Documentation

- **`docs/CAPABILITIES.md`**: Describes the outlines and the input edge color, removes the workflow, and updates the YAML line references.
- **`docs/ha_compatibility.md` 1.2.0**: Input edge token and the two 2027.1 tokens added.
- **`AGENTS.md`**: Removes the workflow and states that a theme release carries no attached file.

### Verified

- **Outlines, Home Assistant `2026.12.3`**: Computed shadow `none` before and `rgb(51, 51, 51) 0px 0px 0px 1px` after on a dialog, the mobile side drawer, a tooltip and the energy date picker, on `Black with White` and `Black with Orange`. The date picker keeps its gray border, and the outline outside it is not distracting.
- **Input edges, Home Assistant `2026.12.3`**: Idle underlines `hsl(0 0% 95.5%)` before and `rgb(68, 68, 68)` after on `/config/general` and `theme-test/2`. A textarea has the same underline, an outlined button keeps its edge, and the focus line stays in the main color. A trace with a path not taken and a disabled step stays readable.
- **2027.1 colors, Home Assistant `2027.1.0.dev202612210216`**: A heat source shows `#ec4899` in the energy table. The resize handle shows `#aaaaaa` on `Black with White` and `#ff9800` on `Black with Orange` while the pointer is on it. The heat source was simulated in the browser.

### Declined

- **Zip asset**: A zip with `zip_release: true` would count Marketplace installs, but each install would then depend on the GitHub API and have no fallback to the repository.

### Notes

- **Login page**: Home Assistant does not apply the theme before sign-in, so the login fields keep the Home Assistant colors.

## [1.4.3-dev12] - 2026-12-23 - Theme Colors: Black with White Main Color and Readable Text on Light Accents

### Summary

`Black with White` had no main color, because `--primary-color` and `ha-color-primary-40` referred to each other and the browser discarded both. On `Black with White` and `Black with Silver`, the count on the sidebar Settings badge and the icon on filled buttons were white on light gray, with a contrast of 1.3:1 to 1.4:1. `Black with White` now has a main color of `#aaaaaa`, and both variants show black text on these elements. The other nine variants keep their colors.

### Added

- **`Black with White` own settings**: `primary-color: "#aaaaaa"`, `accent-color: "#e0e0e0"` and `chat-background-color-user: "#444444"`, defined after the shared block. The other ten variants do not inherit them. White text on `#aaaaaa` has a contrast of 2.3:1, so the chat bubble is darker.
- **`text-accent-color` and `ha-color-on-primary-loud`**: Black where the lightness of the background is above 65%, white below it. They color the sidebar badge and filled buttons.

### Changed

- **`&base_logic` anchor**: Holds the shared settings in a block inside `Black with White` (`<<: &base_logic`) instead of being the whole variant. The shared lines gain two spaces of indentation and keep their values. The number and names of the themes do not change.
- **`accent-color`**: Moved out of the shared block. The ten accent variants define it as `var(--primary-color)`, so their resolved color does not change.

### Fixed

- **Main color loop**: A literal `primary-color` on `Black with White` ends the loop. Twelve shared keys that read `var(--primary-color)` without a fallback gain a value on that variant.

### Documentation

- **`README.md`**: Variant labels changed to `Silver (Monochrome, brighter)` and `White (Monochrome, softer)`.
- **`AGENTS.md`, `docs/DEVELOPMENT.md` 1.8.0, `docs/CAPABILITIES.md`**: Describe the shared block, the settings of `Black with White` and the indentation rule. The `:host` cases are no longer a limitation of that variant.
- **`docs/black_with_white.md` 1.1.0**: Both fixes marked as built, and the rejected helper key recorded.

### Verified

- **Load and static check**: Home Assistant `2026.12.3` restarted with no theme or duplicate-key warning, 11 themes loaded, and `Theme Static: PASSED`. The static check now fails on a shared setting with the wrong indentation (`dev-workbench` `[v382]`).
- **Color comparison**: Computed colors of every element on six dashboard views and three settings pages, for all eleven variants, before and after. The ten accent variants show no change from the theme, apart from the black text on `Black with Silver`. The remaining differences are weather forecast icons and one map control, which vary between runs.
- **Badge, buttons and chat**: The badge text is black on `Black with White` and `Black with Silver` and white on the other nine, with the sidebar expanded and collapsed. The Assist chat bubble is `#444444` on `Black with White` and the accent color on the other ten.

### Known

- **Contrast on `Black with White`**: White text on today's date in the calendar and on the Entities filter count is 2.3:1. It was readable before, because those backgrounds were transparent. `Black with Silver` stays at 1.3:1 on both. These are accepted limits in `docs/black_with_white.md`.

## [1.4.3-dev11] - 2026-12-23 - Release Workflow: Theme YAML Attached to Each Release

### Summary

Theme releases carried no asset, so GitHub recorded no downloads and HACS showed no download count for the theme. A release workflow now attaches `very_dark_black_ha_theme.yaml` to each published release. HACS installs that asset into the same folder as before. The count starts with `v1.4.3`.

### Added

- **Release workflow (`.github/workflows/release.yaml`)**: Calls the shared `release.yaml` of `PlayFaster/.github` with `category: theme` when a release is published. The shared job reads the file name from `hacs.json`.

### Bumps

- **CI Bump**: Update `PlayFaster/.github` from `v2.0.21` to `v2.0.22` in `.github/workflows/validate.yaml`.

### Documentation

- **`AGENTS.md`**: Added the workflow to the file tree, and the rule that a release carries no other asset.
- **`docs/CAPABILITIES.md`**: Added the workflow and corrected the shared workflow version.

### Known

- **First run**: The workflow runs for the first time when `v1.4.3` is published. When an upload fails, HACS installs from the repository tree, and the job can be re-run.

## [1.4.3-dev10] - 2026-12-23 - Black with White Reference: Limits, Rejected Fixes and Change Rules

### Summary

The reasons `Black with White` differs from the other variants were spread over several documents, and the limits it shares with `Black with Silver` were not recorded. Work on one variant issue led to several more. This entry adds one reference document, linked from the places where such work starts.

### Documentation

- **`docs/black_with_white.md` 1.0.0**: Records the position of the variant, the main color loop and its planned fix, the accepted limits with measured contrast, the rejected fixes, and five conditions for proposing a change.
- **Links**: `AGENTS.md` (Critical Rule 8 and the file tree), `docs/DEVELOPMENT.md` 1.7.0 section 2, and `docs/CAPABILITIES.md` section 1.1.

### Verified

- **Planned fixes on copies of the theme (HA `2026.12.3`)**: Home Assistant's loader reported 11 themes and 0 warnings, and `Theme Static: PASSED`. The accent variants showed no change in color or text contrast in the pages compared.

### Known

- **Theme YAML unchanged**: the fixes are in `.notes/tasks/give_black_with_white_a_working_main_color.md` and `.notes/tasks/fix_unreadable_settings_badge_on_white_and_silver.md`.

## [1.4.3-dev9] - 2026-12-22 - Test Dashboard, Tooling & Docs: View 6 Verification, Token Tasks, Bumps, and README Star Callout

### Summary

The View 6 setup and VDBT verification were recorded only in part (`[1.4.3-dev8]` omitted `local_todo`, `docs/DEVELOPMENT.md` lacked rebuild steps, and the `.ha/` camera path applied to `ha-beta-dev` only). Subsequent workbench syncs (`[v375]`, `[v378]`) and tool bumps also left the new `Theme: Token*` tasks, `version_matrix.json` pins, `HA-LCARS`/`LIVE_TARGET` notes in `AGENTS.md`, and the relocated `README.md` star callout undocumented. This entry records the VDBT verification, documents the setup, and reconciles the remaining uncommitted working-tree changes.

### Added

- **Theme token validation tasks (`.vscode/tasks.json`)**: Synced `Theme: Token Sweep` (`check_theme_token_sweep.py`), `Theme: Token Drift` (`check_theme_token_drift.py`), and `Theme: Token Preview Check` (`check_report_staleness.py --mode theme-token`) from `dev-workbench` (`[v375]`) and added all three to both validation task sequences.

### Changed

- **Theme UI check staleness task (`.vscode/tasks.json`)**: Updated `Theme: UI Check` to write the skip stub and pass `--file .reports/theme_ui_check.txt .reports/theme_ui_check_preview.txt` (`dev-workbench` `[v375]`).
- **README star callout (`README.md`)**: Moved the GitHub star prompt from the footer (above the `Questions or Issues?` line) to below the intro note above the Table of Contents and reworded it to lead with `Enjoying the Very Dark Black Theme?`.

### Bumps

- **Validate Bump**: Update `asteroid` from `4.3.4` to `4.4.1` (`.validate/version_matrix.json`).
- **Validate Bump**: Update `hypothesis` from `6.177.1` to `6.177.3` (`.validate/version_matrix.json`).
- **Validate Bump**: Update `pylint` from `4.1.5` to `4.2.0` (`.validate/version_matrix.json`).

### Documentation

- **View 6 setup steps (`docs/DEVELOPMENT.md` 1.6.0)**: Section 7 lists the six Marketplace cards, the Bubble Card placeholder, the `met`, `local_todo`, `local_calendar` and `local_file` settings, and the `Environment` area.
- **Theme tasks, tracked files, and review notes (`AGENTS.md`)**: Added `Theme: Static Check` and `Theme: UI Check` to the task table, `.ha/mock_camera.png` to the file tree and the `.ha/` note, `HA-LCARS` to Modern Token Migration Context, and `LIVE_TARGET` / Step 0 3-day report-gate notes for `theme_review.md` (`dev-workbench` `[v378]`).
- **View count (`docs/CAPABILITIES.md`)**: Corrected the test dashboard from 5 to 6 views.
- **Camera path (`.ha/mock_package.yaml`, `.ha/ui-theme-test.yaml`)**: The setup notes give the `local_file` path for both the VDBT devcontainer and `ha-beta-dev`.

### Verified

- **View 6 on VDBT (HA `2026.12.3`)**: All six Marketplace cards render on `/theme-test/5` with no error card, console error or HTTP error; `weather.met_no`, `camera.mock_camera`, `calendar.mock_calendar` and `todo.theme_test_to_do` are available.
- **UI check on VDBT**: `workbench.check_theme_ui` against `very-dark-black-ha-dev` (2026-12-21) checked `14` views and `575` cards and reported `1` issue, `opaque_custom_card` on `theme-test/5:button-card`.
- **Static check**: `Theme: Static Check` passed in `Fix and Validate All` on 2026-12-22.

### Known

- **`Theme: UI Check` fails on the button-card finding**: `.notes/tasks/fix_button_card_card_mod_selector.md` covers the correction.

### Records

- **Task closed**: `.notes/tasks/new_validation_options.md` moved to `.notes/tasks/closed/`.

## [1.4.3-dev8] - 2026-12-19 - Test Dashboard & Devcontainer Setup: Area/Calendar Cards, Marketplace Parity, and Resource Cleanup

### Summary

VDBT's local devcontainer HA instance (`2026.12.2`, untracked `.devcontainer/.devconfig/`) lacked the six View 5 Marketplace cards, `local_file` (`camera.mock_camera`), `local_calendar` (`Mock Calendar`), the `Environment` area, Energy Dashboard preferences, and the `bubble-modules.yaml` placeholder, and carried 18 stale Lovelace resources from deleted live-system dashboards that caused 36 console 404/load errors. In addition, `.ha/ui-theme-test.yaml` did not yet include `area` or `calendar` cards. This entry records the local devcontainer setup/cleanup and adds both cards to View 5.

### Added

- **View 5 `area` and `calendar` cards (`.ha/ui-theme-test.yaml`)**: Added `type: area` (`area: environment`) and `type: calendar` (`calendar.mock_calendar`, `initial_view: dayGridMonth`) under `Weather & Camera Media`.
- **Local devcontainer setup (`.devcontainer/.devconfig/`, untracked)**:
  - Installed all 6 Marketplace cards matching `ha-beta-dev`: `apexcharts-card=v3.1.0`, `bubble-card=v3.4.3`, `button-card=v7.1.1`, `card-mod=v4.2.1`, `mini-graph-card=v0.13.0`, `mushroom=v5.4.0`.
  - Added area `Environment` and assigned `met` to it (entity renamed back to `weather.met_no` to match `ui-theme-test.yaml`).
  - Configured `local_file` (`camera.mock_camera` at `/workspaces/very-dark-black-ha-theme/.ha/mock_camera.png`) and `local_calendar` (`Mock Calendar`).
  - Populated Energy Dashboard preferences (grid import/export, solar, battery charge/discharge, gas, water, EV charger, office AC) and assigned all 4 `input_number.mock_*_price` helpers.
  - Added empty placeholder `www/bubble/bubble-modules.yaml` to prevent Bubble Card 404s.

### Removed

- **Stale devcontainer Lovelace resources (`.devcontainer/.devconfig/`, untracked)**: Removed ~10 legacy dashboards and deleted 18 orphaned `/local/community/...` resource entries via HA's WebSocket API (`lovelace/resources/delete`), reducing `console_errors` from `36` to `0` while keeping the 6 installed card resources.

### Verified

- **Static check & live UI validation**: `python -m workbench.check_theme_static --root themes/very-dark-black-ha-theme` passed (`✔  Theme Static: PASSED`), `ui-theme-test.yaml` parsed as valid YAML, and `workbench.check_theme_ui` against `ha-beta-dev` checked `14` views (including `/energy`) and `560` cards with `0` console errors (reporting only the known `theme-test/5:button-card` `opaque_custom_card` finding).

## [1.4.3-dev7] - 2026-12-18 - Review and Triage Process: Maintenance Session Reference Document

### Summary

No document set out how a theme maintenance session uses the review prompts, the triage prompts and the `dev-workbench` preview tooling together, or in what system state each step must run. The preview environment (`ha-beta-dev`), `check_theme_ui.py`, the CSS token diff and the synced theme checks were added in `dev-workbench` v359 to v370 and recorded in `[1.4.3-dev4]`, but the order of use and the starting conditions existed only in session notes. This entry adds a cold-start reference for that process.

### Documentation

- **Review and triage process (`.notes/info/review_triage_process.md` 1.0.0, new)**: eleven key steps from a preview run to closing tasks; a resources table (`ha-beta-dev`, `Invoke-PreviewHaCheck.ps1`, `check_theme_ui.py`, `diff_frontend_tokens.py`, `known_issues.json`, `Theme: Static Check`, `Theme: UI Check`, `theme_review.md`); starting conditions (one HA on port 8123 at a time, cleared profile theme, View 6 setup in the VDBT devcontainer, the token file for each HA, `gh` authentication); and per-step detail with commands, including the host command that runs `check_theme_ui` against the VDBT devcontainer HA and the `hab notification list` check after configuration changes.

### Known

- **`theme_review.md` 2.4.0 not yet applied**: steps 2 and 9 use the `LIVE_TARGET` parameter, which `theme_review.md` 2.3.0 does not have; the document header records the dependency.

### Verified

- **Markdown**: `Validate: This File` on `review_triage_process.md` (`1 step(s), 0 failed`).

## [1.4.3-dev6] - 2026-12-18 - Reference Sources & Docs: HA LCARS Added to Theme Review Tracker and DEVELOPMENT.md Synced

### Summary

`.notes/info/theme_overview.md` and `.notes/ref_themes/README.md` listed only `wessamlauf/homeassistant-frosted-glass-themes` and `TilmanGriesel/graphite` as live reference theme sources, omitting `th3jesta/ha-lcars`, and `docs/DEVELOPMENT.md` §7 still stated that only two authored files were tracked in `.ha/`. This entry adds `th3jesta/ha-lcars` to the theme review source tracker and updates `docs/DEVELOPMENT.md` §7 for `.ha/mock_camera.png`.

### Changed

- **Reference theme tracker (`.notes/info/theme_overview.md`, `.notes/ref_themes/README.md`)**: Added `th3jesta/ha-lcars` with baseline `2026-12-18` / `HA-LCARS-4.1.4` (`2026-12-05`) (not yet read by `theme_review.md`), and updated the live-repository list in `ref_themes/README.md` to match.
- **Tracked `.ha/` inventory (`docs/DEVELOPMENT.md`)**: Updated §7 from two to three tracked files to include `.ha/mock_camera.png` (`local_file` `file_path` for View 6 `camera.mock_camera`).

## [1.4.3-dev5] - 2026-12-18 - Test Fixtures & Dashboard: Energy Sensors, Price Helpers, and Expanded Card Coverage

### Summary

Following `[1.4.3-dev4]`, `.ha/mock_package.yaml` lacked `total_increasing` Energy Dashboard entities and tariff helpers to populate `/energy` history, and `.ha/ui-theme-test.yaml` did not cover Tile card `features`, `picture-glance`, `map`, `mini-graph-card`, `apexcharts-card`, or the `entity`/`template`/`light` Mushroom cards. This entry adds the Energy Dashboard mock sensors and price helpers, expands the test dashboard card coverage, and updates the `.notes/tasks/new_validation_options.md` prerequisite card list.

### Added

- **Energy Dashboard mock sensors (`.ha/mock_package.yaml`)**: Added 9 trigger-based `total_increasing` template sensors (5-minute `time_pattern`, `homeassistant` `start`, and `event_template_reloaded`) with time-of-day variation for grid consumption/return, solar production, battery charge/discharge, gas, water, office AC, and EV charger (`kWh` / `m³`).
- **Energy tariff helpers (`.ha/mock_package.yaml`)**: Added 4 `input_number` price/compensation helpers (`mock_electricity_import_price`, `mock_electricity_export_price`, `mock_gas_price`, `mock_water_price` in `EUR/kWh` and `EUR/m³`).
- **Expanded dashboard card coverage (`.ha/ui-theme-test.yaml`)**: Added Tile `features` (`light-brightness`, `cover-open-close`, `cover-position`, `target-temperature`) on View 0, plus `custom:mushroom-entity-card`, `custom:mushroom-template-card`, `custom:mushroom-light-card`, `custom:mini-graph-card`, `custom:apexcharts-card`, `picture-glance`, and `map` on View 5 (`Custom Cards & Media`).

### Changed

- **Follow-up task card list (`.notes/tasks/new_validation_options.md`)**: Added `mini-graph-card` and `apexcharts-card` to the VDBT devcontainer Marketplace prerequisite list.

### Verified

- **Static check & live UI run**: `python -m workbench.check_theme_static --root themes/very-dark-black-ha-theme` passed (`✔  Theme Static: PASSED`), `ui-theme-test.yaml` parsed as valid YAML, and `workbench.check_theme_ui` against `ha-beta-dev` checked `14` views (including `/energy`) and `553` cards with `0` console errors (reporting only the known `theme-test/5:button-card` `opaque_custom_card` finding).

## [1.4.3-dev4] - 2026-12-18 - Test Dashboard & Devcontainer Validation: View 6 Custom Cards, Synced Theme Checks, and Follow-Up Task

### Summary

Since `[1.4.3-dev3]`, `ui-theme-test.yaml` covered only core Home Assistant cards (Views 1–5) while Marketplace custom cards targeted by Section 20 `card-mod` rules and live weather/camera feeds remained untested, and VDBT's devcontainer skipped all theme-specific static and UI validation tasks. This entry records the View 6 (`Custom Cards & Media`) dashboard and media additions, the synced `Theme: Static Check` and `Theme: UI Check` devcontainer tasks, and the queued `new_validation_options.md` task for completing in-devcontainer verification and fixing the `button-card` selector.

### Added

- **View 6 custom-card & media test coverage (`.ha/ui-theme-test.yaml`, `.ha/mock_camera.png`, `.ha/mock_package.yaml`)**: Added View 6 (`Custom Cards & Media`) with a prerequisites guide card and test cards for `card-mod`, `mushroom`, `bubble-card`, `button-card`, `weather.met_no` (`met`), and `camera.mock_camera` (`local_file` backed by `.ha/mock_camera.png`); updated `mock_package.yaml` header notes.
- **Synced VDBT validation tasks (`.vscode/tasks.json`, `.workbench/check_theme_static.py`, `.workbench/check_report_staleness.py`, `.workbench/check_theme_ui.py`)**: Synced `Theme: Static Check` (validates `themes/*.yaml` variants, required tokens, `card-mod-theme` names, balanced CSS braces, and `.ha/` YAML into `.reports/theme_static.txt`) and `Theme: UI Check` (evaluates `.reports/theme_ui_check.txt` for verdict and 30d/45d staleness) into `Validate All` and `Fix and Validate All`.
- **Follow-up task (`.notes/tasks/new_validation_options.md`)**: Queued the VDBT-side verification and fix steps: install View 6 Marketplace cards and core integrations (`met`, `local_todo`, `local_file`) in VDBT's devcontainer, confirm `Theme: Static Check` and `Theme: UI Check` in `Validate All`, run host-side `workbench.check_theme_ui` directly against VDBT's HA, re-verify `.reports/theme_ui_check.txt` timestamp/target updates, and fix `:host(custom-button-card) ha-card` (`very_dark_black_ha_theme.yaml:482`) for `<button-card>`.

### Verified

- **Static theme check & preview UI run**: `python -m workbench.check_theme_static --root themes/very-dark-black-ha-theme` passed (`✔  Theme Static: PASSED`), and host-side `workbench.check_theme_ui` against `ha-beta-dev` (`13` views, `544` cards, `0` console errors) wrote `.reports/theme_ui_check.txt` isolating `opaque_custom_card` on `theme-test/5:button-card` (`rgb(0, 0, 0)`).

## [1.4.3-dev3] - 2026-12-16 - Test Fixture & Devcontainer Tooling: Weather Template Keys, Config Cleanup, and Ruff Skip Stubs

### Summary

Running the VDBT devcontainer and `Fix and Validate All` on Home Assistant `2026.12.2` surfaced a `lovelace: mode: storage` config error, a `deprecated_weather_template_options` repair in `.ha/mock_package.yaml`, and a `Suite Integrity` failure because `.vscode/tasks.json` did not write skip-stub reports for `Ruff Format Fix` and `Ruff Lint Fix` on theme repositories. Updating the test fixture, devcontainer config, and synced `.vscode/tasks.json` clears all startup repairs and brings `Fix and Validate All` to a clean pass.

### Fixed

- **Mock weather template keys (`.ha/mock_package.yaml`)**: Renamed the eight deprecated `*_template` options on `Mock Weather` (`condition_template` → `condition`, `temperature_template` → `temperature`, `humidity_template` → `humidity`, `pressure_template` → `pressure`, `wind_speed_template` → `wind_speed`, `wind_bearing_template` → `wind_bearing`, `visibility_template` → `visibility`, `dew_point_template` → `dew_point`), clearing the `2027.6.0` deprecation repair.
- **Devcontainer Lovelace config (`.devcontainer/.devconfig/configuration.yaml`, untracked)**: Removed the removed `mode: storage` key under `lovelace:` so `hab system config-check` passes cleanly on Home Assistant `2026.12.2+`.

### Changed

- **Theme skip stubs in synced tasks (`.vscode/tasks.json`)**: Synced updated `dev-workbench` task definitions so `Ruff: Format Fix (Auto-Repair)`, `Ruff: Check Fix (Auto-Repair Lint)`, and `Pre-commit: Fix + Check All` write `.reports/` skip-stub files on theme repositories.

### Verified

- **Devcontainer HA and full validation suite**: `hab system config-check` (`valid=True`), `hab repairs list` (`0` repairs), `home-assistant.log` (`0` errors, `0` warnings after restart), and `Fix and Validate All` (`Suite Integrity: PASSED`, `HA Check Config: PASSED`) all passed.

## [1.4.3-dev2] - 2026-12-16 - Compatibility, Docs & Tooling: HA 2026.12 Audit, README Updates, and Shared Validation Sync

### Summary

Since `[1.4.3-dev1]`, the repository accumulated an unrecorded Home Assistant `2026.12` frontend compatibility audit, `README.md` and social preview updates, and synced `dev-workbench` CI and validation changes. This entry reconciles all nine uncommitted working-tree files into `docs/changelog_local.md`.

### Documentation

- **HA `2026.12` compatibility audit (`docs/ha_compatibility.md`)**: Updated review date to `2026-12-02` and added `1.1.1` noting that frontend `2026.12` removes `mwc-list` components, `mdc-list-item-*` tokens remain for older HA versions, and new list items read `ha-color-fill-primary-quiet-resting` (already defined); no ledger change.
- **README and social preview (`README.md`, `.github/images/vdbt_social_preview.png`)**: Split Marketplace (`2026.11+`) vs HACS (`< 2026.11`) uninstall steps, added the GitHub star prompt, added the `Other Home Assistant Projects by PlayFaster` table and TOC entry, and added the `vdbt_social_preview.png` image asset.

### Changed

- **Synced validation suite and schemas (`.vscode/tasks.json`, `.validate/ha_manifest_schema.json`, `.validate/schema_timestamp.txt`, `.validate/version_matrix.json`)**: Synced shared `dev-workbench` task updates (cyan skip formatting and Pylint HA check tasks), updated `connectivity` notes in `ha_manifest_schema.json` (`hacs/integration #5705`), updated `schema_timestamp.txt` from `2026-11-13` to `2026-12-08`, and added `pylint` (`4.1.5`), `asteroid` (`4.3.4`), `pylint-per-file-ignores` (`4.0.0`), and `pylint-home-assistant` (`derived`) entries to `version_matrix.json`.

### Bumps

- **CI Bump**: Update shared `.github/workflows/validate.yaml` from `v2.0.18` (`3fa39cf5`) to `v2.0.21` (`377ce919`).
- **Validate Bump**: Update `ruff` from `0.17.4` to `0.17.6` (`.validate/version_matrix.json`, `.validate/pyproject_common.toml` `required-version`).
- **Validate Bump**: Update `zizmor` from `1.32.0` to `1.33.1` (`.validate/version_matrix.json`).
- **Validate Bump**: Update `check-jsonschema` from `0.39.0` to `0.40.0` (`.validate/version_matrix.json`).
- **Validate Bump**: Update `hypothesis` from `6.170.15` to `6.175.0` (`.validate/version_matrix.json`).
- **Validate Bump**: Update `mutmut` from `3.8.1` to `3.10.0` (`.validate/version_matrix.json`).

## [1.4.3-dev1] - 2026-11-14 - Docs & Changelogs: Line Citations, Orange Override Note, and Screenshot Scope Aligned

### Summary

Applies post-release documentation review fixes across `docs/CAPABILITIES.md`, `AGENTS.md`, `CHANGELOG.md`, and `docs/changelog_local.md` so line citations, Orange variant overrides, and `[1.4.2]` screenshot and summary wording match the repository state.

### Changed

- **`docs/CAPABILITIES.md` line citations**: Updated the Section B variant range from `19,540-615` to `19,545-615`, the `Black with Orange` `*acc_red` override citation from `568-571` to `584-587`, and the Section 20 `card-mod` hook citation from `450+` to `466+`.
- **`AGENTS.md` Orange override note**: Added `state-active-color` alongside `state-switch-active-color`, `state-plug-active-color`, and `state-binary_sensor-active-color` in the Section B Orange Red-override description.
- **`CHANGELOG.md` and `docs/changelog_local.md` `[1.4.2]` wording**: Renamed the `[1.4.2]` Summary bullet from `Fix missing dropdown visibility` to `Unknown picker contrast`, removed the unreferenced `Blue` preview mention from the theme-picker screenshots `Changed` bullet (retaining Green and Violet to match `README.md`), and updated `Document Audit Status` to `1.4.3-dev1..1.0.1`.

## [1.4.2] - 2026-11-14 - Release: Unknown Picker Contrast Fix and Marketplace Docs

### Summary

- **Unknown picker contrast**: Fixes dropdowns and action pickers (such as a renamed or deleted automation action) that previously showed light grey text on a near-white background.
- **Marketplace and HACS**: Updates the README for Home Assistant `2026.11` Marketplace (retaining HACS instructions for older versions) and refreshes the theme-picker screenshots for the redesigned Profile page.

### Fixed

- **Unknown picker field contrast** *(refines Danger/Warning Tag Fills, introduced in 1.3.7)*: Missing or unknown selections in picker fields (such as an unknown automation action) now render on a dark tinted surface instead of falling back to Home Assistant's pale light-mode background against light grey text. Added dark overrides for `ha-color-fill-warning-quiet-*`, `ha-color-fill-danger-quiet-*`, `ha-color-fill-success-quiet-*`, and their corresponding `ha-color-on-*-quiet` tokens.

### Added

- **Success semantic fills**: Added dark-mode `ha-color-fill-success-normal-*` and `ha-color-on-success-normal` overrides to match the existing danger and warning tag fills.

### Changed

- **Marketplace installation & alert example**: Updated `README.md` to lead with **Settings > Marketplace** on Home Assistant `2026.11+` while keeping HACS instructions for `< 2026.11`, and added `from: "off"` / `from: "on"` state guards to the `Visual Alert - Theme` automation example.
- **Theme-picker screenshots**: Updated the Green and Violet selection previews to show the new theme picker on the redesigned Home Assistant Profile page.

## [1.4.2-dev12] - 2026-11-14 - Docs, Screenshots & Test Fixture: README Fixes, Profile Picker Screenshots, and Broken-State Checker

### Summary

Added the disabled `theme_test_broken_checker` automation to `.ha/mock_package.yaml` and linked it from the `Broken` view in `.ha/ui-theme-test.yaml`, applied `readme_review` and `readme_automation_validate` fixes to `README.md`, and updated `.github/images/` theme-selection screenshots to reflect the redesigned Home Assistant Profile page and theme picker.

### Added

- **Broken-state checker automation (`.ha/mock_package.yaml`)**: Added `automation` (`id: theme_test_broken_checker`, `alias: "Theme Test — Broken State Checker"`, `initial_state: false`) with schema-valid triggers, conditions, and actions targeting non-existent entities, services (`non_existent.broken_service`), areas, and zones to exercise `<ha-picker-field unknown>` and warning/danger rows in the Visual Automation Editor.
- **Dashboard link (`.ha/ui-theme-test.yaml`)**: Linked `[Broken State Checker Automation](/config/automation/edit/theme_test_broken_checker)` inside the `Broken` view's manual checklist card.

### Changed

- **Theme-picker screenshots (`.github/images/`)**: Updated `vdbt_preview_theme_select_blue_1.png`, `vdbt_preview_theme_select_green.png`, and `vdbt_preview_theme_select_violet_2.png` to show the new Home Assistant theme picker on the redesigned Profile page (previous captures archived under `*_old*.png` and duplicate `.png.png` extension removed).

### Documentation

- **`README.md`**: Fixed mid-sentence capitalization (`click **Download**`), aligned US spelling (`initializing`), updated phrasing (`separate from`, `whenever the theme changes`), and added `from: "off"` / `from: "on"` transient-state guards to the `Visual Alert - Theme` example triggers.
- **`AGENTS.md`**: Replaced the bare `docker exec` tool examples and broad §2 exemption in `## Commands` with an explicit `python3 .workbench/run_task.py` instruction referencing `agent_conventions.md` §1–2 and clarifying that only the Python-specific commands in §2 do not apply.

### Verified

- **Test fixture & HA config**: `yamllint`, `npx prettier --check`, `hass --script check_config`, and `automation.reload` passed with `automation.theme_test_broken_state_checker` loaded as `off`.
- **README automations (`readme_automation_validate`, `Full` mode)**: All 3 README automations (`Set (Default) Theme at Startup`, `Startup Indicator - Theme`, `Visual Alert - Theme`) created via HAB API, reloaded, restarted cleanly (`20s`), and passed `hab repairs list`, read-back fidelity, and `automation.trigger` simulation with zero errors.

---

## [1.4.2-dev11] - 2026-11-14 - Theme & Test Dashboard: Quiet Status Fills and Broken View Added

### Summary

Fixed unreadable light-grey-on-cream unknown-selection fields in `<ha-picker-field>` (such as unknown automation actions in HA `2026.10`–`2026.11`) by adding dark `-quiet-*` and `success` semantic fill tokens to `themes/very_dark_black_ha_theme.yaml`, and added a fifth `Broken` view to `.ha/ui-theme-test.yaml` covering error cards, missing entities, unavailable controls, and manual editor checks.

### Fixed

- **Unknown picker field contrast (`themes/very_dark_black_ha_theme.yaml`)**: Added dark-mode `ha-color-fill-{danger,warning,success}-quiet-{resting,hover,active}` (`0.08` / `0.15` / `0.08` over `token-rgb-{red,orange,green}`) and `ha-color-on-{danger,warning,success}-quiet` (`var(--md-sys-color-{error,warning,success})`) overrides in Section 15 so `:host([unknown]) .field` in `<ha-picker-field>` no longer falls back to HA's light-mode `--ha-color-orange-95` (`#fff0e4`) against `#e1e1e1` text.

### Added

- **Success semantic fills (`themes/very_dark_black_ha_theme.yaml`)**: Added `ha-color-fill-success-normal-{resting,hover,active}` (`0.15` / `0.22` / `0.28` over `token-rgb-green`) and `ha-color-on-success-normal` (`var(--md-sys-color-success)`) to Section 15, and updated the Section 1b `token-rgb-*` comment to note `green` as an internal consumer.
- **Fifth `Broken` view (`.ha/ui-theme-test.yaml`)**: Added `Broken` (`path: broken`, `type: sections`) with `hui-error-card` / invalid-config cards, missing entities across 18 domains and standalone cards (`tile`, `entity`, `button`, `gauge`, `thermostat`, `media-control`, `alarm-panel`, `weather-forecast`, `history-graph`, `statistics-graph`), `unavailable` controls and problem alerts, and a manual editor/dialog checklist for `<ha-picker-field unknown>` and `-quiet-*` automation states.

### Documentation

- **`AGENTS.md`**: Updated `.ha/ui-theme-test.yaml` references from 4 views (`sections × 3, masonry × 1`) to 5 views (`sections × 4, masonry × 1`).

### Verified

- **Theme YAML & Live HA (`2026.11.1`)**: `npx prettier --check`, `yamllint`, and `yaml.safe_load` trailing-comma check passed on `themes/very_dark_black_ha_theme.yaml`; `frontend.reload_themes` (`200`) and WebSocket `frontend/get_themes` confirmed the new tokens on `Black with Orange`.
- **Dashboard YAML & Live HA (`2026.11.1`)**: `npx prettier --check` and `yamllint` passed on `.ha/ui-theme-test.yaml`; WebSocket `lovelace/config` (`theme-test`) loaded all five views (`Controls & States`, `Data & Themes`, `Theme Test`, `Compare`, `Broken`).

---

## [1.4.2-dev10] - 2026-11-14 - Docs & Changelog: Marketplace Migration and Format Alignment

### Summary

Updated `README.md` to lead with Home Assistant Marketplace while preserving HACS fallback instructions for HA `< 2026.11`, and aligned `AGENTS.md`, `CHANGELOG.md`, `docs/CAPABILITIES.md`, and `docs/changelog_local.md` with current repository structure and `changelog_format.md` rules. No theme YAML or styling changes.

### Documentation

- **`README.md`**: Updated header badges, `my.home-assistant.io` redirect links (`marketplace_repository`), installation/update/removal steps, and `card-mod` prerequisite wording to lead with **Settings > Marketplace** while keeping **HACS** fallback references for HA `< 2026.11`.
- **`AGENTS.md`**: Added `README.md`, `pyproject.toml`, `.prettierignore`, `.validate/`, `.vscode/`, and `.github/workflows/validate.yaml` to the Project Structure tree; updated the Validation Tasks table (`JSON: Verify All Files`, `Prettier: Check (View Only)`, `Validate Fast (Docs & Style)`); and updated the trailing-comma YAML verification snippet.
- **`CHANGELOG.md`**: Aligned `1.4.0` title/ToC (`Eleven Theme Variants`), `1.4.0` variant count (`10 accent colors (11 variants total)`), `1.3.5` summary (`CF-201`), `1.3.7` tooltip punctuation, and `## Format` heading level (`H2`).
- **`docs/CAPABILITIES.md`**: Updated line-range references in Sections 3.2 and 3.3, updated `.ha/` test-dashboard paths in Section 5.2, added the `1.4.2-dev9` lifecycle entry, and updated the audit footer to `1.4.2-dev9`.
- **`docs/changelog_local.md`**: Grouped Python/test `Validate Bump` bullets under `1.4.2-dev8`, aligned `1.4.0` ToC title, replaced non-standard `Rejected` / `Design rationale` headings with `Declined` / `Notes`, fixed minor historical typos (`hover`, `tasks.json`, `symlinked`), and updated `## Document Audit Status`.

---

## [1.4.2-dev9] - 2026-11-13 - Docs & Notes: Capabilities Dossier Added and .notes Reorganized

### Summary

Created the project's capabilities dossier (`docs/CAPABILITIES.md`), audited and reorganized `.notes/` file placement, refreshed `.notes/proj_structure.md`, and updated `AGENTS.md` to list all current `docs/` references. No theme YAML or styling changes.

### Documentation

- **`docs/CAPABILITIES.md`**: Created the theme capabilities dossier covering `1.0.1`–`1.4.2-dev8` across 5 domains (`capabilities_build.md`).
- **`.notes/` File Audit & Structure**: Audited `.notes/` (`proj_file_audit`), initialized `file_placement_decisions.json`, moved `hacs_release.md` and `repo_note.md` to `.notes/info/`, moved research notes out of `.notes/issues/` into `.notes/info/token_research/` and `.notes/info/theme_switching/`, moved four token-probe scripts into `.notes/local_only/probes/`, deleted empty `code_review_20260503_2.md`, updated inbound/outbound links, and refreshed `.notes/proj_structure.md` (`v1.0.10`).
- **`AGENTS.md`**: Added `docs/CAPABILITIES.md`, `docs/change_ref_ha_v2026_8.md`, and `docs/ha_compatibility.md` to the `## Project Structure` file tree.

---

## [1.4.2-dev8] - 2026-11-13 - Tooling & Docs: Shared CI, Validation Suite Tasks, and Schemas Synced

### Summary

Synchronized shared validation tooling, CI workflow pins, and project configuration from `dev-workbench` (`v302`–`v316`), and updated `AGENTS.md`, `README.md`, and `docs/DEVELOPMENT.md`. These updates align host and devcontainer validation suite names, move `JSON: Verify All Files` to draft-correct schema checking, align Ruff rules with Home Assistant core, and replace the retired `pytest-homeassistant-custom-component` harness in the shared version matrix. No theme YAML or styling changes.

### Bumps

- **Shared CI**: Bump `.github` Shared CI Validation via SHA from `v2.0.10` to `v2.0.18` in `.github/workflows/validate.yaml`.
- **Validate Bump**: Update `ruff` from `0.16.1` to `0.17.4` in `.validate/version_matrix.json`.
- **Validate Bump**: Update `zizmor` from `1.29.0` to `1.32.0` in `.validate/version_matrix.json`.
- **Validate Bump**: Update `check-jsonschema` from `0.38.0` to `0.39.0` in `.validate/version_matrix.json`.
- **Shared CI Bumps (Python/Test Tools — Do Not Affect This Theme Project)**:
  - **Validate Bump**: Update `mypy` from `2.3.0` to `2.4.1` in `.validate/version_matrix.json`.
  - **Validate Bump**: Replace `pytest-homeassistant-custom-component` (`0.13.355`) and `python-typing-update` (`0.8.1`) with unversioned `pytest-homeassistant` (`derived`), and add `homeassistant` (`stable`), `hypothesis` (`6.170.15`), and `mutmut` (`3.8.1`) in `.validate/version_matrix.json` — `PHACC` cannot be imported on Home Assistant 2026.11 and is retired upstream, so the matrix tracks `pytest-homeassistant` (versioned with HA) instead.

### Changed

- **VS Code Tasks (`.vscode/tasks.json`)**: Synced validation suite alignment from `dev-workbench` (`v306`, `v316`):
  - **Unified suite names**: Replaced `Fix All` and `Validate Docs` with `Fix All Fast` (adds ten fast checks after fixers) and `Validate Fast (Docs & Style)` so host and devcontainer tasks share one name per role; `Complexity: Check McCabe` stays outside fast suites because it writes `docs/project_complexity.md` and would dirty `git status`.
  - **Draft-correct JSON validation**: `JSON: Verify All Files` now runs `jq empty` on tracked JSON files for syntax and `check-jsonschema --check-metaschema` on `.validate/ha_manifest_schema.json` and `.validate/hacs_schema.json` against their declared `$schema`, resolving false failures against the 2020-12 metaschema on draft-07 `lorawan` pairs and data files using schema-keyword names.
  - **Added shared checks**: Added `Env: Check Task Sync Drift`, `Manifest: Verify Version`, and `Zizmor: Fix (Safe Auto-Fix)` with `--pedantic`.
- **Shared Ruff & Tooling Configs (`.validate/pyproject_common.toml`, `pyproject.toml`)**: Aligned shared Ruff rules with Home Assistant core where doing so does not raise the HACS minimum version (`2025.2.0`): set `required-version = ">=0.17.4"` so older Ruff binaries refuse to run with mismatched rules, enabled `C` (McCabe), `ICN002`, and `PLC0415` enforcement outside tests (`v310`), and added `[project]` (`requires-python = ">=3.13"`) plus expanded `codespell` skip paths in `pyproject.toml`.
- **Manifest Schemas (`.validate/ha_manifest_schema.json`, `.validate/hacs_schema.json`, `.validate/schema_timestamp.txt`)**: Updated to `2026-11-13` (`v312`) — added optional `categories`, `connectivity`, and `lorawan` keys to `ha_manifest_schema.json` using regex patterns rather than hardcoded value lists so core renames do not break local validation, and set `additionalProperties: false` in `hacs_schema.json` to match HACS's `extra=vol.PREVENT_EXTRA`.
- **Formatting & Ignore Files (`.validate/.prettierrc.json`, `.gitignore`, `.prettierignore`)**: Synced `.prettierrc.json` and added `.prettierignore` at the project root so Prettier runs skip Markdown (owned by `markdownlint`); added `.coverage.*`, `.hypothesis/`, `.mdbase/`, `.scratch_*`, and `.agents/` to `.gitignore`.

### Documentation

- **`AGENTS.md`**: Updated `Fix All` to `Fix All Fast` (`v309`), documented the neutral `–` summary marker so skipped Python tasks are distinguishable from tasks that did not run, and added a pointer to `agent_conventions.md` §2 for headless task execution.
- **`CHANGELOG.md`**: Aligned all 14 historical release entries (`1.4.1`–`1.0.1`) with `changelog_format.md` — added `### Summary` blocks, `### Highlights` on feature releases (`1.4.0`, `1.3.3`, `1.3.1`), lineage tags, and `### Under the hood` milestones.
- **`docs/changelog_local.md`**: Added the canonical `> [!IMPORTANT] Authoring Rules for AI Agents & Maintainers` callout block and `## Document Audit Status` footer, and standardized entry headers (`CF-101`) and bullet lead-ins (`CF-202`) across `1.4.2-dev8..1.0.1`.
- **`README.md`**: Added a space after `/` in the `Known Limitations / What's Missing?` heading and Table of Contents link.
- **`docs/DEVELOPMENT.md`**: Added `## Version Control` table initialized at `1.5.0` (`2026-10-26`).

---

## [1.4.2-dev7] - 2026-11-02 - Docs: Home Assistant Compatibility Dossier Added

### Summary

Created `docs/ha_compatibility.md` aligning the theme project with the shared Home Assistant compatibility register and version matrix workflow.

### Documentation

- **[Compatibility Dossier]**: Added `docs/ha_compatibility.md` declaring the `2022.11.0` baseline floor, CSS custom variables tracking, and alignment with `ha_compat_findings_register.md`.

---

## [1.4.2-dev6] - 2026-09-23 - AGENTS.md: Junction Links Converted to Inline Code

### Summary

`AGENTS.md` aligned with the updated `agents_md_index.md` specification: junction paths are no longer written as markdown links. No code changes.

### Changed

- **Junction links**: 7 markdown links to `.shared/` converted to inline code. `AGENTS.md` is committed to the public repository, where the junction does not exist, so the links were broken for GitHub readers.

### Notes

- **Source**: `agents_md_align` run of 2026-09-23 (`shared/SharedNotes/prompts/prompt_run_logs/agents_md_align/agents_md_align_20260923_1638.md`).

## [1.4.2-dev5] - 2026-08-14 - Tooling & Docs: Zizmor and JSONSchema Bumps; AGENTS.md Linting Note; CHANGELOG Tone

### Bumps

- **Validate Bump**: Update `zizmor` from 1.28.0 to 1.29.0
- **Validate Bump**: Update `check-jsonschema` from 0.37.4 to 0.38.0
- **Shared CI Bumps That Do Not Affect This Project**:
  - **Validate Bump**: Update `mypy` from 2.1.0 to 2.3.0
  - **Validate Bump**: Bumped PHACC `pytest-homeassistant-custom-component` from 0.13.354 to 0.13.355

### Changed

- **`AGENTS.md`**: Added note about different linting for `.notes` and `.shared`.
- **`CHANGELOG.md`**: Rewrote some entries for clarity and tone.

## [1.4.2-dev4] - 2026-08-07 - Test Dashboard: HA 2026.8 color: state Migration

### Changed

- **`color: state`**: HA 2026.8 Changes to `color: state` from `state_color: true` in dashboards. Updated `ui-theme-test.yaml` to reflect this.

## [1.4.2-dev3] - 2026-08-07 - Compatibility: HA 2026.8 Frontend Blog Review Recorded

### Changed

- **HA 2026.8 Frontend Review**: No theme-relevant changes documented in the 2026.8 Frontend change blog; created `docs/change_ref_ha_v2026_8.md` to record the review.

## [1.4.2-dev2] - 2026-08-07 - Tooling & Docs: Shared CI v2.0.10 Bump; US Spelling and Git-Safety Clarifications

### Bumps

- **Shared CI**: Bump `.github` Shared CI Validation via SHA from v2.0.9 to v2.0.10
- **Shared CI Bumps That Do Not Affect This Project**:
  - **Validate Bump**: Update `ruff` from 0.16.0 to 0.16.1
  - **Validate Bump**: Bumped PHACC `pytest-homeassistant-custom-component` from 0.13.351 to 0.13.354

### Changed

- **Shared Sync Do Not Edit**: Added comments to several of the shared sync files to clarify they were shared and not to be edited locally.
- **AGENTS.md Git Safety**: Updated `AGENTS.md` to clarify strict rules restricting write git commands.
- **US UK Spelling**: Updated spelling to US standard (z vs s, color vs colour etc), to match HA standard.
- **Tools not Dev Tools**: Changed References to "Developer Tools" to "Tools" to align with HA 2026.8+
- **Shared CI Changes That Do Not Affect This Project**:
  - **Ruff Rules**: Updated `ruff` rules via shared CI to match latest HA exclusions and inclusions.
  - **PyTest Branch Coverage**: Added branch coverage to existing PyTest line coverage measurement via shared sync `tasks.json`.
  - **`mutmut`**: Added `mutmut` via shared Dockerfile base image for Mutation Testing and added its task to `tasks.json` via shared sync.

## [1.4.2-dev1] - 2026-08-03 - Documentation: Minor README and AGENTS.md Updates

### Changed

- **Documentation**: Minor updates to `README.md` and `AGENTS.md`.

## [1.4.1] - 2026-08-02 - Visible Controls on the No-Accent Theme

### Summary

- Fixes washed-out controls on **Black with White**, the no-accent variant. A switch that was on showed only a faint outline with no fill, making it hard to tell apart from one that was off.
- The ten accent variants — Blue, Cyan, Emerald, Green, Indigo, Orange, Pink, Red, Silver, Violet — are unchanged.

### Fixed

- **Switched-on controls were barely visible on Black with White**: because that variant deliberately has no accent color, a group of controls had no color to fall back on and drew with no fill at all — an active switch showed only a thin near-white outline. Switches now render a filled grey track and thumb, clearly distinct from the off state. The same missing-fallback problem affected other accent-driven tokens, which previously resolved to nothing and now resolve to grey: `ha-switch-checked-*` (seven tokens), the `ha-color-primary-05`–`95` scale, `state-icon-color`, `sidebar-selected-icon-color`, `mdc-theme-primary`, `input-outlined-hover-border-color` and `ha-color-form-outline-hover`.

## [1.4.1-dev9] - 2026-08-02 - Theme Review Process; YAML Quoting Rule; Token Documentation

Documentation and process only — no change to `very_dark_black_ha_theme.yaml`. Implements the agreed items from `.notes/theme_review/20260802/further_changes_20260802.md`.

### Added

- **Critical Rule 7 — quote any value containing `#`** (`AGENTS.md`): in YAML an unquoted value ends at a space followed by `#`. `ha-color-primary-05: hsl(from var(--primary-color, #aaaaaa) …)` loads as `hsl(from var(--primary-color,` — broken CSS on every theme in the file. This fault occurred during dev8 and truncated 20 tokens before it was caught.
- **`#` truncation detection** (`AGENTS.md`, YAML Standards): `yamllint` flags it as `missing starting space in comment`, one per affected line. Documented that it is a **warning, not an error** — so a broken file still passes CI — and that `codespell` cannot detect it. Includes a `yaml.safe_load` one-liner to confirm a value survived parsing.
- **Token sweep step** (`theme_review.md`, new step 6): run `sweep_consumers.py` and `token_drift_scan.py` after every HA minor upgrade, with the three-way `not_consumed` / `with_fallback` / `no_fallback` classification and a warning that a `with_fallback` chain can still fail if the fallback target is itself dead. This is the check that would have caught the `ha-switch-checked-*` gap three releases earlier.
- **Report output requirement** (`theme_review.md`): reviews are written to `.notes\theme_review\theme_review_YYYYMMDD_HHMM.md` — flat, no dated sub-folder, since `.notes\` is a junction and the `_HHMM` suffix already guarantees uniqueness. Never overwrite; a re-run names the file it follows.

### Changed

- **HA compatibility table** (`AGENTS.md`): added 2026.7 and 2026.8 rows. 2026.8 introduces `ha-bottom-sheet-*` tokens; `paper-item-icon-color` and `state-icon-active-color` are no longer referenced by the frontend. Verified against 2026.8.0b3.
- **Icon token hierarchy** (`AGENTS.md`): `state-icon-color` marked as the only one of the three still referenced on 2026.8; the other two are legacy, retained for older HA. Notes that per-domain colors are built at runtime as `--state-<domain>-<state>-color`, so a literal grep finding nothing does not mean a token is unused.
- **`theme_review.md` — measure first, explain second**: the guide previously led with static bundle analysis, written for a tool without browser access. Bundle source shows which tokens exist, never what a component paints, because parent inline styles and `:host` declarations both outrank an inherited theme value. Findings must now be graded measured or inferred.
- **`theme_review.md` — `"mode"` is mandatory** on `frontend.set_theme`, plus a `document.documentElement.__themes.cacheKey` confirmation step. A dark-mode-specific default outranks the general default, so the call reports `success` while changing nothing.
- **`theme_review.md` — reporting template** rewritten to numbered findings carrying evidence, grade, recommendation and a status line updated as work proceeds. Fix-path wording corrected from the superseded three-section / `black_surfaces` architecture to the current two-section layout.
- **HAB command table** (`.shared/dev_std/agent_conventions.md`): the log row was listed as `log`, which does not exist. Corrected to `system logs` (`-n N`, default 100). Notes it returns the error log, not the full `home-assistant.log`. Shared file — the fix applies to all five projects.
- **`invisible_elements.md`**: marked as a historical record. It describes the superseded three-section layout with `Black (Background Only)` / `Black (Standard)` and nine variants; the current file is two sections with ten accent variants.

### Declined

- **Web Awesome system token shim** (`wa-color-*`, `wa-form-control-*`): the sweep found no `wa-*` token resolving to empty on `Black with White`. With no observed defect, the risk of overriding low-level design-system tokens at `:root` — affecting third-party cards, popovers and dialogs — is the deciding factor.

### Deferred

- **Moving the review scripts to a tracked `scripts/` folder**: agreed but not scheduled. The project runs no Python tooling (no `[tool.ruff]` config, no `tests/`, and both `tasks.json` and CI skip Python via `project.category = theme`), so the scripts would arrive unlinted and untested. Scoped in `.notes/theme_review/20260802/script_relocation_20260802.md`.

## [1.4.1-dev8] - 2026-08-02 - Primary Color Scale & Control Fallbacks; Subtitle Accent Docs

### Fixed

- **Primary Color Scale & Fallbacks Quoting**: Enclosed all 20 `var(--primary-color, #aaaaaa)` fallback values in double quotes across Section 4 and Section 12 (primary color scale `ha-color-primary-05` through `ha-color-primary-95`) to prevent YAML inline comment truncation (`#aaaaaa)`).
- **Web Awesome Switch & Form Outline Tokens**: Added `"var(--primary-color, #aaaaaa)"` fallbacks to 5 direct switch tokens (`ha-switch-checked-thumb-background-color`, `ha-switch-checked-thumb-background-color-hover`, `ha-switch-checked-border-color`, `ha-switch-checked-thumb-border-color`, `ha-switch-checked-thumb-border-color-hover`) in Section 16 and `ha-color-form-outline-hover` in Section 19.
- **Secondary Control Tokens**: Added `"var(--primary-color, #aaaaaa)"` fallbacks to `state-icon-color`, `sidebar-selected-icon-color`, `mdc-theme-primary`, `paper-item-icon-color`, `state-icon-active-color`, `sidebar-selected-text-color`, `paper-item-icon-active-color`, `sl-color-primary-base`, `mdc-ripple-color`, and `input-outlined-hover-border-color`.

### Changed

- **Documentation**: Updated Section 4b comments in `very_dark_black_ha_theme.yaml` and `AGENTS.md` to document `ha-heading-card-subtitle-color: var(--primary-color)` as active by design. Appended complete audit analysis into `.notes/issues/base_theme_issues/black_with_white_visibility_changes_20260802.md`.

## [1.4.1-dev7] - 2026-08-02 - Shared CI Bump to v2.0.9

### Bumps

- **Shared CI**: Bump `.github` Shared CI Validation via SHA from v2.0.8 to v2.0.9

## [1.4.1-dev6] - 2026-08-02 - README Documentation Accuracy; Changelog ToC Added

### Changed

- **README**: Updated to add *Documentation Accuracy* section, standard now across all project README files. **`changelog_local` ToC**: Added Table of Contents to `changelog_local` (top-of-file) and to end of `CHANGELOG`.

### Bumps

- **Shared CI**: Bump `.github` Shared CI Validation via SHA from v2.0.7 to v2.0.8
- **Validate Bump**: Update `zizmor` from 1.25.2 to 1.28.0
- **Shared CI Bumps (No Project Impact)**:
  - **Validate Bump**: Update `ruff` from 0.15.22 to 0.16.0
  - **Validate Bump**: Bumped PHACC `pytest-homeassistant-custom-component` from 0.13.348 to 0.13.351
- **`tasks.json`**: Added a new hardware checks section to tasks.json, for local hardware validation.

## [1.4.1-dev5] - 2026-07-26 - Ruff Bump 0.15.21 → 0.15.22

### Bumps

- **Shared CI Bumps (No Project Impact)**:
  - **Validate Bump**: Update `ruff` from 0.15.21 to 0.15.22

## [1.4.1-dev4] - 2026-07-26 - README Logo and Collapsible Sections; AGENTS Synced

### Changed

- **Logo**: Added a logo to the top of `README` file. Themes in HA don't have icons or logos, unlike integrations. This is just for branding and visibility in the `README`.
- **Readme**: Updated the readme with collapsible sections, similar to other PlayFaster README files.
- **AGENTS**: Updated AGENTS.md to sync with Readme and in-line with current theme behavior.

### Bumps

- **Shared .github CI Validation**: Bump .github Shared CI Validation via SHA from v2.0.5 to v2.0.6
- **Validate Bump**: Update `codespell` from 2.42 to 2.43
- **Shared CI Bumps (No Project Impact)**:
  - **Validate Bump**: Bumped PHACC `pytest-homeassistant-custom-component` from 0.13.346 to 0.13.348
  - **Validate Bump**: Update `ruff` from 0.15.20 to 0.15.21

## [1.4.1-dev3] - 2026-07-12 - Codespell Alignment Across Docs

### Changed

- **Docs Formats**: Codespell alignment, words like behavior and color etc.

## [1.4.1-dev2] - 2026-07-12 - PHACC Bump; Codespell Alignment

### Bumps

- **Shared CI Bumps (No Project Impact)**:
  - **Validate Bump**: Bumped PHACC `pytest-homeassistant-custom-component` from 0.13.345 to 0.13.346

### Changed

- **Formats**: Codespell alignment, words like behavior and color etc.

## [1.4.1-dev1] - 2026-07-06 - Shared CI v2.0.6; Ruff and IQS Checks Extended

### Bumps

- **Shared .github CI Validation**: Bump .github Shared CI Validation via SHA from v2.0.5 to v2.0.6

### Changed

- **Shared Local CI**: These do **NOT** impact this VDB Theme project (ruff = python), but because the CI is shared the files come across.
  - **Ruff Checks Extended**: As of shared CI Dev-workbench v2.2.1, Ruff checks have been extended to align with Home Assistant. This involves INcluding a wide range of checks and then EXcluding several items because of the wider range. In this project, that lead to 17 issues to be addressed.
  - **IQS Validation**: `dev-workbench` script `iqs_static_check.py` added via `tasks.json` now checks for Home Assistant Integration Quality Scale ( IQS ) compliance to 7 basic IQS rules.

## [1.4.0] - 2026-07-04 - Release - Eleven Theme Variants; Violet and Pink Renamed

### Summary

- Expands the theme from 8 to 10 accent colors (11 variants total) — adding Blue and Emerald, and renaming/re-hueing Purple → Violet and Fuchsia → Pink — alongside a large amount of under-the-hood token and structural work.

### Added

- **Two new accent variants — Blue and Emerald**, bringing the picker to 11 selectable themes.
- **Lock entity colors**: lock states now follow the theme's accent/neutral scheme (locked = accent, unlocked/transitional = muted grey, jammed = red) instead of HA's fixed green/red.
- **Inline code contrast**: inline code text color is now set for readability on the dark code background.
- **Code editor surface**: the YAML/automation/template editor now uses a pure-black background instead of a lighter default panel.

### Changed

- **"Black with Purple" → "Black with Violet"**: renamed and shifted bluer (`#9c27b0` → `#7c3aed`) for clearer separation in the picker.
- **"Black with Fuchsia" → "Black with Pink"**: renamed and shifted to true pink (`#ff00ff` → `#ec4899`). Old `var(--purple-color)` / `var(--fuchsia-color)` references remain available for backward compatibility.
- **Card title/header color** is now themeable via `ha-card-header-color` (white remains the default).

## [1.4.0-dev9] - 2026-07-04 - Neutral Ramp: Single-Source Neutral Tokens

### Summary

- **Neutral color consolidation**: Repeated neutral hex literals (whites, greys, surfaces, borders) were consolidated into a single-source **Neutral Ramp** (new Section 1c). Each canonical neutral is now defined once as a keyed token that doubles as both a CSS custom property (`--token-neutral-*`, reachable from card-mod) and a YAML anchor (parse-time reuse). Purely a refactor — every existing key resolves to its exact previous value; verified by an anchor-resolution diff across all 11 themes (only the two card-mod blocks changed, as intended).

### Added

- **Section 1c — Neutral Ramp**: Ten keyed tokens as the single source for repeated neutrals — `token-neutral-white` `#ffffff`, `-black` `#000000`, `-deep` `#050505`, `-surface` `#0a0a0a`, `-hover` `#151515`, `-border` `#1a1a1a`, `-line-strong` `#333333`, `-line-medium` `#444444`, `-line-soft` `#666666`, `-outline` `#606060`. Legacy anchor names (`base_black`, `base_surface`, `base_border`, `acc_charcoal`, `acc_graphite`, `acc_medium`) were retained on these definitions so every existing `*alias` keeps resolving; the anchor *definition sites* simply moved up into 1c. Follows the existing `token-rgb-*` / `token-size-radius-*` convention. `token-neutral-white` is kept deliberately separate from `primary-text-color` (`#e1e1e1`): white = max-contrast emphasis, `#e1e1e1` = body.

### Changed

- **Option A — `#ffffff` consolidated**: 17 standalone `#ffffff` YAML values now alias `*base_white` (`token-neutral-white`). `var(..., #ffffff)` fallbacks and comment references left untouched.
- **Option B — anchor stragglers**: ~11 literals that duplicated an existing anchor's value (`#000000`, `#0a0a0a`, `#1a1a1a`, `#333333`, `#444444`, `#666666`) swapped to their anchors, eliminating "same color, two forms" drift.
- **Option C — new neutral anchors**: repeated-but-unnamed `#151515` (control hover ×3), `#606060` (input outline ×3), and `#050505` (deep panel) given anchors and aliased.
- **Option D — card-mod de-literalized**: the 5 hard hex literals inside the card-mod blocks (`#333333` scrollbar ×2, `#050505` data-table header, `#ffffff` more-info dialog ×2) now read from the Neutral Ramp via `var(--token-neutral-*, <literal>)`, each keeping its original hex as a fallback. This is the first time a card-mod block references a *theme-defined* token (previously only native HA tokens), extending the established `token-*`-as-CSS-var pattern.

### Notes

- **Zero visual change intended**: all swaps are value-identical. Guarded by a resolved-value diff (Python anchor resolution) confirming all 307 keys × 11 themes are unchanged except the two card-mod strings. The card-mod `var()` references carry literal fallbacks, so rendering is safe even if a token were ever unset.
- **Deliberately left as literals**: the 9 `var(--primary-color, #aaaaaa)` fallbacks (inert — primary-color is never unset); one-off singletons (`#1e1e1e`, `#2a2a2a`, `#888888`, `#f5f5f5`, `#222222`, badge and graph hues); and `#e0e0e0` on `ha-color-surface-lower-inverted` (not aliased to the `acc_silver` accent — same hex, different semantic role).

### Documentation

- **AGENTS.md**: Documented the Section 1c Neutral Ramp (single-source token/anchor dual mechanism) and its rules under Theme File Architecture; noted that `card-mod` referencing theme-defined `--token-neutral-*` tokens (with literal fallback) is now a sanctioned pattern; added a guardrail that the Section 4b accent-emphasis block and Section 13b lock states are intentional opt-ins (not dead code); corrected the stale YAML-standards block (project `.yamllint` disables `document-start` and `line-length`); bumped the file-size note (~540 → ~600 lines).
- **docs/DEVELOPMENT.md**: Corrected §1 YAML standards to match `.validate/.yamllint` (no `---`, no line-length limit); added a "Single-Source Neutral Tokens (Neutral Ramp)" subsection under §4 explaining the anchor-vs-keyed-token distinction, why only keyed tokens reach `card-mod`, and the anchor-resolution diff used to verify zero-drift refactors.
- **README.md**: No content change for the consolidation (internal) or the accent-emphasis opt-in (requires editing the YAML) — neither affects user-facing install/usage docs. Separately fixed a broken anchor link: the "Startup Indicator" heading (line 178) used a VS16 compound emoji (`⏱️` = U+23F1 + U+FE0F), whose invisible variation selector broke the Table/TOC anchor match; swapped to a single-codepoint always-color emoji (`⏳` U+23F3), per the DEVELOPMENT.md §9 / AGENTS.md §9 convention.

## [1.4.0-dev8] - 2026-07-04 - Optional Accent Emphasis, Section 4b

### Summary

- **Optional accent emphasis**: Added a commented-out, opt-in block (new Section 4b) exposing emphasis-text tokens that can route the accent onto titles/headers — extending the theme's "white carries the body, accent pops on icons/controls" philosophy to text hierarchy. Default rendering is unchanged.

### Added

- **Section 4b — Optional Accent Emphasis (opt-in, all commented out)**: Verified-native tokens users can uncomment to accent emphasis text — `ha-heading-card-title-color` (section/heading-card title, default `--primary-text-color`), `ha-heading-card-subtitle-color` (default `--secondary-text-color`), and `ha-card-header-color` (standard card titles, default `#ffffff`). Each documented with its live default and caveats. The heading-card icon was intentionally omitted — it already inherits the accent via `state-icon-color`.

### Changed

- **Card-header accent hook made live**: The Section 20 `card-mod-card` `.card-header` rule changed from a hard `color: #ffffff !important` to `color: var(--ha-card-header-color, #ffffff) !important`, and `paper-card-header-color` now mirrors the same var-with-fallback. White remains the default; this makes the optional `ha-card-header-color` accent token in Section 4b actually take effect (previously the `!important` would have silently overridden it) across both modern and legacy header paths.

### Notes

- **Re-scoped from dev7**: `ha-heading-card-title-color` was initially set aside as a no-op (its default already resolves to `--primary-text-color`). It now lives in the Section 4b opt-in block set to `var(--primary-color)` — as an accent choice rather than a default, which is where it adds value.

## [1.4.0-dev7] - 2026-07-04 - Four Tokens Adopted From ha-lcars; Lock State Colors

### Summary

- **LCARS Theme**: Reviewed the ha-lcars theme for useful features, and identified four. All keys added to the `&base_logic` anchor, so every accent variant inherits them.

### Added

- **`markdown-code-text-color`** (`var(--primary-text-color)`): Pairs with the existing `markdown-code-background-color`. Without it, inline-code text fell back to a default that risked low contrast on the `#0a0a0a` code fill.
- **`code-editor-background-color`** (`#000000`): CodeMirror surface (YAML/automation/template editors) does not follow card backgrounds natively, leaving a lighter panel on pure black.
- **`disabled-text-color`** (`rgba(155, 155, 155, 0.5)`): Legacy token still driving disabled labels in older component paths that predate `ha-color-on-disabled-normal`. Kept literal to match the existing disabled ink value.
- **Lock state colors** (new Section 13b): `state-lock-locked-color` → `var(--primary-color)`, `state-lock-unlocked-color` / `-locking-color` / `-unlocking-color` / `-open-color` → `var(--secondary-text-color)`, `state-lock-jammed-color` → `#f44336`. HA defaults these to fixed green/red hues that clash with the monochrome accent scheme; mapped to the theme's own active (accent) / inactive (muted grey) / danger (red) pattern.

### Notes

- **Deliberately skipped**: `state-climate-*-color` (HA's heat=orange/cool=blue conventions aid usability); `table-header-background-color` (verified against HA frontend `dev` — not a real variable, HA never reads it, so it cannot replace the existing data-table-header card-mod which also sets the `#050505` shade and border-bottom).

## [1.4.0-dev6] - 2026-07-04 - README Aligned With the Integration Projects

### Changed

- **Documentation**: Updated the README to align with the ZTE/Huawei/WiFI Project README files.

## [1.4.0-dev5] - 2026-07-04 - Ruff and PHACC Bumps

### Bumps

- **Unused Bumps**: These utilities are not used in the VDB Theme but are used by the shared CI Validation
  - **Validate Bump**: Update `ruff` to 0.15.20
  - **Validate Bump**: Bumped `pytest-homeassistant-custom-component` to 0.13.345

## [1.4.0-dev4] - 2026-07-03 - Shared CI Bump v2.0.4 → v2.0.5

### Bumps

- **Shared .github CI Validation**: Bump .github Shared CI Validation via SHA from v2.0.4 to v2.0.5

## [1.4.0-dev3] - 2026-06-27 - First Screenshot Batch for the Eleven Variants

### Summary

- **Screenshots**: First batch of screenshot changes for the README file using the 11 variants and the Theme Test dashboard. A start, needs more work.

### Changed

- **Screenshots**: Changed from one to two theme selection screenshots (so that full selection list could be shown, across the two images). Added the grid of identical entity cards, each with one of the variants applied, sorted in color order. Gives a good sense of the accent colors, but may be basic.

## [1.4.0-dev2] - 2026-06-27 - YAML Lint Aligned With Home Assistant

### Summary

- **All about YAML Lint**: Multiple YAML Lint local validation warns/fails in the ha-dev-pf stub repo highlighted some shortcomings with YAML Lint implementation. Updated to avoid need for "---" at the top of every YAML file, which is a YAML standard, but NOT the HA standard. Also updated to only run on git tracked files (avoids linting devcon files for example).

### Changed

- **YAML Lint**: Added "document-start: disable" to .yamllint rule file, to stop warns/fails for "no --- at document start", which brings it in line with Home Assistant.
- **YAML Files**: Updated YAML files to remove any "---" document starts added.
- **Tasks.json**: Updated tasks.json, via hosts-tooling so that YAML-Lint only runs on git tracked files.
- **Note**: This DOES change the themes/very_dark_black_ha_theme.yaml file, removing the "---" at the start of the file. Non functional, but is a file change.

## [1.4.0-dev1] - 2026-06-26 - Nine Themes to Eleven; Blue and Emerald Added

### Summary

- **9 → 11 themes**: Added Blue and Emerald as new accent variants. Tweaked Purple → Violet (hex shifted bluer, name changed) and Fuchsia → Pink (hex shifted pinker, name changed). Section B reordered alphabetically. Full hue-spread analysis documented in `docs/color_picks_202606.md`.

### Added

- **Black with Blue**: New Section B theme using the pre-existing `&acc_blue "#2196f3"` anchor (207° hue). The anchor was already defined and used internally for energy dashboard and graph tokens — this change simply exposes it as a selectable theme. Fills the most obvious perceptual gap between Cyan (187°) and Indigo (231°).
- **Black with Emerald**: New Section B theme using new anchor `&acc_emerald "#059669"` (161° hue). Named "Emerald" rather than "Teal" because the hex sits at 161° (cool green-dominant), whereas "Teal" conventionally implies 170–185°. A Teal candidate at `#0d9488` (173°) was rejected for leaving only a 14° gap to Cyan (187°) — too close to justify a separate picker entry. Emerald at 161° gives Green→Emerald = 39°, Emerald→Cyan = 26°, both acceptable.
- **`emerald-color: &acc_emerald "#059669"`**: Named color token in Section 1. Also usable as `var(--emerald-color)` in card-mod user CSS.
- **`violet-color: &acc_violet "#7c3aed"`**: Named color token added to Section 1 with accent anchor. Replaces `acc_purple` as the active accent anchor.
- **RGB primitives**: `token-rgb-violet: "124, 58, 237"`, `token-rgb-pink: "236, 72, 153"`, `token-rgb-emerald: "5, 150, 105"` added to Section 1b. Expose channel values for `rgba()` opacity variants in card-mod CSS, consistent with the existing RGB primitive set.
- **`docs/color_picks_202606.md`**: New reference document. Full hue-spread analysis: starting point (9 themes with hue degrees), all options considered, colors explicitly rejected (Yellow/Amber, Teal at 173°, Maroon, Rose/Crimson) with rationale for each, final 11-theme spread table with gap analysis, and a note on the remaining 12th-slot candidate.

### Changed

- **"Black with Purple" → "Black with Violet"**: Renamed. Hex changed `#9c27b0` (291°) → `#7c3aed` (262°). At 291°, Purple was only 9° from Fuchsia (300°) — near-identical in the picker. Shifting to 262° moves it into true violet/blue-violet territory, increases separation from the new Pink (330°) to 68°, and makes the name accurate to the visible color. `acc_purple` anchor retired; replaced by `acc_violet`.
- **"Black with Fuchsia" → "Black with Pink"**: Renamed. Hex changed `#ff00ff` (300°, pure magenta) → `#ec4899` (330°). After Purple shifted to Violet (262°), the old Fuchsia slot at 300° still read as purple-magenta. Shifting to 330° places it clearly in hot-pink territory and away from Violet (68° gap). `acc_fuchsia` anchor retired; replaced by `acc_pink`. "Pink" is the accurate name for this hex; "Fuchsia" at 330° would be a misnomer.
- **Backward compatibility**: `purple-color: "#9c27b0"` and `fuchsia-color: "#ff00ff"` are retained in Section 1 as bare named color tokens (no anchors). Users referencing `var(--purple-color)` or `var(--fuchsia-color)` in card-mod CSS are unaffected. The old hex values remain available.
- **Energy & graph tokens**: `energy-grid-return-color`, `energy-battery-in-color`, and `graph-color-4` updated from `*acc_purple` → `*acc_violet`. These now render in the Violet hex (`#7c3aed`) in the energy dashboard and multi-series graph palette.
- **Section B ordering**: Reordered to match HA picker alphabetical sort — Blue, Cyan, Emerald, Green, Indigo, Orange, Pink, Red, Silver, Violet. Previously unordered. White (base anchor) remains first in the file as required by YAML anchor-before-alias rules.
- **Theme metadata header**: `Last Updated` bumped to 2026-06-25.
- **Theme Test Dashboard**: Updated ui-theme-test.yaml to display the new and changed themes for testing visibility.

### Documentation

- **AGENTS.md**: Variant list updated to 11 (Blue, Cyan, Emerald, Green, Indigo, Orange, Pink, Red, Silver, Violet, White); line count estimate updated (~480 → ~540); Section B description updated to enumerate all 11 variants and note Orange's red state overrides; Critical Rule 6 added (`card-mod-theme` must exactly match the HA picker name).
- **README.md**: Features list reordered alphabetically; emoji updated; new entries (Blue 💙, Emerald 💚, Pink 🩷, Violet 🟣) added; Fuchsia/Purple entries removed; "Various sub-themes" updated to "11 sub-themes"; monochrome use-case line extended to mention Violet/Indigo as subtle accent options.
- **`.notes/proj_structure.md`**: Section B table updated — 8 → 11 variants with hex and hue columns; `color_picks_202606.md` added to docs table; version bumped to v1.0.6.

### Notes

See `docs/color_picks_202606.md` for full design rationale.

- **Yellow/Amber rejected**: Yellow is a standard HA semantic icon color (warning/attention states) — an accent theme in that range creates confusion with HA's own state indicators.
- **Teal at 173° rejected**: Only 14° from Cyan (187°) — too close to justify a separate theme. Emerald at 161° fills the same gap with better separation.
- **Maroon rejected**: Contrast ratio ~1.9:1 against black (WCAG AA requires 4.5:1) plus same hue as Red — adds no diversity.
- **Rose/Crimson rejected**: Only ~15° clearance from both Pink and Red — crowds an already-tight zone with a luminance problem.

## [1.3.8] - 2026-06-25 - Release - Black with White Base Theme

### Changed

- **Black with White Theme**: A new monochrome theme has been implemented as the base anchor, replacing the previous *Standard* and *Background Only* themes.
- **Form field hover state**: Changed Input field hover background from black to dark gray for better visual separation from surrounding surfaces.

## [1.3.8-dev9] - 2026-06-25 - Base Theme Consolidated and Renamed to Black with White

### Summary

- **Base Theme Consolidation & Rename**: Eliminated "Black (Background Only)" as a separate picker entry by merging its surface tokens into the base anchor. Renamed "Black (Standard)" to "Black with White" for clarity and better sort order - its now a theme variant in its own right. Fixed the sparkline graph on "Black with White" which was invisible due to an unset `primary-color` chain. Reviewed HA 2026.7 frontend blog — no token changes, no theme action needed.

### Changed

- **Base theme consolidation**: Merged "Black (Background Only)" (`&black_surfaces`, Section B) into the base anchor (`&base_logic` / "Black with White"). The two-level inheritance chain A→B→C is now a single base anchor + Section B accent variants. All 8 accent themes now use `<<: *base_logic` directly. "Black (Background Only)" is gone from the picker — picker now shows 9 themes (Black with White + 8 accents).
- **"Black (Standard)" renamed to "Black with White"**: More descriptive name — accurately reflects the pure-black-surface / white-text-and-icons character of the no-accent theme. New name sorts after "Black with Silver" in the picker (W > S); previously "Black (Standard)" sorted before all "Black with..." variants due to `(` vs `w` ASCII order.
- **Docs**: Updated AGENTS.md, docs/DEVELOPMENT.md, and .notes/proj_structure.md to reflect the single-base architecture, rename, and new .ha/ directory. proj_structure.md bumped to v1.0.4 → v1.0.5.
- **Theme Test Dashboard (`ui-theme-test.yaml`)**: Added a dev-only `footer:` view-level key on View 4 (Compare view).

### Fixed

- **Sensor card graph invisible on "Black with White"**: Sensor card mini graphs were not rendering on the no-accent theme. Root cause: `accent-color: var(--primary-color)` with no fallback; `--primary-color` is intentionally unset on "Black with White" → `--accent-color` resolved to guaranteed-invalid → the graph component used it for line color → transparent/invisible line. Fixed by adding a grey fallback: `accent-color: "var(--primary-color, #e0e0e0)"`. Accent themes are unaffected (their `primary-color` is set).

### Added

- **HA 2026.7 Reference Doc**: Created `docs/change_ref_ha_v2026_7.md`. The 2026.7 frontend blog covers component size attribute renames (`small`/`medium`/`large` → `xs`/`s`/`m`/`l`/`xl` on `ha-button`, `ha-button-toggle-group`, `ha-slider`) and new infrastructure (virtualized lists, dirty state context). No CSS custom property changes — no theme YAML action required.

## [1.3.8-dev6] - 2026-06-25 - Theme Test Dashboard and Mock Entities

### Summary

- **Better Base Themes & Better Theme Test**: The two base (anchor) themes, have been significantly improved to ensure that if selected, they are fully usable, just minus an accent color. A significant Theme Test dashboard has been created, and is set-up as git tracked.

### Changed

- **Mock Values**: A full suite of dummy / mock sensor entities have been created via the home assistant "packages:" functionality to populate the Theme Test dashboard so that changes to the theme or to Home Assistant can be checked and addressed as needed.
- **Theme Test Dashboard**: A YAML mode theme test dashboard is now in place on the Home Assistant instance in the devcon of the project. This allows for visually checking many card and sensor types and combinations. It also has a compare view where the applied (default) theme can be compared to one of the VDB (Cyan) themes.
- **Docs**: Updated relevant documents AGENTS, DEVELOPMENT, proj_Structure, README to account for the updated functionality.

## [1.3.8-dev3] - 2026-06-25 - Invisible Controls Fixed on the Base Themes

### Summary

- **Base Theme Fixes**: Investigated and resolved invisible UI elements (`ha-slider`, `ha-checkbox`, `ha-radio-option`, `ha-progress-bar`) on `Black (Background Only)` and `Black (Standard)`. Root cause: those components chain their active/checked color to `var(--primary-color)`, which is intentionally unset on the base themes. Fixed by adding CSS fallback values in Section A.

### Fixed

- **ha-slider invisible on base themes**: Added `ha-slider-thumb-color` and `ha-slider-indicator-color` to Section A using `var(--primary-color, #aaaaaa)`. The `<ha-slider>` component reads these via CSS inheritance; the fallback activates when `--primary-color` is unset.
- **ha-checkbox checked state invisible on base themes**: Changed `ha-checkbox-checked-background-color` and `ha-checkbox-checked-background-color-hover` from `var(--primary-color)` to `var(--primary-color, #aaaaaa)`.
- **ha-radio-option checked state invisible on base themes**: Same fallback applied to `ha-radio-option-active-color` and `ha-radio-option-checked-background-color`.
- **ha-progress-bar invisible on base themes**: Same fallback applied to `ha-progress-bar-indicator-color` and `ha-progress-bar-indicator-background`.

### Added

- **control-switch-on-color** added to Section A (`var(--primary-color, #aaaaaa)`). This is the actual token `<ha-control-switch>` binds its active color to. Currently has no effect because the component redeclares it via a `:host` CSS rule (overriding inheritance), but is kept for potential future component changes.

### Notes

Full investigation documented in `.notes/issues/base_theme_issues/`. The original symptom (switch ON and slider invisible) was initially investigated against HA 2026.5b0 (beta), which produced misleading results. Re-investigation on HA 2026.6.4 (release) produced definitive findings. The key discovery: `ha-switch-checked-*` and `paper-slider-*` tokens, added to the theme in 1.3.4, are not consumed by the actual components in HA 2026.6.4. Those tokens are retained for backward compatibility (as with all prev version tokens, they fail silently).

## [1.3.8-dev2] - 2026-06-25 - Theme Test Dashboard Created

### Summary

- **Theme Test Dashboard**: Created a Theme Test dashboard in the devcontainer to have the various theme elements present in one place for testing purposes

### Added

- **`ui-theme-test.yaml`**: Added file `.devcontainer/.devconfig/ui-theme-test.yaml` as the Theme Test dashboard.
- **Dummy Sensors**: Added a large number of dummy sensors based on the setup used by the **Graphite** theme

## [1.3.8-dev1] - 2026-06-25 - Code-Review Changes; Sections Renumbered

### Summary

- **Code Review**: Several code review driven changes. See /code_review/code_review_20260624.md

### Changed

- **Form Backgrounds**: Changed form (text-field) hover [ ha-color-form-background-hover ] to very dark grey and form disabled to a different very dark grey. Subtle but helpful.
- **Section Numbers**: Previous re-orgs and updates of the theme file structure meant that the sections numbers were out of order. Re-numbers, sections 1 to 19 now.
- **Comments**: Added several comments to confirm some decisions to that they would not be flagged again. Also ensured all comments are under 80 chars

## [1.3.7] - 2026-06-24 - Release - HACS Listing; WCAG AA Contrast Fixes

### Summary

- The theme is now officially on HACS! No custom repository adding required.
- Made changes based on WCAG AA minimum contrast ratio checks and themes best practice.

### Added

- **Tooltips**: Added ha-tooltip-background-color and ha-tooltip-text-color overrides to resolve the dark-mode issue where tooltips could render with white text on a white background. This is inspired by the **Graphite** theme
- **Danger/Warning Tag Fills**: Added translucent background fills (rgba) and vivid foreground text for resting, hover, and active states of danger and warning tags, resolving illegible low-contrast element rendering on black backgrounds.

### Changed

- **Label Badges**: Darkened standard badge background colors (label-badge-red, label-badge-green, label-badge-blue, label-badge-yellow, label-badge-grey) to meet WCAG AA accessibility requirements and ensure high contrast against white text overlays.
- **Documentation**: Updated README file based on release of theme on HACS. HACS install instructions updated to remove requirement to add as custom repository. Also update HACS badges in README header.

## [1.3.7-dev10] - 2026-06-24 - Danger and Warning Foreground Colors Fixed

### Fixed

- **Danger / Warning**: Fixed ha-color-on-danger-normal and ha-color-on-warning-normal so that they display an alert (Red) color, same as HA default, not the text default (white)

## [1.3.7-dev9] - 2026-06-24 - RGB Primitive Tokens for `rgba()` Variants

### Summary

- Added RGB tokens to enable rgba() opacity variants in the theme without duplicating the numbers

### Changed

- **RGB Primitive Tokens**: Added a set of raw RGB tuple tokens for Danger/Warning Fill Indirection (`token-rgb-red`, `token-rgb-orange`, `token-rgb-green`, etc.) alongside the existing hex color anchors in Section A. These expose each accent color's channel values as a standalone CSS custom property, enabling `rgba()` opacity variants anywhere in the theme without duplicating the numbers. Applied immediately to the danger and warning fill tokens, which previously hardcoded the RGB values at each opacity step. Further color changes now requires editing the hex anchor and its RGB primitive once; all opacity variants follow without further edits. This is inspired by the **Graphite** theme

## [1.3.7-dev8] - 2026-06-24 - Tooltip and Tag-Fill Contrast; Label Badges Darkened

### Summary

- Made changes based on WCAG AA minimum contrast ratio checks and themes best practice.

### Added

- **Tooltips**: Added ha-tooltip-background-color and ha-tooltip-text-color overrides to resolve the dark-mode issue where tooltips rendered with white text on a white background.
- **Danger/Warning Tag Fills**: Added soft translucent background fills (rgba) and vivid foreground text for resting, hover, and active states of danger and warning tags, resolving illegible low-contrast element rendering on black backgrounds.

### Changed

- **Label Badges**: Darkened standard badge background colors (label-badge-red, label-badge-green, label-badge-blue, label-badge-yellow, label-badge-grey) to meet WCAG AA accessibility requirements and ensure high contrast against white text overlays.

## [1.3.7-dev7] - 2026-06-24 - Shared CI v2.0.4; Ruff Bump

### Changed

- **CI Validation Bump**: Shared CI validation bumped from v2.0.3 to v2.0.4. v2.0.4 added internal self-validation, and so does not affect theme CI Validation, bumped to keep up-to-date only.
- **Bump**: Bumped Ruff from 0.15.16 to 0.15.17 (Note used for theme , part of overall CI Validation)
- **gitignore**: Updated .gitignore file (scratch folder)

## [1.3.7-dev6] - 2026-06-20 - README Updated for the HACS Listing

### Changed

- **Documentation**: Updated README file based on release of theme on HACS. HACS install instructions updated to remove need to install custom repository. Also update HACS badges in README header.

## [1.3.7-dev4] - 2026-06-18 - CI & Validation: Dev-Workbench Migration, CodeQL Permissions, and Shared CI v2.0.3

### Summary

- **CI Validation Overhaul**: Major overhaul of the local (tasks.json) and online (github.com CI) Validation system

### Changed

- **dev-workbench**: Moved CI Validation and Sync to dev-workbench system, with major restructure of files and folders.
- **CI Local Tasks**: Reordered local tasks.json, added color for pass/fail.
- **CI Validation Bump**: Shared CI validation bumped to v2.0.3. No user changes in this release, background/infrastructure only.
- **CodeQL**: CodeQL shared config and local caller modified to detail permissions to that Zizmor will pass
- **CodeQL**: Added a shared CodeQL validation config to the shared validation repo, pulled into each project, incl this one.
- **Link Check**: Updated markdown-link-check to ignore .notes/ and .shared/ links in projects as these are excluded.

## [1.3.6] - 2026-06-15 - CI Validation Test Release

### Summary

- **CI Validation Only**: Changes to the CI Validation set-up require a release to test properly, but there are no user changes in this release, background/infrastructure only.

## [1.3.6-dev5] - 2026-06-15 - Shared CI and Local Validation Sync

### Changed

- **CI Validation Sync**: Moved to a shared CI validation, similar to the integration/python projects.
- **Local Validation Sync**: Moved to a shared tasks.json for local validation and fixes, now shared and in sync with the integration/python projects.
- **CI — Permissions**: Removed job-level `permissions` block from `test_val` in the shared `validate-specific.yaml`. Permissions now flow through from the calling stub, fixing a GitHub Actions parse-time rejection caused by the theme stub's `contents: read` grant being exceeded.
- **CI — Secrets**: Removed `secrets: inherit` from the theme stub. The theme passes no secrets to the shared workflow — `GIST_SECRET` is integration-only and optional.
- **Dev — Shared tasks.json**: Theme project now uses the shared `tasks.json` (synced from monorepo). All Python-specific tasks (`Ruff`, `Mypy`, `Pytest`, `Pre-commit`) skip automatically via `project.category = theme` in `.vscode/settings.json`. Active validation tasks: YAML lint, JSON verify, HACS manifest, HA Check Config, markdown link check, markdown lint, codespell, Zizmor, Prettier.
- **Dev — `pyproject.toml`**: Added root `pyproject.toml` with `[tool.codespell]` section (synced from `pyproject_theme.toml`). Enables codespell auto-discovery for both local tasks and CI — aligns with the integration project pattern.
- **Dev — `.vscode/settings.json`**: Created with `project.category: theme` and `project.componentName: ""` to support shared task guards and VS Code variable resolution.

### Added

- **pyproject.toml**: Local validation sync (see above) means that the project (which is not a python project) has a pyproject.toml file. This is to allow the codespell config to be the same across all in sync projects.

## [1.3.6-dev4] - 2026-06-15 - Prettier Config as JSON; AGENTS.md Added

### Changed

- **Validation Config**: Changed from .prettierrc.js to .prettierrc.json to allow GitHub.com CodeQL to run without errors
- **.gitignore**: Multiple updates to .gitignore

### Added

- **AGENTS.md**: Added AGENTS.md to repo root

## [1.3.6-dev3] - 2026-06-11 - Validation Tooling Sync; Dependabot Added

### Changed

- **Validation Sync**: Moved to a better system and process to keep validation (lint/format/test) tools in sync, across PlayFaster projects and between the projects and what Home Assistant uses.
  - **Version Matrix**: `.validate/version_matrix.json` added as the definitive source of tool version use.
  - **VS Code Tasks**: Several `Env:` entries added to `.vscode/tasks.json` for tool sync and checking.
  - **Requirements**: `.validate/requirements_test.txt` pulled as generic, with all tools pinned to versions, and `requirements_custom.txt` used to add project specific items.
  - **Devcontainer**: `docker-compose.yml` and `devcontainer.json` are now generic, with a `.env` file holding project specific info and a `docker-compose.override.yml` holding additional, project specific steps.
  - **Schemas**: HA Manifest and HACS schema files updated.
- **Validation Config**: Changed from .prettierrc.js to .prettierrc.json to allow GitHub.com CodeQL to run without errors
- **.gitignore**: Multiple updates to .gitignore

### Added

- **Dependabot**: Added Dependabot to the github.com CI. Is used for other PlayFaster projects but had not been in place for Very Dark Black Theme before.
- **AGENTS.md**: Added AGENTS.md to repo root

## [1.3.5] - 2026-06-05 - HA 2026.6 Radio Tokens; README Use Cases

### Added

- **HA 2026.6 Web Awesome Radio Tokens**: Added CSS styling support for `ha-radio-group` and `ha-radio-option`, the Web Awesome radio button components introduced in HA 2026.6. Tokens cover active color, unchecked/checked states, borders, and hover — styled consistently with the existing `ha-switch` and `ha-checkbox` token patterns.

### Changed

- **README**: Added Table of Contents; expanded Use Cases with new **Startup Indicator** (set a distinct accent at boot, auto-restore after 2 minutes) and **Visual Alert Highlight** (trigger Red on an alert condition, restore on clear) scenarios, each with a ready-to-use YAML automation example; promoted per-view and per-section theming from a tip callout to a dedicated subsection with scope-level descriptions; improved FAQ with grouped, emoji-labelled headings.

## [1.3.5-dev4] - 2026-06-05 - README Use Cases and Apply-Scope Sections

### Changed

- **README — Use Cases**: Expanded "Color-coded views" bullet to explicitly cover both views (full screen) and sections (partial screen), with a link to the new Apply subsection. Added two new use cases: **Startup Indicator** (set Orange at boot, auto-restore after 2 minutes) and **Visual Alert Highlight** (trigger Red on an alert condition, restore on clear).
- **README — Apply Theme**: Promoted the per-view/section theming TIP callout to a dedicated `#### Apply to Individual Views or Sections` subsection, introducing the three scope levels (System / View / Section) with plain-English descriptions before the step-by-step instructions.
- **README — Automate Theme Changes**: Added three structured sub-sections with emojis (`⚙️ Setup Requirements`, `🟠 Set Theme at Startup`, `🟠 Startup Indicator with Delayed Restore`, `🚨 Visual Alert Theme`), each with a concrete YAML example.
- **README — Structure & Navigation**: Added `## 📋 Table of Contents`; changed Requirements & Compatibility emoji from 📋 to ⚙️; moved `## 🗑️ Removal` to after Known Limitations (aligned with ZTE project README structure).
- **README — FAQ**: Grouped five FAQ items under two emoji sub-headings (`### 🔧 Installation & Setup`, `### 🎨 Display & Styling`); added per-item emoji headings (⚠️ 🖼️ 🔍 🖱️ 🔄).
- **README — Contributors**: Added 🙏 prefix to contributor acknowledgement lines.

## [1.3.5-dev3] - 2026-06-05 - HA 2026.6 Web Awesome Radio Tokens

### Added

- **HA 2026.6 Web Awesome Radio Tokens**: Added `ha-radio-option-active-color`, `ha-radio-option-border-color`, `ha-radio-option-border-color-hover`, `ha-radio-option-border-width`, `ha-radio-option-background-color`, `ha-radio-option-background-color-hover`, `ha-radio-option-checked-background-color`, and `ha-radio-option-checked-icon-color` to Section A (`base_logic`). Styled consistently with the existing `ha-checkbox-*` pattern (matching border colors, hover fills, and checked accent). Covers the new Web Awesome `ha-radio-group` / `ha-radio-option` component that replaces `ha-radio` in HA 2026.6. Sizing tokens (`ha-radio-option-height`, `toggle-size`, `checked-icon-scale`, `control-margin`, required-marker tokens) are intentionally omitted — the theme does not override equivalent checkbox sizing.
- **Reference Doc**: Created `docs/change_ref_ha_v2026_6.md` documenting HA 2026.6 frontend changes: radio component migration, omitted sizing tokens, layout-width token renames (`ha-sidebar-width`, `ha-top-app-bar-width` — no action needed for this theme), removed/migrated components, and backward compatibility rationale.

## [1.3.5-dev2] - 2026-06-04 - Devcontainer Aligned With Other Projects

### Changed

- **DevCon**: Aligned the Devcontainer environment with other projects.

## [1.3.5-dev1] - 2026-05-24 - README Use Cases and FAQ; CI Hardening

### Changed

- **README**: Added `## 💡 Use Cases` section with 5 practical scenarios (OLED displays, monochrome setup, color-coded views, automated switching, custom card pairing); expanded FAQ & Troubleshooting from 2 to 5 entries — added "Theme does not appear in picker", "card-mod CSS features not working", and "Specific elements un-styled after HA update"; expanded Under the Hood section description to summarize the dev reference contents.
- **CI Validation** (`.github/workflows/validate.yaml`): Added `concurrency` block to cancel in-progress duplicate runs; added `permissions: contents: read` at workflow level; added `persist-credentials: false` to all checkout steps; pinned all action refs from floating tags to full SHA hashes; added Codespell job (Job 4); added Zizmor workflow security audit job (Job 5, `continue-on-error: true`); added Prettier Format Check step to `lint_val` job.
- **Local Validation** (`.vscode/tasks.json`): Removed inapplicable `HA: Verify Manifest` task (theme has no `manifest.json`); added `Zizmor: GitHub Actions Audit` and `Zizmor: Fix (Safe Auto-Fix)` tasks; updated `Validate All` sequence to include Zizmor and remove the manifest task. **DevCon**: Updates to the DevCon setup, to standardize with other projects, esp. on mapping shared folders.

## [1.3.4] - 2026-05-20 - HA 2026.5 Web Awesome Tokens

### Added

- **HA 2026.5 New Elements**: Added support for the new HA 2026.5 elements documented in this [blog post](https://developers.home-assistant.io/blog/2026/05/04/frontend-component-updates-2026.5). This includes:
  - **New Web Awesome Tokens**: Added CSS styling variables for Web Awesome `ha-switch` (unchecked/checked states, borders, hover, and sizing overrides from PR #51984), `ha-checkbox`, and custom `ha-progress-bar`.
  - **Global Shadow & Surface Styling**: Added shadow tokens (`ha-box-shadow-s`, `ha-box-shadow-m`, `ha-box-shadow-l`) set to `"none"`, and new elevated surface variables (`ha-color-surface-default`, etc.) for tooltips and adaptive popovers.

### Changed

- **Documentation**: Updated the README file with additional details including on applying themes to dashboard views and sections, as well as at the system level.

## [1.3.4-dev3] - 2026-05-20 - HA 2026.5 Web Awesome and Shadow Tokens

### Added

- **HA 2026.5 Web Awesome Tokens**: Added CSS styling variables for Web Awesome `ha-switch` (unchecked/checked states, borders, hover, and sizing overrides from PR #51984), `ha-checkbox`, and custom `ha-progress-bar`.
- **Global Shadow & Surface Styling**: Added shadow tokens (`ha-box-shadow-s`, `ha-box-shadow-m`, `ha-box-shadow-l`) set to `"none"`, and new elevated surface variables (`ha-color-surface-default`, etc.) for tooltips and adaptive popovers.
- **Discovered Mappings & Compatibility**: Integrated new inputs and outlined border tokens, custom badge overrides, table rows, and legacy paper sliders/toggles to maintain full styling support for custom dashboard cards.
- **Reference Docs**: Created `docs/change_ref_ha_v2026_5.md` documenting HA 2026.5 frontend theme element updates.
- **Documentation**: Updated the README file with additional details including on applying themes to dashboard views and sections, as well as at the system level. Added additional screenshots.

## [1.3.4-dev2] - 2026-05-08 - Devcontainer Folder Mapping and Prettier

### Changed

- **DevCon Improvements**: Changes to the devcontainer for better symlinked folder mapping and additional checks (prettier) in tasks.json.

## [1.3.3] - 2026-05-02 - M3 and Web Awesome Tokens; Energy and Graph Palettes

### Added

- **Element Expansion**: Added a number of new elements to improve visibility and increase native element support for HA 2026.4 and beyond:
  - **M3 & WA Tokens**: Added Material 3 and Web Awesome semantic tokens.
  - **Dynamic Color Scales**: Implemented HSL-based scales.
  - **Energy Dashboard**: High-contrast mappings for Energy dashboard elements.
  - **Graph Palette**: Graph color palette for consistency across multi-entity charts.
  - **Log & History**: Logbook and History table headers with specific backgrounds and improved row hover states.
  - **Named Colors**: Standard HA named color mappings (`red-color`, `blue-color`, etc.) for improved compatibility with third-party cards.
  - **Custom Card Compatibility**: Expanded CSS exclusions to include Mushroom (Title/Chips), Bubble Card, Conditional cards, Custom Button cards, and native Heading/Glance cards.

### Changed

- **Readme**: Clarified card-mod is recommended but not required. Added compatibility milestone breakdown (2022.11 / 2025.1+ / 2026.4+).

### Fixed

- **Brightened Secondary Text**: Secondary text raised to meet contrast guidelines on pure black backgrounds.

## [1.3.3-dev13] - 2026-05-01 - Black (Background Only) Renamed; Two Test Themes Removed

### Changed

- **`Black (Base)` renamed to `Black (Background Only)`**: The previous name implied it was a foundational/developer theme without making clear what selecting it would look like. The new name explicitly communicates that only the background color is themed black — all surface/form tokens are absent, so HA's defaults show through. Not a full Very Dark Black experience.

### Removed

- **`Black More Contrast`**: Removed. Developed as a testbed for signal-clarity improvements (accent-color field borders, elevated input fills). Those improvements were evaluated, revised, and the final signal tokens (`#606060` field outlines, `0.12` ripple, `rgba(255,255,255,0.1)` selection highlight, `#000000` input fills) were applied to all standard themes via `black_surfaces`. The testbed no longer serves a purpose.

- **`Black More More`**: Removed. After applying the Path A signal tokens to `black_surfaces`, `Black More More` became an exact duplicate of `Black with Cyan` — identical rendered output, different structural path. No reason to retain it.

---

## [1.3.3-dev12] - 2026-05-01 - Black More More Added; Black More Contrast Redesigned

### Added

- **New Theme: `Black More More`** (Cyan, Option C). Keeps the very dark black dashboard surface. Adds three targeted contrast improvements for interactive elements only:
  - **C1 — Elevated portal surfaces**: Dialogs, dropdown panels, and menus render at `#111111` (vs pure black). `mdc-theme-surface`, `ha-dialog-surface-background`, `paper-dialog-background-color`, and `wa-color-surface-raised` all set to `#111111`. This makes "things that float above the dashboard" visually distinct from the base layer.
  - **C2 — Elevated input fills**: `wa-text-field-fill-background-color` and `wa-select-fill-background-color` set to `#111111`. The field area you type into is subtly lighter than the surrounding surface.
  - **C3 — Accent borders at rest**: All form outlines, field borders, and the dropdown icon use `var(--primary-color)` at rest (not just on hover/focus). Signals "this is interactive" without any background change.
  - All other surface tokens (card background, card border, divider, scrim, ripple) match the standard themes exactly.

### Changed

- **`Black More Contrast` redesigned** (Indigo, Options B + D). Previously had elevated dialog surfaces, stronger borders, stronger dividers, and increased ripple opacity. All of those overrides are removed. The theme now differs from the standard only in:
  - **D — Accent borders at rest**: `mdc-text-field-outline-color`, `mdc-select-outline-color`, `ha-color-form-outline`, `input-dropdown-icon-color` all set to `var(--primary-color)`. Fields are framed in Indigo at rest.
  - **B — Elevated input fills**: `wa-text-field-fill-background-color` and `wa-select-fill-background-color` set to `#111111`.
  - Dialog surfaces, card borders, dividers, scrim, and ripple all revert to the same values as `Black (Standard)`.

- **`card-mod-card` CSS — `background-color` now theme-driven**: Changed two hard-coded `#000000` occurrences in `ha-card` and `.card-header` rules to `var(--ha-card-background, #000000)`. Fallback preserves existing behavior for all standard themes. Required so that any future theme can set its own card surface via the token.

- **`ha-card-background` / `card-background-color` moved to Section B** (`&black_surfaces`): Previously in `base_logic` (Section A). Moved because card background is a surface decision. Themes using `<<: *base_logic` directly (`Black More Contrast`, `Black More More`) must define these tokens explicitly — both do so at `*base_black` (`#000000`).

### Notes

Core ethos: pure black everywhere. The contrast themes exist to prevent confusion, not to add grey. Signal improvements target specific failure modes:

- **"Where is the input field?"** — field outline lifted from `#444444` (marginal) to either `#606060` (Path A, neutral) or `var(--primary-color)` (Path B, accent)
- **"Is my cursor on something?"** — ripple from `0.08` to `0.12`
- **"What's selected in this list?"** — selected container from `#333333` (~invisible on black) to `rgba(255,255,255,0.1)`

`Black More Contrast` uses accent color as the signal (colored borders = interactive). `Black More More` uses neutral grey visibility (everything stays non-chromatic, just more visible).

- **WA Input Tokens**: `wa-text-field-fill-background-color` and `wa-select-fill-background-color` are WA tokens — take effect on HA 2026.4+. On older versions silently ignored.
- **Portal Elevation Scope**: `mdc-theme-surface` controls both dialog surfaces AND dropdown panel backgrounds in `Black More More`. Single token elevates both portal types.

---

## [1.3.3-dev11] - 2026-05-01 - Utility Themes Renamed; card-mod Names and Primary Scale Corrected

### Changed

- **Utility Theme Rename**: `Black Base (Shared Logic)` renamed to `Black (Base)`; `Black Base (Standard Surfaces)` renamed to `Black (Standard)`. Both names are shorter, clearer in the HA theme picker, and no longer expose internal YAML terminology to end users. YAML anchors (`&base_logic`, `&black_surfaces`) and all alias references are unchanged.

- **Utility Theme Defaults**: Added `primary-color: *acc_cyan` and `state-active-color: var(--primary-color)` to both `Black (Base)` and `Black (Standard)`. Previously neither defined a primary color, so selecting either from the picker would fall back to HA's default primary (typically blue). Both themes now render correctly as cyan variants if selected. Since all inheriting color variants explicitly define their own `primary-color`, the merge key semantics mean this default is safely overridden by each variant with no behavioral change to existing themes.

- **`card-mod-theme` Names Corrected**: All 9 `card-mod-theme` string values renamed to exactly match their corresponding HA theme names. Previously inconsistent (notably `"Black Main"` for the Cyan theme). Correct matching is required for card-mod's internal theme profile tracking.
  - `"Black Main"` → `"Black with Cyan"`
  - `"Black Green"` → `"Black with Green"`
  - `"Black Red"` → `"Black with Red"`
  - `"Black Fuchsia"` → `"Black with Fuchsia"`
  - `"Black Purple"` → `"Black with Purple"`
  - `"Black Indigo"` → `"Black with Indigo"`
  - `"Black Silver"` → `"Black with Silver"`
  - `"Black Orange"` → `"Black with Orange"`
  - `"Black Contrast"` → `"Black More Contrast"`

- **Primary Color Scale Corrected**: `ha-color-primary-50` was a duplicate of `ha-color-primary-40` (both `var(--primary-color)`). Corrected to `hsl(from var(--primary-color) h s calc(l * 1.15))`. This fix cascaded: `-60` through `-95` were all offset by one step and were corrected simultaneously. Full primary scale multipliers now match the neutral scale and the Graphite reference theme exactly:

  | Step | Multiplier  |
  | ---- | ----------- |
  | -40  | 1.0× (base) |
  | -50  | 1.15×       |
  | -60  | 1.30×       |
  | -70  | 1.45×       |
  | -80  | 1.60×       |
  | -90  | 1.75×       |
  | -95  | 1.90×       |

- **`card-mod-more-info` — Brittle Selector Removed**: The `ha-card-picker` selector (`ha-card-picker $ ha-sub-page ha-icon-button-prev-next + h1 + div`) was removed. This selector used adjacent-sibling combinators (`+`) to target an anonymous div three shadow DOM levels deep — any HA DOM restructuring breaks it silently. Investigation confirmed it was not present in either reference theme (Frosted Glass, Graphite), which rely on native tokens (`mdc-theme-surface`, `ha-dialog-surface-background`) for card picker backgrounds. Tested: card picker background remains black after removal. A dated comment was added with the removal rationale and a less-brittle replacement selector (`ha-card-picker $ ha-sub-page { background-color: #000000; }`) for restoration if a regression appears in a future HA version.

- **`card-mod-more-info` — Intentional Override Documented**: The `ha-more-info-dialog` selectors retained as confirmed necessary. Added comment documenting: (a) the intentional `#ffffff` override vs global native token `mdc-theme-on-surface: #e1e1e1`, (b) that this is a pure-black-specific fix not present in reference themes, and (c) that it is a candidate for removal if native token coverage improves in future HA versions.

- **README Compatibility Section**: Added version milestone breakdown below the compatibility table documenting that the theme is usable from HA 2022.11 onwards with progressive feature improvement at 2025.1+ and full HSL color scale support at 2026.4+.

- **README Features List**: Updated utility theme entry from `Black Base (Shared Config)` (which also mismatched the actual YAML name `Black Base (Shared Logic)`) to correctly list both `Black (Base)` and `Black (Standard)` with a note that both appear in the picker and default to cyan.

- **`docs/DEVELOPMENT.md`**: Updated the "Every Key is a Theme" note to use the new utility theme names and to explicitly state that no mechanism exists to hide themes from the picker — the pragmatic solution is correct naming and a default primary color.

### Notes

- **Code Review**: `.notes/code_review/code_review_20260501.md`
- **Project Structure**: `.notes/proj_structure.md`

## [1.3.3-dev9] - 2026-05-01 - Black More Contrast Added; HA 2026.4 Element Expansion

### Added

- **More Contrast Entry**: Introduced "Black More Contrast" (Indigo), a dedicated high-visibility theme that maintains a pure black background while significantly enhancing UI boundaries and interaction states.
  - **Surface Elevation**: Implemented charcoal surfaces (`#1c1c1c`) for dialogs, menus, and dropdowns to provide better physical separation from the dashboard background.
  - **Accent Framing**: Form outlines and selector borders are now framed with the primary accent color for instant field identification.
  - **Structural Separators**: Increased divider and card border visibility to `0.2+` opacity.
  - **Interactive Feedback**: Enhanced visibility for sliders, toggle bars, and hover "glow" intensities.
  - **Depth & Focus**: Refined dialog scrim opacity and menu selection backgrounds for a more tactile, three-dimensional feel.
- **Element Expansion**: Added a number of new elements to improve visibility and contrast as well as increase native element support for HA 2026.4 and beyond:
  - **M3 & WA Tokens**: Added Material 3 and Web Awesome semantic tokens.
  - **Dynamic Color Scales**: Implemented HSL-based scales.
  - **Energy Dashboard**: High-contrast mappings for Energy dashboard elements.
  - **Graph Palette**: Graph color palette for consistency across multi-entity charts.
  - **Log & History**: Logbook and History table headers - specific backgrounds, improved row hover states.
  - **Named Colors**: Standard HA named color mappings (`red-color`, `blue-color`, etc.) for improved compatibility with third-party cards.
  - **Visibility & Contrast**: Brightened secondary text; improved radius and inset shadows on input fields; font smoothing for legibility on black backgrounds.
  - **Custom Card Compatibility**: Expanded global CSS exclusions to include Mushroom (Title/Chips), Bubble Card, Conditional cards, Custom Button cards, and native Heading/Glance cards.
- **IN DETAIL**:
  - **HA 2026.4 Support**: More comprehensive support for HA 2026.4+, includes Charts, Energy Dashboard, Color Scales, and Web Awesome elements.
  - **HA 2026.4 Semantic Coverage**: Full support for Web Awesome (WA) semantic tokens, restoring dropdown backgrounds and hover states.
  - **Dynamic Color Scales**: Implemented HSL-based scales (`ha-color-primary-05` to `95` and `ha-color-neutral-05` to `95`) for both primary and neutral tones.
  - **Energy Dashboard Support**: Added explicit high-contrast mappings for all Energy dashboard elements (Solar, Grid, Battery, etc.).
  - **Graph Palette**: Implemented a 10-series graph color palette for consistent data visualization across multi-entity charts.
  - **Named Colors**: Added standard HA named color mappings (`red-color`, `blue-color`, etc.) for improved compatibility with third-party cards.
  - **UI Depth & Polish**: Introduced granular radius scale (8px, 12px, 16px) and subtle inset shadows for all input fields.
  - **Enhanced Typography**: Implemented anti-aliased font smoothing and refined font weights for actions to improve legibility on black backgrounds.
  - **Improved Contrast**: Brightened secondary text to `#a8a8a8` to ensure WCAG AA compliance on pure black backgrounds.
  - **Custom Card Compatibility**: Expanded global CSS exclusions to include Mushroom (Title/Chips), Bubble Card, Conditional cards, Custom Button cards, and native Heading/Glance cards.
  - **Professional Data Tables**: Refined Logbook and History table headers with specific backgrounds and improved row hover states.
  - **Immersive Dialogs**: Increased dialog scrim opacity to 0.9 and removed dialog shadows for a cleaner, focused aesthetic.
  - **M3 & WA Tokens**: Added comprehensive coverage for Material 3 (`md-sys-color-*`) and Web Awesome semantic form tokens.
  - **Metadata**: Added theme metadata header for better project identification and support tracking.

### Fixed

- **Validate Badge**: Validate badge in Readme was pointing to a run, not latest. Now fixed.
- **YAML Anchor Duplication**: Resolved issue with duplicate YAML anchors that prevented theme reloading.
- **Duplicate YAML Keys**: Resolved "state-active-color" duplicate key warning by moving definitions from base config to individual variants.
- **YAML Execution Order**: Reordered color anchors to the top of the file to resolve fatal "undefined alias" errors.
- **File Integrity**: Cleaned up stray characters at end of theme file.

### Changed

- **Theme Architecture Refactor**: Centralized over 15 repetitive property mappings into the `Black Base (Shared Config)` using `var(--primary-color)` inheritance, significantly reducing code duplication and improving maintainability.
- **Infrastructure**: Updated the validation checks and added Codespell.
- **Infrastructure**: Improved the DevContainer setup process.
- **Readme**: Updated readme file.
  - Clarify that card-mod is recommended but not absolutely required.
  - Moved features first, requirements second.
  - Expanded install via HACS instructions including repo link.
  - Heading badges - added HACS Custom and License badges.
  - Standardized heading icons.
  - Included License info.

## [1.3.2] - 2026-04-03 - Drop-down Placeholder Color Fixed

### Fixed

- **Grey Drop-down Placeholder**: Fixed an issue where some element changes introduced in HA 2026.4.x caused drop-down placeholders to be grey.

### Added

- **Badges**: Added badges to README.

### Changed

- **Validation**: Additional GitHub and Local validation steps.
- **Formatting**: Additional local formatting checks.

## [1.3.1] - 2026-04-01 - Purple, Indigo and Silver Variants

### Added

- **More Colors**: Added Purple, Indigo, and Silver (monochrome) variants.
- **Black Base**: Added a "Black Base (Shared Config)" utility theme for consistent inheritance.
- **Light Fallback**: Added explicit light mode block to ensure the UI stays dark on systems set to light mode.
- **Modern Tokens**: Added compatibility for `--ha-` and `--sl-` (Shoelace) variables used in Home Assistant 2025+.
- **Validation**: Implemented local infrastructure for YAML linting and JSON schema validation.

### Changed

- **Documentation**: Updated README with theme automation examples and detailed compatibility requirements.
- **Screenshots**: Added screenshots to README.

### Fixed

- **Ghost Themes**: Resolved issue where internal helper blocks appeared in the theme selection list.
- **UI Visibility**: Fixed "white-on-white" text issues in dropdown menus and selection lists.

### Removed

- **"with Test" Option**: Removed the "Black with Orange plus Test" variant to simplify the theme list.

## [1.2.2] - 2026-03-30 - Initial GitHub Release

### Changed

- **GitHub**: Initial release to GitHub repository.

## [1.2.1] - 2026-01-16 - TEST Visibility Marker

### Added

- **TEST Visibility**: Added option for TEST text near top left, for identifying a test or backup system.

## [1.1.1] - 2025-12-04 - Green, Red, Fuchsia and Orange Variants

### Added

- **Multi-Theme**: Added additional highlight color options to existing cyan - green, red, fuchsia, orange.

### Fixed

- **Invisible Menu Fix**: Fixed some of the black-on-black invisible menus.

## [1.0.1] - 2025-11-18 - Initial Release, Cyan Accent

### Added

- **Initial Release**: Very dark black with cyan text and accents.

---

### Format

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Entry structure — headers, titles, category headings and the split between this file and its counterpart — follows `.shared/dev_std/changelog_format.md`.

---

## Document Audit Status

- **Headers Checked (`CF-101`)**: `1.4.3-dev1..1.0.1` (Complete)
- **Bullets Checked (`CF-202`)**: `1.4.3-dev1..1.0.1` (Complete)
- **Lead-In Summaries (`CF-201`)**: Present on `1.4.3-dev1..1.4.2-dev6`, `1.4.1`, `1.4.0`, `1.4.0-dev9`, `1.3.8-dev9..1.3.8-dev1`, `1.3.7`, `1.3.7-dev9..1.3.7-dev7`, `1.3.7-dev4`, `1.3.6`, `1.3.3-dev13`, and `1.3.3-dev12`; earlier entries (`1.4.2-dev5..1.0.1` outside that set) retain historical pre-`CF-201` structure.

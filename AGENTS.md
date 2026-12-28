# AGENTS.md

This file provides guidance to AI coding agents when working with code in this repository.

> [!CAUTION]
>
> **Never run `git checkout`, `git restore`, `git reset`, `git stash` or `git clean`. Ask first, every time — no exceptions, whoever's changes you think they are.** Reading git (`status`, `diff`, `log`, `show`) is always fine. Full rule and the incident behind it: `agent_conventions.md` (`.shared/dev_std/agent_conventions.md`).

## What This Theme Does

**Very Dark Black HA Theme** is a Home Assistant theme pack that provides pure black backgrounds with a choice of accent colors. The entire project ships as a single YAML file (`themes/very_dark_black_ha_theme.yaml`) that Home Assistant loads directly.

Available accent color variants: Blue, Cyan, Emerald, Green, Indigo, Orange, Pink, Red, Silver (monochrome), Violet, White (no accent). `Black with White` doubles as the base anchor all variants inherit from — it appears in the picker as a structural side-effect of HA's theme architecture and is a usable no-accent variant in its own right.

## Project Structure

```text
themes/very_dark_black_ha_theme.yaml          ← The entire theme (single file, ~660 lines)
docs/CAPABILITIES.md                          ← Architectural & functional capabilities dossier
docs/DEVELOPMENT.md                           ← Critical dev reference: pitfalls & architecture
docs/black_with_white.md                      ← Black with White: limits & change rules (read first)
docs/change_ref_ha_v2026_4.md                 ← HA 2026.4 frontend migration notes
docs/change_ref_ha_v2026_5.md                 ← HA 2026.5 Web Awesome component notes
docs/change_ref_ha_v2026_6.md                 ← HA 2026.6 Web Awesome radio component notes
docs/change_ref_ha_v2026_7.md                 ← HA 2026.7 — component behavior only, no token changes
docs/change_ref_ha_v2026_8.md                 ← HA 2026.8 — entity card color: state notes
docs/color_picks_202606.md                    ← Accent color selection rationale
docs/ha_compatibility.md                      ← HA version floor & frontend deprecation ledger
docs/changelog_local.md                       ← Working changelog notes
README.md                                     ← End-user installation and usage guide
hacs.json                                     ← HACS metadata
pyproject.toml                                ← Codespell and project tooling config
.prettierignore                               ← Skips Markdown so markdownlint owns .md
.validate/                                    ← Shared linter, prettier, and schema configs
.vscode/                                      ← VS Code settings and validation tasks
.github/workflows/validate.yaml               ← Shared workflow caller: CI validation
.ha/                                          ← GIT-TRACKED devcontainer config files
  mock_package.yaml                           ←   Mock entities (multi-domain HA package)
  ui-theme-test.yaml                          ←   Theme test Lovelace dashboard (6 views)
  mock_camera.png                             ←   Image for the View 6 mock camera
  showcase_package.yaml                       ←   Demo devices for the Showcase dashboard
  ui-showcase.yaml                            ←   Showcase dashboard (3 views), source of the screenshots
.devcontainer/.devconfig/                     ← GITIGNORED — runtime HA config dir
  configuration.yaml                          ←   Entry point; loads .ha/ files via packages
```

No build system, no scripts, no dependencies to install. Changes are made directly to the YAML file and reloaded in Home Assistant via `frontend.reload_themes`.

> **Note:** `.devcontainer/.devconfig/` is gitignored and never committed — it contains the HA database, `.storage/`, cache, and the `configuration.yaml` entry point. The files that matter for development are git-tracked in `.ha/` and referenced at their absolute container paths (`/workspaces/${PROJECT_NAME}/.ha/`): `mock_package.yaml` and `ui-theme-test.yaml` from `configuration.yaml`, and `mock_camera.png` from the Local File integration. `mock_package.yaml` is loaded via `homeassistant.packages:` (multi-domain entities, not just `template:`). `ui-theme-test.yaml` is a 6-view Lovelace dashboard (sections × 5, masonry × 1) referenced via its absolute container path in the dashboard config. The Showcase dashboard (`ui-showcase.yaml`, `showcase_package.yaml`) is loaded the same way. `check_theme_ui.py` checks both dashboards and requires six and three views. See `docs/DEVELOPMENT.md` Section 7 for the full devcontainer tracked-config approach, the Showcase setup, the screenshot script (`.workbench/take_theme_screenshots.py`, host only) and the View 6 setup steps. `.notes/info/theme_validation.md` describes the complete validation process.

## Commands

There are no Python tests for this project. Validation is handled by VS Code tasks (shared from the monorepo) and CI (shared GitHub Actions workflow). Attach no file to a theme release: HACS and the Marketplace install the theme from the repository.

### VS Code Tasks

Run via **Terminal → Run Task** inside the devcontainer:

| Task                           | What it does                                      |
| :----------------------------- | :------------------------------------------------ |
| **Validate All**               | Runs all validation tasks in sequence             |
| `YAML: Lint Project`           | yamllint against tracked YAML files               |
| `JSON: Verify All Files`       | `jq empty` on tracked JSON + `check-jsonschema --check-metaschema` on `.validate/*_schema.json` |
| `HACS: Verify Manifest`        | Schema-validates `hacs.json`                      |
| `HA: Check Config`             | Live HA config check against the running instance |
| `Markdown: Check Links`        | markdown-link-check on README                     |
| `Markdown: Lint (View Only)`   | markdownlint on all tracked `.md` files           |
| `Codespell: Check (View Only)` | Spell check (config from root `pyproject.toml`)   |
| `Zizmor: GitHub Actions Audit` | Security audit of `.github/` workflows            |
| `Prettier: Check (View Only)`  | Prettier format check on json, yaml (`.md` skipped via `.prettierignore`) |
| `Theme: Static Check`          | Checks theme variants, required tokens, `card-mod-theme` names, CSS braces and `.ha/` YAML; writes `.reports/theme_static.txt` |
| `Theme: Token Sweep`           | Runs the token sweep on the installed frontend; writes `.reports/theme_token_sweep.txt` |
| `Theme: Token Drift`           | Runs the token drift check on the installed frontend; writes `.reports/theme_token_drift.txt` |
| `Theme: Token Preview Check`   | Reads the two saved token reports of the preview instance; writes `.reports/theme_token_preview.txt` |
| `Theme: UI Check`              | Reports the verdict and age of the last host-side `check_theme_ui.py` runs (`.reports/theme_ui_check.txt` and `theme_ui_check_preview.txt`), and fails when a theme value changed after the run; it does not run the UI check itself |
| **Validate Fast (Docs & Style)** | Runs fast doc and style checks in sequence       |
| **Fix All Fast**               | Runs all auto-fix tasks and fast checks in sequence |

Python-specific tasks (`Ruff`, `Mypy`, `Pytest`, `Pre-commit`) are present in the shared task list but skip automatically for this project via `project.category = theme` in `.vscode/settings.json`. A skipped task writes its own report and shows as a neutral `–` in the summary, so a skip is distinguishable from a task that did not run.

Tasks are run headlessly inside the devcontainer via `docker exec` using `python3 .workbench/run_task.py "Fix All Fast"` (or `"Validate All"` / `"Validate Fast (Docs & Style)"`), citing the `.reports/` output per `agent_conventions.md` §1–2 (`.shared/dev_std/agent_conventions.md`). Only the Python-specific commands in §2 (`pytest`, `ruff`, `mypy`, `pre-commit`) do not apply here; the §2 `run_task.py` workflow applies in full.

## Theme File Architecture (2-Section YAML)

The single theme file uses YAML anchors/aliases to avoid duplication. The structure is strictly ordered — anchors must be defined before they are referenced. There are **two** top-level sections:

- **Base theme — `Black with White` (`<<: &base_logic`)**: The shared tokens sit in a block inside it, indented four spaces: backgrounds, card surfaces, dialogs, borders, dividers, typography, icons, inputs, color scales, energy/graph colors, named colors (`red-color`, `cyan-color`, etc.), and the global `card-mod-card` CSS block. That block IS the `&base_logic` anchor. `Black with White` is also a usable no-accent variant (white text, gray icons, HA semantic state colors). After the block, indented two spaces, it defines its own `primary-color` (`#aaaaaa`), `accent-color` (`#e0e0e0`) and `chat-background-color-user` (`#444444`), which no other variant inherits. Internally it is organized into numbered subsections 1–20 (`# --- 1. Named Colors ---` … `# --- 20. Global Card-Mod ---`), including the 1b/1c/4b/13b lettered inserts referenced elsewhere in this file.
- **Section B — Individual variants**: Each accent theme (e.g., `Black with Cyan`) extends the base via `<<: *base_logic` and only adds `primary-color`, `accent-color` (`var(--primary-color)`), `state-active-color`, and `card-mod-theme`. **Ten** variants, alphabetical to match the HA picker sort: Blue, Cyan, Emerald, Green, Indigo, Orange, Pink, Red, Silver, Violet. Orange additionally overrides `state-active-color`, `state-switch-active-color`, `state-plug-active-color`, and `state-binary_sensor-active-color` to Red (to avoid yellow-adjacent active states).

Counting note: **ten** Section B variants, but **eleven** entries in the HA picker — the base anchor `Black with White` is itself a named theme and therefore appears alongside them. The README's "11 sub-themes" is the picker count and is correct; do not reconcile the two numbers by changing either.

### Neutral Ramp — single source for repeated neutrals (Section 1c)

Every repeated neutral color (whites, greys, surfaces, borders) is defined **once** in the **Section 1c Neutral Ramp** as a `token-neutral-*` key, and nowhere else. Each definition does double duty:

- It is a **keyed token**, so HA auto-registers it as a CSS custom property (`--token-neutral-*`) that the `card-mod` blocks can read via `var()`.
- It carries a **YAML anchor** (`&base_white`, `&acc_charcoal`, etc.) for parse-time reuse in the plain YAML values below.

This mirrors the existing `token-rgb-*` and `token-size-radius-*` conventions. **Rules when touching neutrals:**

- Do **not** hardcode a repeated neutral hex anywhere else — alias the anchor (`*base_white`) in YAML values, or reference the CSS var (`var(--token-neutral-line-strong, #333333)`) inside `card-mod`. Add new repeated neutrals to Section 1c.
- The two distinct "whites" are intentional and must stay separate: `token-neutral-white` (`#ffffff`) = max-contrast emphasis (icons, input ink, dialog headings); `primary-text-color` (`#e1e1e1`) = body text. Do not merge them.
- One-off colors (used once) and inert `var(--primary-color, #aaaaaa)` fallbacks are deliberately left as literals — do not "consolidate" them.

### Optional Accent Emphasis (Section 4b) — intentional opt-in

Section 4b holds emphasis-text tokens (`ha-heading-card-title-color`, `ha-heading-card-subtitle-color`, `ha-card-header-color`) set to `var(--primary-color)`. `ha-heading-card-subtitle-color` is intentionally active by default so section heading subtitles pop with accent color on accent themes. Other emphasis tokens (`ha-card-header-color`, `ha-heading-card-title-color`) remain commented out as a **deliberate opt-in**: default behavior keeps card titles white; a user uncomments a line to route the accent onto card title text. The `card-header` accent hook is live via a var-with-fallback in the Section 20 `card-mod-card` (`var(--ha-card-header-color, #ffffff)`); keep that fallback so white stays the default. Section 13b similarly holds intentional per-state lock colors.

## Critical Rules When Modifying the Theme

These rules are enforced by Home Assistant's theme loader and will cause failures or log spam if violated. See `docs/DEVELOPMENT.md` for full detail.

1. **Every top-level key is a theme name** — there is no way to hide a theme from the UI picker.
2. **All values must be strings** — never nest a dict inside a theme block; HA's config loader will crash on restart.
3. **Anchors before aliases** — YAML is processed sequentially. An alias (`*acc_red`) must appear after its anchor (`&acc_red`) in the file.
4. **No duplicate keys across anchor merges** — if a token is defined in the base anchor (`base_logic`), do NOT redefine it in any Section B variant, even with the same value. HA logs a warning per theme for every duplicate. Before adding a token to a variant, grep for it in the base anchor first.
5. **Do not add `primary-color`, `accent-color`, `state-active-color`, or `card-mod-theme` to the `&base_logic` block** — these vary per variant. They belong in Section B and, for `Black with White`, in its own lines after the block.
6. **Indentation decides who receives a setting** — four spaces is the shared block, inherited by all eleven themes; two spaces is `Black with White` only. A shared setting typed with two spaces loads without a warning and is missing from the other ten. `Theme: Static Check` fails on it. A setting meant only for `Black with White` that the other ten do not define is also listed in `BASE_ONLY_KEYS` in `dev-workbench/workbench/check_theme_static.py`.
7. **`card-mod-theme` must exactly match the HA picker name** — e.g. `"Black with Violet"` not `"Black Violet"`. Mismatch silently breaks card-mod theme profile tracking.
8. **Quote any value containing `#`** — in YAML an unquoted value ends at a space followed by `#`; the rest becomes a comment. `ha-color-primary-05: hsl(from var(--primary-color, #aaaaaa) …)` silently loads as `hsl(from var(--primary-color,` — broken CSS on **every** theme in the file, not just the one being edited. Always write `"…"` around a value that contains a hex color inside a `var()` fallback. See YAML Standards below for how to detect it.
9. **Read [`docs/black_with_white.md`](docs/black_with_white.md) in full before proposing any change to `Black with White` or `Black with Silver`**, or to a base key that reads `--primary-color`, `--accent-color` or `--state-active-color`. It lists the accepted limits, the rejected fixes and what must be shown first. This applies to reviews, triage, tasks and direct edits.

## YAML Standards (for linting)

Rules come from `.validate/.yamllint` (`extends: default`, with `document-start: disable`, `line-length: disable`, and `comments: min-spaces-from-content: 1`). Notably:

- **No `---` document start** — `document-start` is disabled to match Home Assistant convention (HA does not use it). Do not add `---` to the theme file.
- **No line-length limit** — `line-length` is disabled, so aligned token blocks (e.g. the Section 1c Neutral Ramp) may exceed 80 characters. Do not reflow or split lines purely to satisfy an 80-char rule; it is not enforced.
- **No trailing whitespace** (still enforced by the `default` ruleset).
- **Inline comments** need at least one space from content.

### Detecting the `#` truncation trap (Critical Rule 8)

`yamllint` reports one `missing starting space in comment` warning per affected line — it is parsing the discarded remainder as a comment. That is the signature:

```bash
yamllint -c .validate/.yamllint themes/
```

Two things make this dangerous. It is a **warning, not an error**, so a broken file still passes CI. And `codespell` cannot see it at all — a spell checker is not a validator. After editing any value containing `#`, run `yamllint` and confirm the value survives:

```bash
python -c "import yaml; d=yaml.safe_load(open('themes/very_dark_black_ha_theme.yaml')); bad=[(t,k,v) for t,m in d.items() for k,v in m.items() if isinstance(v,str) and v.rstrip().endswith(',')]; assert not bad, bad; print('OK')"
```

A value ending in `,` is truncated. This occurred on 2026-08-02 and broke 20 tokens across all 11 themes.

## HA Version Compatibility

| HA Version | Feature Added |
| :-- | :-- |
| 2022.11+ | Core dark backgrounds, cards, sidebar |
| 2025.1+ | Inputs, dialogs, modern card layouts |
| 2026.4+ | Dynamic HSL color scales (`hsl(from var(...) ...)`) |
| 2026.5+ | Web Awesome tokens: `ha-switch`, `ha-checkbox`, `ha-progress-bar` |
| 2026.6+ | Web Awesome tokens: `ha-radio-group`, `ha-radio-option` |
| 2026.7+ | Component behavior only — no token changes |
| 2026.8+ | `ha-bottom-sheet-*` tokens (adaptive dialogs). `paper-item-icon-color` no longer referenced by the frontend; `state-icon-active-color` unused since 2022.12 (developer blog, 2022-12-07) |
| 2027.1+ | `energy-heat-color` and `ha-resize-handle-active-color` |

The `hsl(from ...)` relative color syntax used for the `ha-color-neutral-*` and `ha-color-primary-*` scales requires HA 2026.4+ and a modern browser.

Verified against HA 2026.12.3 and the 2027.1 development version on 2026-12-27 (UI check, 0 issues on both). Per-version notes are in `docs/change_ref_ha_v2026_*.md`.

## Adding a New Accent Color Variant

1. Define an anchor for the new color hex in the base theme (follow the existing `&acc_*` naming pattern, alongside the other named color anchors at the top of `base_logic`).
2. Add a corresponding `*-color` named color token in that same block (e.g., `lime-color: &acc_lime "#..."`).
3. Add the new theme entry at the end of Section B:

   ```yaml
   Black with Lime:
     <<: *base_logic
     card-mod-theme: "Black with Lime"
     primary-color: *acc_lime
     accent-color: var(--primary-color)
     state-active-color: var(--primary-color)
   ```

## card-mod Integration

`card-mod` (optional dependency) is used in the `card-mod-card` block in the base theme to inject global CSS. Key behaviors:

- Forces all `ha-card` elements to a black background with the theme border.
- Explicitly sets `background: transparent; border: none` for cards intended to be transparent: `hui-heading-card`, `mushroom-title-card`, `mushroom-chips-card`, `.type-custom-bubble-card`, `hui-conditional-card`, `hui-glance-card`. `button-card` is not on the list: it keeps the default background and border, which mark the edge of a control on a black page.
- Applies custom scrollbar styling and `-webkit-font-smoothing: antialiased`.
- `card-mod-more-info` overrides dialog heading/surface text to pure white (needed for black backgrounds; standard themes don't require this).
- References both native HA tokens (`var(--ha-card-background)`, `var(--divider-color)`) **and** the theme's own Neutral Ramp tokens (`var(--token-neutral-line-strong, #333333)`, `var(--token-neutral-deep, …)`, `var(--token-neutral-white, …)`). Theme-defined tokens in `card-mod` are a sanctioned pattern as of the Section 1c consolidation — always keep the literal `var()` fallback so the block still renders if a token is unset.

Avoid deep shadow-DOM selectors (e.g., `ha-card-picker $ ha-sub-page`) — they break when HA updates its component structure. Prefer CSS tokens (native HA tokens, or the theme's `--token-neutral-*` ramp with a literal fallback) over hardcoded hex literals.

## Modern Token Migration Context

HA is migrating from `paper-` / `mdc-` variables to **Web Awesome** (Shoelace/Lit) and **Material 3** tokens. When a UI element appears unstyled after an HA update, the likely cause is a renamed or new token. Reference themes used for comparison: [`Frosted Glass`](https://github.com/wessamlauf/homeassistant-frosted-glass-themes) [`Graphite`](https://github.com/TilmanGriesel/graphite) and [`HA-LCARS`](https://github.com/th3jesta/ha-lcars). `theme_review.md` reads all three repositories online; the `.notes/ref_themes/` copies are dated 2026-06-27 history and are not a source.

Token hierarchy for icons — all three are defined **once in the base anchor** (Section 4) as `var(--primary-color, #aaaaaa)`, so each variant picks up its own accent through the merge. Do **not** redefine them per variant: there is no "Section C", and duplicating a base key into a Section B variant violates Critical Rule 4 and makes HA log a duplicate-key warning for every theme in the file.

- `state-icon-color` — **the live token on HA 2026.8.** The only one of the three the compiled frontend still references
- `paper-item-icon-color` — **legacy.** Zero occurrences in the 2026.8 bundles. Retained for older HA
- `state-icon-active-color` — **legacy.** Unused since 2022.12 (developer blog, 2022-12-07); zero occurrences in the 2026.8 bundles. Retained for HA 2022.11

Modern HA also builds per-domain icon colors at runtime as `--state-<domain>-<state>-color`, which take precedence over the tokens above. A literal search for those names in the bundles finds nothing — they are constructed from template strings, so absence from a grep does not mean absence from the product.

Keep all three (see Backward compatibility below), but when diagnosing an icon color on 2026.8, `state-icon-color` is the one that matters.

**Backward compatibility:** Keep old/superseded tokens (`paper-*`, `mdc-*`). They fail silently on newer HA — no warnings, no visual impact. Removing them breaks older HA versions. Only remove if a token actively causes a conflict or warning.

**New token classification — always check before adding:**

- **Category A** (hardcoded component default): add only if the default looks wrong on black.
- **Category B** (component defaults to `var(--primary-color)`): add only when the main color is wrong for that item. Without the token the item shows the main color of the variant, which is `#aaaaaa` on `Black with White`. `Theme: Token Drift` lists these tokens as information.
- **`:host` trap**: some components redeclare tokens internally via `:host { --token: var(--primary-color) }`, overriding any inherited value. Such a component follows `--primary-color`: the accent on the accent variants, `#aaaaaa` on `Black with White`.

See `docs/DEVELOPMENT.md` Section 5 for full detail and examples.

## Development Environment

The project uses a VS Code devcontainer running a live Home Assistant instance for manual theme testing. The container image is `ha-dev-base:latest`. Theme changes take effect immediately without restarting HA — reload via `Tools → YAML → Reload Themes` or the `frontend.reload_themes` service call.

### Interrogating the running HA instance

Use **HAB → MCP → Script**, in that order — the full protocol (the host-side `hab` executable, its per-project credential trap, the availability pre-flight) is in shared conventions §3 (`.shared/dev_std/agent_conventions.md`). For this project the common needs are reading theme state and forcing a reload; both work over any of the three.

**After any modification, follow the post-modification process** — see `.shared/prompts/post_mod_process.md`. Specify a `SCOPE` when invoking it. Python-specific steps (mypy, pytest, pre-commit, ruff) skip automatically — `project.category = theme` guards them in the shared task definitions.

The SCOPE table below is **theme-specific** and replaces the integration table in the shared conventions file — the `Full` and `Complete` rows differ because there is nothing Python to run.

| SCOPE      | What runs                                                              |
| :--------- | :--------------------------------------------------------------------- |
| `None`     | Changes only — no validation                                           |
| `Basic`    | HA restart + error check + lint/format fixes                           |
| `Full`     | Basic + YAML lint, Prettier, codespell, HACS manifest, markdown checks |
| `Complete` | Full + Zizmor audit                                                    |

For rapid visual iteration between restarts, trigger a theme reload without restarting:

- Call `ha_call_service` with domain `frontend`, service `reload_themes`

### Switching themes — check the profile first

`frontend.set_theme` sets the **backend default** only. An explicit theme selected in the user's HA profile **overrides it and the call is silently ignored** — the service still returns success. This is deliberate Home Assistant behavior: a backend action never overwrites a user's own choice. Since Home Assistant 2026.2 that choice is saved to the user and applies on all of their devices; before, it applied to one browser. No service call clears it, and writing the value directly does not survive a reload.

Before switching themes, check — and if a theme is set, ask the user to clear it (**Profile → Theme → X**, leaving _Use default theme_) rather than trying to work around it:

```javascript
document.querySelector("home-assistant").hass.selectedTheme; // {theme: ""} = OK
document.documentElement.__themes.cacheKey; // what is ACTUALLY applied
```

Two related traps: `frontend.set_theme` needs `"mode": "dark"` when a dark-mode default is set, and the `theme-test` dashboard pins per-card themes in places, so a card may not reflect the page theme. Full detail and the five-layer precedence order are in `.shared/prompts/theme_review.md` STEP 0.

### Skill Prompts

The shared prompt catalogue is listed in shared conventions §3 (`.shared/dev_std/agent_conventions.md`) — `devcon_run_gen.md` for arbitrary commands inside the devcontainer, `post_mod_process.md` for the SCOPE-driven validation pass. Container identity values (`CONTAINER_NAME`, `PROJECT_DIR`) are in `.devcontainer/.env`.

One prompt is specific to this project: `.shared/prompts/theme_review.md`, the theme review. Its `SCOPE` selects the reference-theme read, the Home Assistant frontend issue and PR read, the live measurement, or all three (the default). `LIVE_TARGET` selects the instance on port 8123: `preview` (the default, `ha-beta-dev`) or `vdbt` (this devcontainer). For `live` and `all`, Step 0 stops unless that container holds the port and each gated validation report is less than 3 days old. The live measurement reads the target's gated UI lane report and token reports, then uses Playwright to inspect component shadow DOMs, read `adoptedStyleSheets` and cross-reference the theme YAML for invalid `var()` chains, dead tokens and missing Category B overrides. Findings go to `.notes/info/theme_findings_register.md`, with source baselines in `.notes/info/theme_overview.md`, and are decided by `.shared/prompts/external_findings_triage.md`.

## README Known Decisions

These are deliberate choices in `README.md`. Do not raise findings against them in any review (including readme_review), in any section.

- **"Sections" terminology** — "Sections" in the README means the HA Sections view type (introduced HA 2024.3). It is the standard term. Do not flag it as ambiguous.
- **`Black with White` in picker** — `Black with White` appearing in the picker alongside the accent variants is a structural consequence of HA's theme architecture (the base anchor must be a named theme entry). It is intentionally treated as a usable no-accent variant, not flagged as an error or infrastructure artifact. Do not flag its presence or description as a limitation finding.
- **Marketplace exclusion markers** — the `<!-- ha-marketplace:exclude-start -->` and `<!-- ha-marketplace:exclude-end -->` comments around the Marketplace / HACS and Manual Installation subsections hide those steps on the Marketplace page (Home Assistant 2026.12+), which has its own install button. The Installation heading, the `card-mod` step, the picker tip and Updating stay outside the markers because they apply to Marketplace readers. Do not remove or move the markers.
- **Themes block and restart in the FAQ only** — the `frontend: themes:` block and the restart after adding it are in the FAQ entry "Theme does not appear in the picker", not in Installation, because new installations have included the block since Home Assistant 2022.11. The restart is kept as the one instruction that is safe on every version. Do not flag it as unnecessary or propose moving the block back. The evidence is in `.notes/info/theme_loading.md`.
- **Automations for Theme Changes navigation table** — the scenario/trigger/jump-to table in the Automations for Theme Changes section is intentional structure. Do not flag it as redundant or suggest removing it.
- **card-mod documentation — deliberately omitted** — the theme lists card-mod as optional but includes no limitations section, no visual comparison, and no "without card-mod" caveats. This is intentional: the visual difference on modern HA is not perceptible. Do not flag the absence of card-mod limitation content as a missing information finding (2a), and do not flag any card-mod-adjacent wording as suggesting features are "inactive" or broken without it.

## Shared Conventions

Markdown rules (the single-codepoint emoji ban for headings), temporary-file placement, the no-nuclear-restart rule, and progress reporting are centralized — see `.shared/dev_std/agent_conventions.md` §5–7. Sections 1–4 of that file are integration-specific; only §1 (`docker exec`) and §3 (HA interrogation) apply here, and the Python tooling in §2 and §4 does not.

- **[!] Note:** If you edit files inside directory junctions (`.notes/` or `.shared/`), do not run container validation on them. Validate them on the Windows host from the `shared/` folder.

The emoji rule matters for this project in particular: `README.md` uses emoji in almost every heading.

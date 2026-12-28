# Home Assistant Theme Development: Lessons Learned & "What Not To Do"

This document serves as a technical reference based on the development of the "Very Dark Black" theme pack. It highlights common pitfalls that can break Home Assistant's configuration or cause UI accessibility issues.

## 1. YAML Standards & Linting

Validation is `yamllint` configured by `.validate/.yamllint` (`extends: default`) with two `default`-rule relaxations chosen to match Home Assistant convention:

- **Document Start**: `document-start` is **disabled**. Home Assistant does not use the `---` document-start marker, so the theme file intentionally omits it. Do **not** add `---`. (This was flipped from the original "always add `---`" stance once the linter was aligned to HA — a bare `---` is not wanted here.)
- **Line Length**: `line-length` is **disabled**. Long lines are allowed — for example, the aligned Section 1c Neutral Ramp token block exceeds 80 characters by design. Do not reflow or split lines solely to satisfy an 80-char limit; splitting genuine CSS shorthand (`border` → `border-width`/`-style`/`-color`) is still fine for readability, but it is not required by the linter.
- **Trailing Spaces**: Still enforced by the `default` ruleset — never leave spaces at the end of a line.
- **Comment Spacing**: `comments: min-spaces-from-content: 1` — inline comments need at least one space before the `#`.

## 2. Shared Configs & Hidden Anchors

Home Assistant's theme loader is unique and highly restrictive.

**`Black with White`:** read [`black_with_white.md`](black_with_white.md) before proposing any change to this variant, to `Black with Silver`, or to a base key that reads `--primary-color`.

- **The "Every Key is a Theme" Rule**: Every top-level key in a theme file is treated as a selectable theme name in the HA UI. There is no mechanism to hide or exclude a theme from the picker — the base anchor theme (`Black with White`) will always appear alongside the accent variants. The pragmatic solution is to give it a sensible name and treat it as a usable variant. Do NOT add `primary-color` or `accent-color` to the `&base_logic` block — every variant also defines them, and HA will log a duplicate key warning for every theme in the file. `Black with White` defines its own values after the block.
- **The Indentation Rule**: `Black with White` holds the shared settings in a block (`<<: &base_logic`, four spaces) and its own settings after it (two spaces). A shared setting typed with two spaces loads without a warning and is missing from the other ten variants. `Theme: Static Check` fails on it, and on a setting defined both in the block and in a variant.
- **The "Everything is a String" Rule**: Home Assistant expects every variable inside a theme to be a string (representing a CSS variable).
  - **CRITICAL FAILURE**: Do NOT nest dictionaries (like a palette block) inside a theme block. This will crash the Home Assistant configuration loader and prevent a restart.
- **Execution Order (Anchors vs. Aliases)**: YAML is processed sequentially within a file.
  - **CRITICAL FAILURE**: You MUST define an anchor (e.g., `&acc_red`) _before_ you reference it with an alias (e.g., `*acc_red`). Defining anchors at the bottom of a large shared configuration while referencing them at the top will cause a fatal "undefined alias" error that prevents HA from starting.
- **Inheritance (Anchors/Aliases)**: To avoid "Duplicate Key" warnings, ensure that your base anchor contains _only_ shared settings. If the base anchor defines a property (e.g., `state-active-color: var(--primary-color)`) and a sub-theme overrides it (e.g., `*acc_red`), HA's restrictive loader will log a warning.
  - **The Fix**: Remove the key from the base config entirely and explicitly define it in every variant. Use a comment in the base config to document the intended default.
  - **Gotcha — variant redefining base anchor tokens**: Any token already defined in the `base_logic` block must NOT be redefined in a Section B accent variant, even with an identical value — HA will still warn. Before adding a token to any variant, grep for it in the base anchor first.

### How Theme Files Are Loaded

- **The block is required**: Home Assistant loads theme files only when `configuration.yaml` contains `frontend:` with `themes: !include_dir_merge_named themes`. New installations have contained it since 2022.11 ([PR 80937](https://github.com/home-assistant/core/pull/80937)). An upgrade does not add it to an older installation.
- **`frontend.reload_themes` reads `configuration.yaml` again**: it applies the themes and no other change in that file. The block itself takes effect with a reload, tested on 2026.12.3.
- **Sub-folders are searched**: a theme file loads from any folder below `themes`. A second copy in a sub-folder is therefore also loaded.
- **User instructions**: ask for a restart after the block is added, because a restart is safe on every version. Keep the block and the restart in the README FAQ, not in the install steps.

The history, the tests and the comparison with other themes are in `.notes/info/theme_loading.md`.

## 3. UI Accessibility & Polish

Dark themes often suffer from "White-on-White" text issues or "Dead Flat" backgrounds.

- **Contrast Ratios (WCAG AA)**: On a pure black (#000000) background, secondary text needs to be at least `#a8a8a8` to safely pass WCAG AA contrast guidelines (~8:1). Standard grey (#9b9b9b) is often too close to the threshold for comfortable reading in all lighting conditions.
- **Hover/Selection States**: Home Assistant's Material Design components use specific tokens for list highlights.
- **The Fix**: Explicitly set `mdc-list-item-selected-container-color` to a dark charcoal or your accent color.
- **Browser Rendering**: Always include `-webkit-font-smoothing: antialiased` in your `card-mod` host styles. This prevents light text from "blooming" or blurring against pure black backgrounds, keeping it crisp and legible.
- **Depth on Flat Surfaces**: A pure black (`#000000`) interface can feel "dead" without subtle lighting. Use `box-shadow: inset 0 1px 4px rgba(255, 255, 255, 0.05)` on inputs and fields to create a tactile "cut-out" effect that respects the dark aesthetic.
- **Standardized Borders**: Use a low-opacity white (e.g., `rgba(255, 255, 255, 0.12)`) for borders rather than off-white. This provides consistent luminance and visibility across different screen technologies (OLED vs. IPS).

- **Readable text or icon on a fill**: check both sides of the pair before changing one. Home Assistant uses one fill token in several components, and some of them use the same token as an icon color. Compare every use in the frontend source and on screen, in all eleven variants. Text needs a contrast of 4.5:1 and an icon needs 3:1.

### Known Issues, Will Not Fix

These items have a low contrast and no theme setting that corrects them without a side effect. They are accepted. Propose a change only when a Home Assistant release adds a separate setting for the item, or changes the color it draws.

| Item | Variants | Contrast | Reason not fixed |
| :-- | :-- | :-- | :-- |
| "Disabled" label on a trigger, condition or action in the automation editor: white text on light gray | All 11 | 1.4:1 | The label background, `ha-color-fill-neutral-loud-resting`, is also the color of menu and row icons on the integration pages. A gray dark enough for the label, `#767676`, dims those icons from 15:1 to 4.6:1. Dark text through `ha-color-on-neutral-loud` makes toast messages unreadable |
| Power icon of an active toggle helper (`input_boolean`) in More Info: white on `#e0e0e0` | Silver | 1.3:1 | Home Assistant draws the icon in fixed white. A darker `state-active-color` turns active icons gray, close to the gray of inactive icons |
| Icon or text on the active part of a toggle or selector in the main color, for example on a tile or the Security page of Home Assistant 2027.1: white on the main color | Silver, White | 1.3:1, 2.3:1 | Home Assistant draws the icon in fixed white. The position of the active part also shows the state |
| Padlock icon of a locked lock in More Info: white on the main color | Silver, White | 1.3:1, 2.3:1 | Home Assistant draws the icon in fixed white. A gray dark enough for it, `#949494`, is the color of an unlocked lock, so the color no longer shows the state |

The state is readable in each case. The text of a disabled row is struck through, and More Info shows the state in large text above the control.

White text and icons on the main color of `Black with Cyan`, `Black with Orange` and `Black with Green` are below 3:1 and are accepted. White on Home Assistant's amber, for example an active switch, is 1.6:1 and is the same in the default theme. The accepted limits of `Black with White` and `Black with Silver` are in [`black_with_white.md`](black_with_white.md) section 5.

### State Colors Left at the Home Assistant Default

A color that tells the user which state a device is in stays at the Home Assistant default, unless the accent can replace it without hiding the state. Propose a change only when Home Assistant changes the color or its meaning.

| Item | Default | Reason not themed |
| :-- | :-- | :-- |
| Thermostat modes, `state-climate-*-color` | Heat is deep orange, cool is blue, heat/cool is amber, auto is green, dry is orange, fan only is cyan | One accent for every mode hides the difference between heating and cooling. An accent for heat alone makes heating look like cooling in `Black with Blue`, and close to it in `Black with Cyan` and `Black with Indigo`. Of nine published themes read on 2026-12-27, none uses its accent for heating |
| Icon of a switch that is on, in an entities card, `state-switch-active-color` | Amber | The icon shows the state, and the switch beside it uses the accent. `Black with Orange` sets this color to red, because amber is close to its accent |

The thermostat decision was first made when the lock colors were added, and was reviewed and confirmed on 2026-12-27. A dashboard that needs a thermostat in the accent color can use a tile card with `color: primary`.

## 4. Icon & Component Scaling

- **Granular Radius**: Avoid a single global `border-radius`. Implement a scale (e.g., `token-size-radius-small: 8px`, `medium: 12px`, `large: 16px`) to differentiate between small interactive elements (buttons/inputs) and large structural components (cards).
- **Variable Hierarchy**:
  - `paper-item-icon-color`: The legacy/standard variable for most icons.
  - `state-icon-color`: Controls icons in their "neutral" or "inactive" states.
  - `state-icon-active-color`: Controls icons when an entity is "On" or active.
- **Best Practice**: Define these variables once in the shared block as `var(--primary-color, #aaaaaa)`. Each variant then shows its own accent (Red, Green, etc.). Do not repeat them in a variant, because Home Assistant logs a duplicate key warning for each one.

### Single-Source Neutral Tokens (the "Neutral Ramp")

Repeated neutral colors (whites, greys, surfaces, borders) should be defined **once** and referenced everywhere else, never re-typed as literals. This theme collects them in a **Neutral Ramp** (Section 1c) where each `token-neutral-*` key is a single source that works through **both** reuse mechanisms at once:

- **YAML anchor** (`&base_white`, `&acc_charcoal`, …) — parse-time reuse. Alias it (`*base_white`) in ordinary YAML values. Invisible to CSS.
- **Keyed token** — because every theme key auto-registers as a CSS custom property, the same definition is reachable as `var(--token-neutral-white)`, **including inside `card-mod` blocks**.

This is the key distinction: a YAML anchor **cannot** be referenced from a `card-mod` CSS string (anchors are resolved at YAML parse time, before any CSS exists). Only a keyed token becomes a `--custom-property` that `card-mod` can read. So to feed a color into `card-mod` from a single source, it must be a token key, not merely an anchor. Pattern (always keep the literal fallback):

```yaml
# Section 1c — one definition, two reuse paths
token-neutral-line-strong: &acc_charcoal "#333333"

# YAML value elsewhere → anchor alias
ha-switch-border-color: *acc_charcoal

# card-mod CSS → CSS var with literal fallback
card-mod-card: |
  :host { --scrollbar-thumb-color: var(--token-neutral-line-strong, #333333) !important; }
```

**Guidelines:**

- Add a new repeated neutral to Section 1c; do not scatter its hex. One-off colors (used once) stay inline — anchoring them adds indirection with no dedupe benefit.
- Keep `token-neutral-white` (`#ffffff`, max-contrast emphasis: icons, input ink, dialog headings) separate from `primary-text-color` (`#e1e1e1`, body text). Same "whiteness", different roles.
- Leave inert `var(--primary-color, #aaaaaa)` fallbacks as literals — they only render if `--primary-color` is unset, which is not the case on any variant, so they are not drift.
- Mirrors the pre-existing `token-rgb-*` and `token-size-radius-*` conventions — the ramp is the same idea applied to neutrals.
- **Verify refactors with an anchor-resolution diff**: a consolidation must not change any resolved value. Load the YAML before and after with a parser that resolves anchors, and assert every existing key maps to the same value (only intentionally-edited `card-mod` strings should differ).

## 5. Modern Token Migration (2025-2026+)

Home Assistant is moving away from legacy `paper-` and `mdc-` variables toward **Web Awesome** (Shoelace/Lit) and **Material 3** tokens.

- **Web Awesome (2026.4+ Shift)**: The 2026.4 release introduces a shift toward **Semantic Surface Tokens**.
  - `wa-color-surface-raised`: Controls the background of elevated elements like dropdown menus.
  - `ha-color-fill-neutral-[quiet|normal]-[resting|hover|active]`: These tokens handle the hover and interaction states for menus and list items. Mapping these is critical to prevent "white-on-white" invisibility in the new UI.
- **Material 3 Semantic Tokens**: Modern components increasingly use the `md-sys-color-*` palette.
  - `md-sys-color-on-surface-variant`: Essential for secondary text visibility.
  - `md-sys-color-outline-variant`: Controls borders in new M3-style cards.
  - `md-sys-color-[error|warning|success|info]`: Essential for semantic feedback in logs and status chips.
- **Dynamic Color Scales (HSL Power)**: Instead of manually defining 10+ shades of every color variant, use CSS `hsl(from var(...) ...)` to dynamically generate 05-95 scales.
  - **NOTE**: The `hsl(from ...)` syntax requires HA 2026.4+ and a modern browser.
  - **Example**: `ha-color-primary-20: hsl(from var(--primary-color) h s calc(l * 0.40))`

### Backward Compatibility — Keep Old Tokens

Old and superseded tokens (e.g. `paper-*`, `mdc-*` from legacy components) must be **kept** in the theme even after the components that used them are removed from HA. These tokens fail silently on newer HA versions — they set a CSS custom property that nothing reads, causing no warnings, no visual glitches, and no YAML errors. Removing them breaks backward compatibility for users still on older HA versions.

Only remove a token if it actively causes a problem (e.g. a naming collision with a new token, or a verified YAML warning). Deprecation alone is not sufficient justification for removal.

### New Token Decisions — Category A vs Category B

When a new component or token is identified (e.g. through an HA release note, a `change_ref_*` doc, or a theme drift investigation), classify it before deciding whether to add it:

#### **Category A — Token has a hardcoded component default**

The component's internal CSS provides a concrete fallback value independent of the theme, e.g. `background: var(--new-token, #1a73e8)`. If the theme does not set `new-token`, the component uses its own default. Approach: **reactive** — add only if the default looks wrong on this theme.

#### **Category B — Token chains to a theme-owned variable (especially `--primary-color`)**

The component's internal CSS defaults to `var(--primary-color)` or another theme token, e.g. `background: var(--new-token, var(--primary-color))`. For accent themes this works correctly. For the base theme (`Black with White`), `--primary-color` is `#aaaaaa`, so a token that is not set shows gray. Approach: add only when the main color is wrong for that item. `Theme: Token Drift` lists these tokens as information and fails only when a variant has no main color.

To determine which category: inspect the component's shadow DOM `adoptedStyleSheets` in DevTools (or run the `theme_review.md` Playwright script). Look at what the internal CSS fallback resolves to — a hardcoded color (Category A) or a `var(--primary-color)` chain (Category B).

**Important:** the `:host` re-declaration trap. Some components set their own token internally via a `:host` CSS rule, e.g. `:host { --control-switch-on-color: var(--primary-color) }`. This overrides any inherited value — an external `control-switch-on-color` set by the theme is ignored. For these components, the only path is through `--primary-color` itself. These components show `#aaaaaa` on `Black with White`, the `primary-color` that variant defines after the shared block.

## 6. Card-Mod & Component Exclusions

Global background styling for `ha-card` can cause "background stacking" issues with modern custom cards.

- **The Problem**: Applying a solid black background to all `ha-card` elements will break cards intended to be transparent (Mushroom Title, Bubble Card containers).
- **The Fix**: Add explicit `:host(...) ha-card` exclusions in your global `card-mod-card` block to set `background: transparent !important` and `border: none !important` for:
  - `hui-heading-card`
  - `mushroom-title-card` / `mushroom-chips-card`
  - `.type-custom-bubble-card`
  - `hui-conditional-card`
  - `hui-glance-card`
- **Brittle Selectors**: Deep DOM traversal (e.g., `ha-card-picker $ ha-sub-page ...`) is extremely brittle and will break when HA updates its internal component structure. Use native CSS tokens whenever possible, and clearly document these selectors as high-maintenance items.

## 7. Devcontainer — Tracked Config Files (`.ha/`)

The devcontainer mounts the entire project workspace at `/workspaces/${PROJECT_NAME}` inside the container, alongside the HA config dir at `/config` (mapped from `.devcontainer/.devconfig/`). This means HA can reference files anywhere in the project tree using absolute container paths.

The files that are important for development are git-tracked in `.ha/` rather than buried in the gitignored `.devconfig/`:

| File | Tracked path | Container path | How HA loads it |
| :-- | :-- | :-- | :-- |
| Mock entities | `.ha/mock_package.yaml` | `/workspaces/${PROJECT_NAME}/.ha/mock_package.yaml` | `homeassistant.packages:` in `configuration.yaml` |
| Test dashboard | `.ha/ui-theme-test.yaml` | `/workspaces/${PROJECT_NAME}/.ha/ui-theme-test.yaml` | Absolute `filename:` in the dashboard config |
| Mock camera image | `.ha/mock_camera.png` | `/workspaces/${PROJECT_NAME}/.ha/mock_camera.png` | `local_file` camera `file_path` for View 6 (`camera.mock_camera`) |
| Showcase devices | `.ha/showcase_package.yaml` | `/workspaces/${PROJECT_NAME}/.ha/showcase_package.yaml` | `homeassistant.packages:` in `configuration.yaml` |
| Showcase dashboard | `.ha/ui-showcase.yaml` | `/workspaces/${PROJECT_NAME}/.ha/ui-showcase.yaml` | Absolute `filename:` in the dashboard config |

### Why `packages:` and not `template:`

`mock_package.yaml` uses HA's `homeassistant.packages:` mechanism because it defines entities across multiple domains (`template:`, `input_boolean:`, `input_number:`, `input_select:`, `media_player:`, etc.). A `!include` under `template:` would only load template-domain entities — `packages:` loads a full mini-config with any combination of domains.

In `configuration.yaml`:

```yaml
homeassistant:
  packages:
    theme_test_mocks: !include /workspaces/very-dark-black-ha-theme/.ha/mock_package.yaml
```

### Why absolute paths work

HA's YAML `!include` tag resolves paths using Python's `os.path.join(current_dir, path)`. When the path argument starts with `/`, it overrides the base directory — so absolute paths work regardless of where `configuration.yaml` lives. The same principle applies to the Lovelace dashboard `filename:`.

### `.devconfig/` remains gitignored

`configuration.yaml` (the HA entry point) stays in `.devconfig/` — it cannot be relocated. Everything else that changes rapidly (database, `.storage/`, cache, generated files) also stays there and stays gitignored. Only the authored files in `.ha/` are tracked.

### Showcase dashboard and screenshots

The Showcase dashboard is the source of the screenshots for the README and forum posts. It is separate from the test dashboard, so a change to a screenshot does not remove a test. `check_theme_ui.py` checks both dashboards and stops when either one is missing.

A new or reset `.devconfig/` needs these lines in `configuration.yaml`, under the existing keys, and a Home Assistant restart:

```yaml
lovelace:
  dashboards:
    vdbt-showcase:
      mode: yaml
      title: Showcase
      icon: mdi:home
      show_in_sidebar: true
      filename: /workspaces/very-dark-black-ha-theme/.ha/ui-showcase.yaml

homeassistant:
  packages:
    showcase_mocks: !include /workspaces/very-dark-black-ha-theme/.ha/showcase_package.yaml
```

With the devcontainer running, `uv run .workbench/take_theme_screenshots.py` on the host saves seven images to a new folder, `.reports/screenshots/<date>-<time>/`. Image names limit the run, as in `uv run .workbench/take_theme_screenshots.py phones`. `--accent` sets the accent of the `single` image. The image `social` is the GitHub social preview, which is also uploaded by hand under Settings > General > Social preview. File names are the same in every run, so an image is put into use by copying it over the one in `.github/images/`. The script does not write there. The script and its tests are in `dev-workbench`.

- **Fixed content**: Device values do not change, so a difference between two versions comes from the theme or from Home Assistant.
- **Graphs**: The script supplies 24 hours of history in its own browser. The graphs are nearly flat when the dashboard is opened by hand.
- **Entity prefix**: Every showcase entity ID starts with `vdbt_showcase_`. `check_theme_ui.py` opens the alphabetically first entity of each domain, and the prefix keeps its choice on the entities of `mock_package.yaml`.
- **Accent on cards**: The dashboard sets `color: primary` on tiles and the main color on gauges. Without these card options, Home Assistant uses its own state colors.

### View 6 setup after a devcontainer rebuild

View 6 (`Custom Cards & Media`) and the to-do cards on the other views depend on cards and integrations stored in `.devconfig/`. A new or reset `.devconfig/` needs these steps:

1. Install the six Marketplace cards: `card-mod`, `mushroom`, `bubble-card`, `button-card`, `mini-graph-card` and `apexcharts-card`.
2. Create the placeholder `/config/www/bubble/bubble-modules.yaml`. Without it, Bubble Card logs a 404 error.
3. Add the integrations below in **Settings → Devices & services**.
4. Create the area `Environment` and assign the Met.no device to it. The View 6 area card uses `area: environment`.

| Integration | Setting | Entity the dashboard expects |
| :-- | :-- | :-- |
| Met.no (`met`) | Home location | `weather.met_no` (rename the entity if HA assigns another ID) |
| Local To-do (`local_todo`) | List name `Theme Test To-Do` | `todo.theme_test_to_do` |
| Local Calendar (`local_calendar`) | Calendar name `Mock Calendar` | `calendar.mock_calendar` |
| Local File (`local_file`) | File path `/workspaces/very-dark-black-ha-theme/.ha/mock_camera.png` | `camera.mock_camera` |

The Energy dashboard preferences are also stored in `.devconfig/`. The `[1.4.3-dev8]` entry in `docs/changelog_local.md` lists the sources configured. The Gas and Water pages also need one device each: `sensor.mock_gas_boiler` and `sensor.mock_water_shower`.

---

## 8. Devcontainer Configuration — Template Entity Pitfalls

The `.devcontainer/.devconfig/` directory (gitignored) contains the live HA configuration for the devcontainer, including mock entities used by the theme test dashboard. The following pitfalls were found while building that configuration — they are non-obvious and not clearly documented in the HA integration reference pages.

### `media_player` is not a valid key inside `template:`

HA's `template:` integration block does not support `media_player:`. Putting it there produces `'media_player' is an invalid option for 'template'` and the entity is silently dropped. Use `media_player: platform: universal` instead, wired to `input_boolean`, `input_select`, and `input_number` helpers.

### Template `select` options must be a string template, not a YAML list

```yaml
# WRONG — causes "template value should be a string for dictionary value 'select->0->options'"
options:
  - Option A
  - Option B

# CORRECT
options: "{{ ['Option A', 'Option B', 'Option C'] }}"
```

### `binary_sensor` device_class `problem` and `heat` only belong in the `binary_sensor:` list

Placing a template sensor with `device_class: problem` or `device_class: heat` under the `sensor:` key produces `expected SensorDeviceClass ... got 'problem'`. These are binary-sensor-only device classes and must go under the `binary_sensor:` key in the template block.

### Template `weather` uses `*_template` suffix on every key

Unlike every other template integration type (`sensor`, `binary_sensor`, `select`, `number`, etc.) where the key name is bare (`state:`, `options:`, `min:`, `max:`), the weather integration requires `_template` appended to each value key:

```yaml
# WRONG — causes "required key 'condition_template' not provided"
- weather:
    - condition: "sunny"
      temperature: "22"

# CORRECT
- weather:
    - condition_template: "{{ states('input_select.weather_condition') }}"
      temperature_template: "22"
```

### `precipitation_template` is invalid — precipitation is forecast-only

`precipitation_template` is not a valid key for the `weather:` template block. Precipitation is a forecast-only attribute and cannot be set as a current-conditions property. Using it produces `'precipitation_template' is an invalid option for 'template'...weather->0->...`. Remove it entirely; no workaround exists at the current-conditions level.

---

## 9. Documentation & README Conventions

### Emoji in Headings — Always-Color Single-Codepoint Only

When writing or editing the README, always use **always-color single-codepoint emoji** in headings and Table of Contents links. Never use VS16 compound emoji (e.g., `⚙️`, `🏗️`, `⚠️`, `🗑️`).

**Why**: VS16 (U+FE0F, Variation Selector-16) is an invisible byte that forces emoji rendering. GitHub's anchor generator strips it when computing heading anchors, but Markdown tooling includes it in `href` values — causing Table of Contents links to 404. The problem is completely invisible in source editors.

See `.shared/dev_std/agent_conventions.md` section 5 for the full replacement table and a detection script.

---

## Version Control

| Version | Date | Change |
| :-- | :-- | :-- |
| 1.13.0 | 2026-12-28 | Section 4: icon colors are defined once in the shared block, not per variant. Section 6: `hui-glance-card` added to the exclusions. Section 9: link to the emoji table corrected |
| 1.12.0 | 2026-12-27 | Section 2: how theme files are loaded and what `frontend.reload_themes` reads |
| 1.11.0 | 2026-12-27 | Section 3: state colors left at the Home Assistant default, and the icon or text on the active part of a selector as a known issue. Section 7: Showcase dashboard and screenshots |
| 1.10.0 | 2026-12-25 | Section 5: a Category B token is added only when the main color is wrong for the item |
| 1.9.0 | 2026-12-24 | Section 3: rule for text and icons on a fill, and the list of known issues that will not be fixed |
| 1.8.0 | 2026-12-23 | Sections 2 and 5: `Black with White` defines its own main color of `#aaaaaa` after the shared block; added the Indentation Rule |
| 1.7.0 | 2026-12-23 | Section 2: added the link to `black_with_white.md` |
| 1.6.0 | 2026-12-22 | Section 7: added the View 6 setup steps for a new or reset `.devconfig/` |
| 1.5.0 | 2026-10-26 | Version history started at 1.5.0; earlier changes were not recorded. Initialized version tracking table. |

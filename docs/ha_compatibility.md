# Home Assistant Compatibility

What Home Assistant versions this theme supports and the status of frontend CSS theme variables.

**Reviewed 2026-12-02.**

> [!IMPORTANT]
>
> **This theme targets Home Assistant 2022.11.0 and later.** It relies on Lovelace CSS custom properties and frontend theme variable support.

---

## Supported versions

| Type | Version / Status | Note |
| :-- | :-- | :-- |
| **Minimum** | **2022.11.0** | Declared in `README.md` |
| **Enforced by** | `hacs.json` | `"homeassistant": "2022.11.0"` |
| **Functional floor** | Lovelace CSS custom variables | Modern true-black card styling |
| **Frontend target** | Modern Lovelace frontend | Uses `--primary-background-color`, `--card-background-color`, etc. |

---

## Frontend features by Home Assistant version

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

Verified against HA 2026.12.3 and the 2027.1 development version on 2026-12-27 (UI check, 0 issues on both). Per-version notes are in `change_ref_ha_v2026_*.md`, in this folder.

---

## Deprecation & compatibility ledger

| API / Feature | Deprecated in | Removed in | Theme Exposure | Status |
| :-- | :-- | :-- | :-- | :-- |
| `--paper-item-icon-active-color`, `--state-icon-active-color` | Unused from 2022.12 (blog 2022-12-07) | 2022.12 | Set at YAML lines 109 and 114 for 2022.11 | **Retained** under the backward-compatibility policy; no effect from 2022.12 |
| Dynamic HSL `ha-color-neutral-*` and `ha-color-primary-*` scales (`hsl(from …)`) | None | None | Require HA 2026.4 and a modern browser (YAML line 233) | **Compliant**; fall back on older versions (README, Compatibility & Requirements) |
| Surface background tokens introduced in 2026.5 | Broader refactoring announced as future work (`docs/change_ref_ha_v2026_5.md` line 129) | None | Set for tooltips | **Watch** |
| `--ha-split-panel-*`, `--ha-tile-info-*` (2026.8) | None | None | Not set; layout tokens | **N/A** |
| `--md-list-item-*`, `--md-outlined-icon-button-*`, `--md-sys-color-outline`, `--md-assist-chip-*`, `--md-input-chip-*`, `--md-filter-chip-*`, `--mdc-typography-*` (2026.11) | 2026.11 | 2026.11 | Not set; the theme sets only the `-variant` outline and on-surface tokens (YAML lines 223, 224) | **N/A** |
| `--ha-panel-background`, `--ha-panel-toolbar-background`, `--ha-data-table-background` (2026.11) | None | None | Not set; default to `primary-background-color` and `data-table-background-color`, both black (YAML lines 84, 169) | **Compliant** by default |
| `--ha-color-border-neutral-loud` as the idle edge of Web Awesome inputs, in place of the `*-idle-line-color` tokens | None | None | Set to `#444444`; the older idle-line tokens stay for earlier versions | **Compliant** |
| `--energy-heat-color`, `--ha-resize-handle-active-color` (2027.1) | None | None | Set to `#ec4899` and to the main color; versions before 2027.1 ignore them | **Compliant** |

---

## Upcoming milestones

- **Home Assistant frontend changes:** Frontend changes altering Lovelace CSS tokens or web components are tracked via `theme_review.md` and registered in `ha_compat_findings_register.md`.

---

## Version Control

| Version | Date | Change |
| :-- | :-- | :-- |
| 1.3.0 | 2026-12-28 | Frontend features by Home Assistant version moved here from `AGENTS.md`. |
| 1.2.1 | 2026-12-28 | YAML line references updated. No ledger change. |
| 1.2.0 | 2026-12-23 | Input edge token and the two 2027.1 color tokens added to the ledger; YAML line references updated. |
| 1.1.1 | 2026-12-02 | Compatibility audit: frontend 2026.12 removes the `mwc-list` components; the `mdc-list-item-*` tokens are kept for older Home Assistant versions, and the new list items take their selected background from `ha-color-fill-primary-quiet-resting`, which the theme defines. No ledger change. |
| 1.1.0 | 2026-11-02 | Ledger rebuilt from the 2026-11-02 13:42 compatibility review: legacy active-color tokens, HSL scales, 2026.5 surface watch, 2026.8 and 2026.11 tokens. |
| 1.0.0 | 2026-11-02 | Initial compatibility dossier created. |

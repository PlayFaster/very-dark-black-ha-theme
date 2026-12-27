# Black with White: Limits and Change Rules

`Black with White` contains the shared settings that the other ten variants inherit. It is also a selectable variant. This document records why it behaves differently, which limits are accepted, and what must be shown before a change to it is proposed.

**Read this document in full before proposing any change to `Black with White` or `Black with Silver`, or to a base key that reads `--primary-color`, `--accent-color` or `--state-active-color`.** This applies to theme reviews, finding triage, task creation, task refinement and direct edits.

**Written:** 2026-12-23 · **Measured on:** HA `2026.12.3`, with source also read in `2027.1.0.dev202612210216`

---

## 1. Position

- `Black with White` is a minimal variant that exists because Home Assistant requires the base to be a selectable theme. It is usable and supported. It is not intended to match the accent variants in every detail.
- `Black with Silver` is the more complete monochrome variant.
- A difference between `Black with White` and another variant is not a defect in itself. The test in section 6 decides whether it needs work.

## 2. Why it is different

| Cause | Effect |
| :-- | :-- |
| It contains the `&base_logic` block, merged into every variant | A change inside the block (four spaces) reaches all eleven variants. A line after the block (two spaces) reaches only this one |
| Each accent variant defines `primary-color`, `accent-color`, `state-active-color` and `card-mod-theme` | The shared block cannot define them. Adding `primary-color` to it gave 10 duplicate-key warnings, one per variant |
| `state-active-color` is not set on this variant | The icon of an active item with no standard color of its own, such as an `input_boolean`, is Home Assistant's amber |
| Its accents are light gray, and Home Assistant puts white text on accent backgrounds | Some text has low contrast. `Black with Silver` has the same cause and lower contrast |

## 3. The main color loop

Home Assistant sets `--primary-color: var(--ha-color-primary-40)`. Up to `v1.4.2` the base set `ha-color-primary-40: "var(--primary-color, #aaaaaa)"`. Each value depended on the other, so the browser treated both as invalid and `--primary-color` was empty. The `#aaaaaa` fallback did not apply. Accent variants set a literal `primary-color`, which breaks the loop.

The fix separates the two roles of the variant. The shared settings sit in a block (`<<: &base_logic`, four spaces), and the variant defines its own `primary-color`, `accent-color` and `chat-background-color-user` after the block (two spaces). A literal `primary-color` breaks the loop, as it does on the accent variants. No key is duplicated, because the other ten merge only the block.

Four rules follow from the fix:

- `primary-color` and `accent-color` stay out of the shared block, and every variant defines both.
- `Black with White` keeps `accent-color: "#e0e0e0"`. Without it, graphs dim to `#aaaaaa`.
- `Black with White` keeps `chat-background-color-user: "#444444"`. Without it, the Assist chat shows white text on `#aaaaaa`. `Black with Silver` has the same line, because its main color is `#e0e0e0`.
- A setting for all variants is indented four spaces. `Theme: Static Check` fails on one that is indented two spaces.

## 4. Status of the fixes

| Fix | Task | State |
| :-- | :-- | :-- |
| Main color loop, and a dark Assist chat bubble | `.notes/tasks/closed/give_black_with_white_a_working_main_color.md` | Built in `v1.4.3-dev12` |
| Dark Assist chat bubble on `Black with Silver` | None; direct fix | Built in `v1.4.3-dev15` |
| Text on the settings badge and on filled buttons | `.notes/tasks/closed/fix_unreadable_settings_badge_on_white_and_silver.md` | Built in `v1.4.3-dev12` |

In `v1.4.2` and earlier, `--primary-color` is empty on `Black with White`.

## 5. Accepted limits

These were measured and accepted on 2026-12-23 and 2026-12-24. They are not findings.

| Item | `Black with White` | `Black with Silver` | Reason accepted |
| :-- | :-- | :-- | :-- |
| Filter count on the Entities page | 2.3:1 after the main color fix, readable before it | 1.3:1 | No safe fix found (section 7) |
| Today's date on the calendar | 2.3:1 after the main color fix, readable before it | 1.3:1 | No safe fix found (section 7) |
| A switch that is on | `#aaaaaa` | `#e0e0e0` | Position also shows the state. An off switch is `#666666` |
| Icon of an active item with no standard color | Amber | `#e0e0e0` | Home Assistant's default for `state-active-color`; accepted as it is |
| Power icon of an active toggle helper in More Info | 1.6:1, Home Assistant's amber | 1.3:1 | No safe fix found (section 7) |
| Padlock icon of a locked lock in More Info | 2.3:1 | 1.3:1 | No safe fix found (section 7) |
| Icon or text on the active part of a toggle or selector in the main color | 2.3:1 | 1.3:1 | Home Assistant draws it in fixed white. Accepted on 2026-12-27; position also shows the state |

The "Disabled" label in the automation editor is 1.4:1 on all eleven variants. It is recorded with the other known issues in [`DEVELOPMENT.md`](DEVELOPMENT.md) section 3.

White text and white icons on the main color are accepted on three accent variants: 2.3:1 on `Black with Cyan`, 2.2:1 on `Black with Orange` and 2.8:1 on `Black with Green`. This includes filled buttons, the sidebar badge and the Assist chat bubble. The 2.3:1 values on `Black with White` are within the range of the theme.

The UI check lists the accepted limits as information and does not fail on them. They are held in `ACCEPTED_LIMITS` in `dev-workbench/workbench/check_theme_ui.py`. An entry covers only its own item and variants, so another low contrast on the same page is an issue.

Home Assistant uses the same white-on-main-color pairing for selected dates in the date picker, the live marker in logs, and some banners and labels. These were found in its source and not viewed on screen.

## 6. Before proposing a change

A change is proposed only when all of these are shown:

1. **The problem is real.** Something is unreadable or missing in normal use, on a named page, with a measured value. A difference from another variant, an empty token or a checker listing is not enough.
2. **It is not listed in section 5 or section 7.** Where it is, new evidence is stated.
3. **The fix is small.** It is one or two lines and needs no further lines to correct its own side effects.
4. **All eleven variants were compared before and after,** on dashboard views, settings pages, the calendar and the Assist chat, and on cards set to another variant with `theme:`. Text contrast was checked as well as color changes, because text can turn black on black.
5. **The file loads without warnings** through Home Assistant's own loader, and `Theme: Static Check` passes.

Where any item is not met, the outcome is a line in section 5 or section 7, not a task. Where one fix leads to a second and a third, stop and reassess the first.

## 7. Tried and rejected

| Attempt | Result |
| :-- | :-- |
| `primary-color` in the shared block | 10 duplicate-key warnings. Also the reason `FIND-VDB-001` was declined on 2026-11-13 |
| A helper key, `token-accent-color`, defined only in the accent variants and read by the base | A card set to `Black with White` on a dashboard that uses another variant took that variant's color, because a CSS variable the card does not define is inherited from the page |
| The main color fix without the `accent-color` line | Graphs dimmed from `#e0e0e0` to `#aaaaaa` |
| The main color fix without the chat bubble line | White text on `#aaaaaa` in the Assist chat, 2.3:1 |
| A black-or-white rule on `text-primary-color` | Fixed the filter count and the calendar date. Turned text and icons black on black in the Assist chips and media cards |
| A darker `state-active-color` on `Black with Silver`, `#8a8a8a` | The power icon rose from 1.3:1 to 3.5:1. Active icons dropped from `#e0e0e0` to a gray close to the inactive `#9e9e9e` |
| A darker `state-lock-locked-color` on White and Silver | Not built. The lightest gray that gives the icon 3:1 is `#949494`, the color of an unlocked lock |
| A base fallback for each missed token | Not needed. The empty main color was the shared cause |

---

## Version Control

| Version | Date | Change |
| :-- | :-- | :-- |
| 1.4.0 | 2026-12-25 | Section 5: white on the main color accepted on Cyan, Green and Orange; accepted limits as read by the UI check |
| 1.3.0 | 2026-12-24 | Sections 5 and 7: toggle helper and locked lock icons in More Info |
| 1.2.0 | 2026-12-24 | Sections 3 and 4: chat bubble color on `Black with Silver`, built in `v1.4.3-dev15` |
| 1.1.0 | 2026-12-23 | Sections 2, 3, 6 and 7: shared block and own settings separated; rejected helper key recorded. Section 4: both fixes built in `v1.4.3-dev12` |
| 1.0.0 | 2026-12-23 | First version |

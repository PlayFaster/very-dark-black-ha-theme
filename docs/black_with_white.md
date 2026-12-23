# Black with White: Limits and Change Rules

`Black with White` is the base that the other ten variants inherit from. It is also a selectable variant. This document records why it behaves differently, which limits are accepted, and what must be shown before a change to it is proposed.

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
| It is the `&base_logic` anchor, merged into every variant | A change to it can reach all eleven variants |
| Each accent variant defines `primary-color`, `state-active-color` and `card-mod-theme` | The base cannot define them. Adding `primary-color` to the base gave 10 duplicate-key warnings, one per variant |
| `state-active-color` is therefore unset | The icon of an active item with no standard color of its own, such as an `input_boolean`, is Home Assistant's amber |
| Its accents are light gray, and Home Assistant puts white text on accent backgrounds | Some text has low contrast. `Black with Silver` has the same cause and lower contrast |

## 3. The main color loop

Home Assistant sets `--primary-color: var(--ha-color-primary-40)`. The base set `ha-color-primary-40: "var(--primary-color, #aaaaaa)"`. Each value depended on the other, so the browser treated both as invalid and `--primary-color` was empty. The `#aaaaaa` fallback did not apply. Accent variants set a literal `primary-color`, which breaks the loop.

The fix uses a helper key, `token-accent-color`. Each accent variant defines it with the same alias as its `primary-color`. The base reads it with a fallback and does not define it, so no key is duplicated. `Black with White` then has a main color of `#aaaaaa`.

Four rules follow from the fix:

- `token-accent-color` stays out of the base, like `primary-color`.
- `ha-color-primary-40` in the base does not read `--primary-color`.
- A new accent variant defines both `primary-color` and `token-accent-color`.
- `accent-color` reads `token-accent-color` with its own `#e0e0e0` fallback. Without that, graphs on `Black with White` dim to `#aaaaaa`.

## 4. Status of the fixes

| Fix | Task | State |
| :-- | :-- | :-- |
| Main color loop, and a dark Assist chat bubble | `.notes/tasks/give_black_with_white_a_working_main_color.md` | Not built |
| Text on the settings badge and on filled buttons | `.notes/tasks/fix_unreadable_settings_badge_on_white_and_silver.md` | Not built |

Section 3 describes the theme after the first task is built. Until then `--primary-color` is empty on `Black with White`. The build of each task updates this table.

## 5. Accepted limits

These were measured and accepted on 2026-12-23. They are not findings.

| Item | `Black with White` | `Black with Silver` | Reason accepted |
| :-- | :-- | :-- | :-- |
| Filter count on the Entities page | 2.3:1 after the main color fix, readable before it | 1.3:1 | No safe fix found (section 7) |
| Today's date on the calendar | 2.3:1 after the main color fix, readable before it | 1.3:1 | No safe fix found (section 7) |
| A switch that is on | `#aaaaaa` | `#e0e0e0` | Position also shows the state. An off switch is `#666666` |
| Icon of an active item with no standard color | Amber | `#e0e0e0` | The base cannot set `state-active-color` |

White text has a contrast of 2.3:1 on the `Black with Cyan` accent, 2.2:1 on `Black with Orange` and 2.8:1 on `Black with Green`. The 2.3:1 values on `Black with White` are within the range of the theme.

Home Assistant uses the same white-on-main-color pairing for selected dates in the date picker, the live marker in logs, and some banners and labels. These were found in its source and not viewed on screen.

## 6. Before proposing a change

A change is proposed only when all of these are shown:

1. **The problem is real.** Something is unreadable or missing in normal use, on a named page, with a measured value. A difference from another variant, an empty token or a checker listing is not enough.
2. **It is not listed in section 5 or section 7.** Where it is, new evidence is stated.
3. **The fix is small.** It is one or two base lines and needs no further lines to correct its own side effects.
4. **All eleven variants were compared before and after,** on dashboard views, settings pages, the calendar and the Assist chat. Text contrast was checked as well as color changes, because text can turn black on black.
5. **The file loads without warnings** through Home Assistant's own loader, and `Theme: Static Check` passes.

Where any item is not met, the outcome is a line in section 5 or section 7, not a task. Where one fix leads to a second and a third, stop and reassess the first.

## 7. Tried and rejected

| Attempt | Result |
| :-- | :-- |
| `primary-color` in the base | 10 duplicate-key warnings. Also the reason `FIND-VDB-001` was declined on 2026-11-13 |
| Home Assistant's `var(--ha-color-primary-40)` copied into the helper key | Recreated the loop |
| The main color fix without the `accent-color` line | Graphs dimmed from `#e0e0e0` to `#aaaaaa` |
| The main color fix without the chat bubble line | White text on `#aaaaaa` in the Assist chat, 2.3:1 |
| A black-or-white rule on `text-primary-color` | Fixed the filter count and the calendar date. Turned text and icons black on black in the Assist chips and media cards |
| A base fallback for each missed token | Not needed. The empty main color was the shared cause |

---

## Version Control

| Version | Date | Change |
| :-- | :-- | :-- |
| 1.0.0 | 2026-12-23 | First version |

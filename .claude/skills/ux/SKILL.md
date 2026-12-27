---
name: ux
description: >
  Usability guide for anything a person operates: web pages, desktop windows (Qt/KDE, Slint, MAUI), terminal UIs and
  command-line tools. Use when designing or building a screen, page, dialog, form, wizard, menu, list, settings page, TUI view
  or CLI command; when writing an error message, confirmation, empty state, progress display or help text; and when asked to
  review an interface, check its usability or UX, or say why it feels confusing. Based on Jakob Nielsen's 10 usability
  heuristics, translated into concrete checks per platform, with a procedure for a heuristic review.
  Not for visual branding, and not for code without a user interface. How to build it with a given toolkit is in the project's own
  UI skill or guidelines (for example `blazor-ui`).
---

# Usability (web, desktop, terminal)

Based on Jakob Nielsen's [10 Usability Heuristics for User Interface Design](https://www.nngroup.com/articles/ten-usability-heuristics/)
(Nielsen Norman Group), in our own words. The numbers H1 to H10 are Nielsen's; the platform checks are ours.

Heuristics are rules of thumb, not laws. When two pull against each other, the user's main task decides. When one disagrees with
the project's guidelines or the platform's, follow those and say so.

## Before building a screen

Answer these from the code, the issue or the existing screens. Ask only if the answer would change the design.

1. Who uses it, and what did they come to do? That one task gets the most visible place.
2. How often? Daily use earns shortcuts and density; once a year earns explanation and defaults.
3. What can go wrong, and what does it cost? Data loss is designed out first.
4. How do the project's other screens do it? Reuse their components, words and placement. Search for the thing itself before
   designing it: a status may already have its name, colour and icon in a menu, filter or badge elsewhere.
5. How often does each case occur? Count it in real data where there is some: what applies to 2 % of the entries is shown on
   those, not as a "No" on all the others. Take examples from there too; they bring the odd cases along.

Then design **every state**, not only the one with data: loading, empty, partial, error, no permission, very long text, very many
entries. The missing state is the most common usability bug in generated UI.

## The ten heuristics as checks

**H1 - Show what is going on.** Every action gets a visible reaction.
- Up to 0.1 s feels instant; from about 1 s show activity; from about 10 s show progress and offer a way to cancel.
- Never draw a percentage that is not measured. Unknown duration: an indeterminate indicator plus what is being done.
- Show where the user is, what is selected, what is unsaved, and how old the data is when that matters.

**H2 - Speak the user's language.** Words from the user's work, not from the code.
- No class names, table names, enum spellings or internal ids in the text.
- Order and group by the task, not by the data model. Dates, numbers and units in the user's locale.

**H3 - Always a way out.** People click the wrong thing.
- Every dialog, wizard and long operation can be left, and the exit is visible and labelled.
- Undo is better than a confirmation. Cancel changes nothing, and going back keeps what was typed.

**H4 - Be consistent.** Inside the program first, then with the platform.
- One word per concept, one look per meaning, one place per kind of action.
- Platform conventions win over an original idea: shortcuts, button order, icons, standard dialogs.

**H5 - Prevent the error.** Better than any message about it.
- Constrain the input (picker, range, sensible default) and accept harmless variants such as spaces in a number.
- Confirm only what is destructive and cannot be undone. Name the object and the consequence; the button carries the verb
  ("Delete 12 files"), never "Yes" or "OK". A confirmation on everything is clicked away unread.
- Keep destructive actions away from frequent ones, and never make them the default.
- A disabled control says why it is disabled.

**H6 - Let people recognise, not remember.**
- Labels stay visible; a placeholder is not a label. An icon without text needs a tooltip and an accessible name.
- What a step needs from an earlier one is shown there. Offer recent, suggested and current values.

**H7 - Fast for experts, possible for beginners.**
- Frequent actions have a shortcut, and the shortcut is shown next to the action.
- Nothing is reachable *only* by shortcut, gesture, hover or right-click. Offer bulk actions where lists get long.
- Remember what was set last time (sort order, filter, window size). Do not turn every decision into a setting.

**H8 - Only what helps the task.**
- One primary action per view. What is rarely needed moves behind a "details" step; it does not disappear.
- Each element has to earn its place. Minimal means focused, not empty: removing a needed label breaks H6.

**H9 - Errors that help.** Say what happened, why if it is known, and what to do now.
- Plain words, next to the cause, without blame. The input is kept.
- Technical detail goes to the log or behind "details", with a code only as an addition someone can search for.
- Never swallow a failure, and never report success for something that only half worked.

| Bad | Good |
| --- | --- |
| `Error: IOException (0x80070020)` | "report.xlsx" could not be saved because another program has it open. Close it there and try again. |
| Invalid input | The end date must not be before the start date (3 May). |
| No data | No orders yet. **Create order** |

**H10 - Help where the question comes up.**
- First try to make the explanation unnecessary. Then a short hint at the spot, then searchable documentation.
- Instructions are concrete steps. An empty state says what belongs there and how to start.

## What that means per platform

| | Web | Desktop | TUI | CLI |
| --- | --- | --- | --- | --- |
| **Status (H1)** | Busy state on the pressed button; changes announced through a live region | Work off the UI thread; progress in the window; notification only if the window may be hidden | Status line; redraw while working; input never blocks | Progress on stderr, only when it is a terminal; say what was changed |
| **Way out (H3)** | Browser Back works; URL holds page, filter and tab; warn before losing unsaved input | `Esc` closes dialogs; undo/redo; trash instead of deletion | `Esc` goes back, `q` or `Ctrl+C` leaves; terminal restored after a crash too | `Ctrl+C` stops cleanly; `--dry-run` for what is destructive |
| **Convention (H4)** | Links navigate, buttons act; native elements before rebuilt ones | Toolkit's standard shortcuts, dialogs, theme and button order | Arrows plus `hjkl`, `/` to search, `?` for help | `--help`, `--version`, `--long-flags`; exit code 0 only on success |
| **Prevention (H5)** | Right input type; validate on leaving the field, not on every key | Native file and date pickers; disable or explain | Confirm by a distinct key, not by `Enter` | Prompt only on a terminal; `--yes` for scripts; refuse when ambiguous |
| **Recognition (H6)** | Visible `<label>`; current page marked | Menu entries show their shortcut | Footer with the keys valid *now* | Examples in `--help`; shell completion; suggest the nearest command on a typo |
| **Errors (H9)** | At the field, plus a summary for long forms; focus moves there | Inline message before a modal box | Message stays until read and does not scroll away | stderr, with the argument that was wrong and the fix |

Every interface, beyond the ten:

- **Keyboard:** everything works without a mouse, focus is visible, its order follows the reading order, and it returns to where it
  was when a dialog closes.
- **Colour is never the only signal.** Add text, an icon or a shape. Text contrast is at least 4.5:1 (3:1 for large text).
- **Space:** try a narrow window, 200 % scaling, a small phone, or an 80x24 terminal. German texts are often a third longer than
  English ones.
- **Terminal:** honour `NO_COLOR`, survive a resize, and use the terminal's palette so that light themes stay readable.
- **Motion and touch:** respect reduced motion; touch targets are at least 24x24 CSS px, better 44x44.

## Reviewing an interface

1. Name the user and two or three real tasks. Without a task there is nothing to judge against.
2. **Operate it** - run it, take screenshots, try the keyboard, force an error and an empty list. From the source alone only part
   of this is visible; say which findings were seen running and which were read in the code.
3. Go through each task once for the flow, then through H1 to H10 screen by screen.
4. Report the findings most severe first, and leave out what is merely taste:

| Severity | Meaning |
| --- | --- |
| Blocker | The task cannot be finished, or data is lost |
| Major | Many will stumble, or need help or a workaround |
| Minor | Noticeable friction, quickly overcome |

One line each: **severity, heuristic, place, what happens to the user, the fix.**

> **Major, H9** - `LoginForm.vue:42`: a wrong password clears both fields and shows "Error 401", so the user types everything
> again without knowing why. Keep the user name and say "User name or password is not correct."

With many findings, give the number per severity, then go through them in stages: blockers first, minor ones last. Work out
designs for one stage at a time, since the answers to the first often change the next.

Do not invent a finding to fill a heuristic; "nothing found for H7" is a result. This is an expert review: it finds likely
problems and does not replace watching real users.

## Checklist before calling a screen done

1. The main task is obvious, and there is one primary action.
2. Loading, empty, error and long-content states exist and were looked at.
3. Every action reacts visibly; anything long can be cancelled.
4. Destructive actions can be undone, or name exactly what will be lost.
5. Errors say what happened and what to do, and the input survives.
6. It works by keyboard alone, and without relying on colour.
7. Words, placement and shortcuts match the project's other screens and the platform.
8. Text is translatable wherever the project is localised.

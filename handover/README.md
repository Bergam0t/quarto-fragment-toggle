# Handover: making extensions work with fragment-toggle

These notes are for agents working in other Quarto extension repositories. Each note stands alone. Read this index first for the shared background.

## What fragment-toggle is

[fragment-toggle](../README.md) is a Quarto filter for revealjs decks. Local source: `C:\quarto-fragment-toggle`; it will be published as `bergam0t/quarto-fragment-toggle`. It lets a reader switch every within-slide step (fragment) **off**, so each slide shows complete and → goes straight to the next slide, and back **on** again for teaching. The switches are a key (<kbd>A</kbd>), a Tools menu item and the URL parameter `?fragments=false`. The browser remembers the choice.

It works through reveal.js's own `fragments` setting, which causes a problem for other extensions. When fragments are switched off, reveal.js marks every `.fragment` as `.visible` and removes `.current-fragment`, and **it fires no `fragmentshown` or `fragmenthidden` events**. Any extension that dims, animates or steps in response to fragments is then left in the wrong state.

## The contract

fragment-toggle gives extensions three things:

| Signal | Use it for |
|---|---|
| The class `fragments-off` on the `.reveal` element while steps are off | CSS-only fixes: `.reveal.fragments-off .your-thing { ... }` |
| The event `fragmentstoggled`, with `event.enabled` (`true` means steps are back on): `Reveal.on("fragmentstoggled", (e) => ...)` | Scripts that must redraw when the setting changes |
| `Reveal.getConfig().fragments === false` | Checking the state at start-up. Extensions start in no fixed order, and `?fragments=false` works even without fragment-toggle |

Behaviour you can rely on:

- **Turning steps off**: every fragment gets `.visible`, no element has `.current-fragment`, and no fragment events fire. Navigation skips fragments.
- **Turning steps back on**: reveal.js hides every fragment, then fragment-toggle calls `Reveal.navigateFragment(last)`, so **the current slide stays complete**. That fires one ordinary `fragmentshown` event whose `event.fragments` lists every fragment on the slide. `event.fragment` is only the first of them.
- Print view (`?print-pdf`) is left alone.

[generic.md](generic.md) explains how to integrate with these signals, for any extension.

## Notes in this folder

| Note | Repository | Change |
|---|---|---|
| [generic.md](generic.md) | any future extension | How to decide whether an extension needs changes, and the patterns, pitfalls and tests |
| [focus-list.md](focus-list.md) | `Bergam0t/quarto-focus-list` | One CSS rule: with steps off, every item is dimmed |
| [code-typewriter.md](code-typewriter.md) | `Bergam0t/quarto-code-typewriter` (local `C:\quarto-code-typewriter`) | Show the final version while steps are off, and re-sync when the setting changes |
| [code-line-style.md](code-line-style.md) | `Bergam0t/quarto-code-line-style` (fork of `EmilHvitfeldt/quarto-code-line-style`) | Port the `code-line-style-follow` attribute, then show all steps merged while steps are off |

**No change needed:**

- **value-box** (`Bergam0t/quarto-value-box`). Its `fragment="true"` option adds reveal.js's `fade-in-then-semi-out` effect, which fragment-toggle's own CSS already shows at full opacity while steps are off.
- **stlite**. It uses no fragments.
- **Quarto's built-in stepped `code-line-numbers`**. fragment-toggle handles it itself: every line highlighted in any step is lit while steps are off.

## How to test in any repo

1. Make fragment-toggle available to the repo's example deck:
   - before it is published, copy `C:\quarto-fragment-toggle\_extensions\fragment-toggle` into the repo's `_extensions/`;
   - once it is published, run `quarto add bergam0t/quarto-fragment-toggle`.

   Decide with the user whether that copy is committed or kept local.
2. Add `fragment-toggle` to the example deck's `filters:`, render it, and open it in a browser.
3. Press <kbd>A</kbd> to switch steps off and on, on slides that use the extension. Test both with a slide part-way through its steps and with the slide not yet started.

`?fragments=false` alone is **not** a full test. reveal.js applies it, but without fragment-toggle nothing sets the `fragments-off` class or fires the event.

## Afterwards: the HSMA Streamlit deck

Once the extensions are updated, in `C:\HSMA\hsma7_2g_streamlit_part1\slides`:

1. Reinstall focus-list, code-typewriter and code-line-style from their updated repositories.
   - Reinstalling code-line-style from the fork **replaces the deck's local copy**. That copy holds the only existing `code-line-style-follow` code, so port that code to the fork first ([code-line-style.md](code-line-style.md), part 1).
   - The deck keeps extensions under `_extensions/<owner>/<name>`, and code-line-style currently sits under `EmilHvitfeldt/`. Decide whether the fork's copy goes under `bergam0t/`, and update `filters:` to match.
2. Install fragment-toggle, and add `- bergam0t/fragment-toggle` to `filters:` in `slides.qmd`.
3. Check these slides with steps on and off:
   - the focus lists;
   - the code-typewriter slides;
   - the code-line-style blocks, including the two that use `code-line-style-follow`, with `".focus-list .fragment"` and `".code-step"`;
   - the `fade-in-then-semi-out` value-box.

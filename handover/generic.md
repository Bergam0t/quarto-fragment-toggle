# Handover: making any revealjs extension work with fragment-toggle

For an agent maintaining a Quarto extension that might need to work with fragment-toggle. It assumes no other context. [README.md](README.md) in this folder has the contract; this note explains how to use it.

## Background in brief

fragment-toggle (`bergam0t/quarto-fragment-toggle`) lets a reader of a revealjs deck switch all fragments off, so every slide shows complete, and back on. It does this with reveal.js's own setting, `Reveal.configure({ fragments: false })`. When the setting changes, reveal.js changes the fragments' classes but **fires no fragment events**. Extensions that react to fragments need a separate signal, and fragment-toggle provides one:

- the class `.reveal.fragments-off` while steps are off;
- the event `Reveal.on("fragmentstoggled", (e) => e.enabled)` on every change;
- the start-up check `Reveal.getConfig().fragments === false`.

## Step 1: does this extension need anything?

It probably **doesn't** if it only adds the `fragment` class, or one of reveal.js's fragment-style classes, to elements. In that case reveal.js shows those elements while steps are off.

fragment-toggle's own CSS already undoes the dimming of `fade-in-then-semi-out` and `semi-fade-out`. `fade-out`, `fade-in-then-out` and `current-visible` end up hidden while steps are off, because that is how their slide ends. If that is wrong for your content, address it in your extension.

It probably **does** if any of these is true:

| What the extension does | What goes wrong while steps are off | Pattern |
|---|---|---|
| CSS that uses `.current-fragment`, or `.visible:not(.current-fragment)`, to dim, highlight or point at items | No element is current, so everything looks "past" or "not yet" | A |
| JavaScript that listens for `fragmentshown` or `fragmenthidden` and changes the DOM (animations, highlighting, counters, charts) | It never hears the change, so it stays on whatever step it was showing | B |
| JavaScript that reads fragment state once (at start-up or on `slidechanged`) and draws from it | It draws the stale state until the slide changes | B |
| Hidden marker fragments that drive steps, with the content shown elsewhere | The markers all become visible, but the content doesn't follow | B |
| Autoplay or timed animation when a slide is entered | It still plays while steps are off | B, and show the finished state |

To check, search the extension for `current-fragment`, `fragmentshown`, `fragmenthidden`, `.fragment` and `data-fragment-index`.

## Pattern A: CSS only

Add rules scoped under `.reveal.fragments-off`, so nothing changes while steps are on:

```css
/* Sketch: undo "dim everything but the current item" while steps are off */
.reveal.fragments-off .my-list .fragment.visible {
  opacity: 1 !important;
}
```

- **Match or beat the rule you are undoing.** If its specificity is equal, put the new rule after it in the file. If the original uses `!important`, the new one must too.
- Keep the selector scoped to your extension's own markup. Don't style all `.fragment` elements globally; fragment-toggle already handles reveal.js's built-in styles.

## Pattern B: JavaScript

Decide on the **finished state** for your extension, meaning what a reader should see when the whole slide is shown. For example, the final version of an animation, or every step's highlighting merged. Then follow this structure (sketch):

```js
const stepsOff = () => window.Reveal && Reveal.getConfig().fragments === false;

function refresh() {
  if (stepsOff()) {
    cancelAnyAnimation();
    showFinishedState();
  } else {
    showStateImpliedByFragments(); // count .visible fragments; don't rely on event history
  }
}

// At start-up, after your own set-up
refresh();

// When the setting changes
Reveal.on("fragmentstoggled", refresh);

// Existing fragment handlers: do nothing (or refresh) while steps are off
Reveal.on("fragmentshown", (e) => {
  if (stepsOff()) return;
  // ... existing logic ...
});
```

Rules that keep it correct:

- **Derive the current step from the DOM, not from counting events.** Count the `.visible` fragments that belong to you, as `slide.querySelectorAll(sel)` filtered on `.visible`. Event-counting drifts: when steps come back on, fragment-toggle shows every fragment on the current slide in **one** `fragmentshown` event. Arriving at a slide by URL can do the same.
- **Read `event.fragments` (an array), not only `event.fragment`.** `event.fragment` is just the first fragment in the batch.
- **When steps come back on**, fragment-toggle keeps the current slide complete and then fires `fragmentshown` for it. Your extension should end up on its last step there, not reset to the first. Other slides should start from their beginning as normal.
- **Cancel anything in progress** before showing the finished state: timers, animation loops, pending promises.
- **Don't treat `?print-pdf` as steps off.** reveal.js has its own print handling (`pdfSeparateFragments`), and fragment-toggle stays out of print view.
- **Don't depend on fragment-toggle being installed.** The start-up check and the event are harmless without it: `?fragments=false` still works, the event simply never fires, and the class is never set.

## Documentation to add

- A README section, "Works with fragment-toggle": what readers see while steps are off, and any finished-state choice the extension made.
- A CHANGELOG entry and a version bump. Bump the version in `_extension.yml`, and also in the Lua `quarto.doc.add_html_dependency({ version = ... })` if the extension has one, so browsers don't serve a stale cached file.

## Test checklist

Install fragment-toggle into the example deck (see [README.md](README.md), "How to test") and check:

1. **Steps on:** behaviour is exactly as before.
2. **<kbd>W</kbd> part-way through a slide that uses the extension:** it jumps to the finished state at once, with no animation still running.
3. **→ while steps are off:** it moves to the next slide, and that slide also shows the finished state.
4. **<kbd>W</kbd> again:** the current slide stays finished. → on the next slide steps from the start, and ← steps back through the current slide correctly.
5. **Reload with steps off** (the choice is remembered): the first slide shows the finished state straight away. This is the start-up check.
6. **`?fragments=false` without fragment-toggle installed:** the JavaScript still shows the finished state. CSS-only fixes won't apply, which is expected.
7. **No console errors** in any of the above.

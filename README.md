# Fragment Toggle

A Quarto extension for revealjs presentations. Press <kbd>W</kbd> to switch every within-slide step (fragments, incremental lists, stepped code highlighting) on or off. With steps off, each slide shows complete and → moves straight to the next slide.

I wanted this extension for teaching slides. Revealing content one step at a time helps when presenting live, as it lets you talk through each point as it appears. When students come back to the slides afterwards as reference material, the steps get in the way. With this extension, one deck works both ways, and each reader picks the mode that suits them.

## Installing

```bash
quarto add bergam0t/quarto-fragment-toggle
```

This installs the extension under the `_extensions` subdirectory. If you're using version control, check this directory in.

Then add the filter to your document or `_quarto.yml`:

```yaml
filters:
  - fragment-toggle
```

## Using

There are three ways to switch steps on or off:

- **Keyboard**: press <kbd>W</kbd>. The key is listed in the keyboard help (<kbd>?</kbd>).
- **Menu**: open the slide menu (☰) and choose **Tools → Show all steps**. With steps off, the item reads **Step through slides**.
- **Link**: add `?fragments=false` to the deck's URL. This is useful for a "revision version" link on a course page:

  ```markdown
  [Slides](slides.html) · [Slides with all steps shown](slides.html?fragments=false)
  ```

  `?fragments=true` forces steps on.

The reader's choice is remembered in their browser and applies the next time they open the deck. A URL parameter takes priority over the remembered choice. When a deck opens with steps off because of a remembered choice, a short notice says so. A presenter therefore won't be caught out by a setting left over from reviewing their own slides.

Turning steps back on keeps the current slide complete, so nothing disappears from the screen. Stepping starts again from the next slide, and ← steps back through the current one.

## Options

Set options in the document YAML:

```yaml
fragment-toggle:
  key: "w"
  remember: true
  menu: true
```

| Option     | Default | Effect                                                                 |
|------------|---------|------------------------------------------------------------------------|
| `key`      | `"w"`   | The key that switches steps on or off. Must be a single letter or digit. |
| `remember` | `true`  | Remember the reader's choice in their browser (localStorage).          |
| `menu`     | `true`  | Add an item to the Tools panel of the slide menu.                      |

## Changing the key

**W** is the default. To use another letter or digit, set `key`:

```yaml
fragment-toggle:
  key: "u"
```

You might need to, because Reveal keeps one action for each key. If another
extension uses the same key, only one of them works, and no warning is shown.
Press **?** to check: if this extension is missing from the list, another one
has taken its key.

Keys already in use:

| From | Keys |
|---|---|
| Reveal | N, P, H, J, K, L, O, B, V, `.`, F, S (speaker view), G (jump to slide), A (only with auto-slide), ?, Space, Esc |
| Quarto | M (menu), E (PDF export), R (scroll view); with chalkboard also C, B, D, X, Y, Del |
| Plugins | Q (pointer); a11y: A (menu, which can be moved), T (transcript), P (pointer, when on), + - 0 |
| These extensions | fragment-toggle W, pyodide-popup Y, stlite-popup Z |
| Free | I, U, and the digits 1 to 9 |

## What changes with steps off

| Content                                     | With steps off                                                      |
|---------------------------------------------|----------------------------------------------------------------------|
| `{.fragment}`, `. . .`, `{.incremental}`     | Shown.                                                               |
| `fade-in-then-semi-out`, `semi-fade-out`     | Shown at full strength, not dimmed.                                  |
| `highlight-red` and other highlights         | Shown highlighted.                                                   |
| `fade-out`, `fade-in-then-out`, `current-visible` | Hidden, as they are at the end of the slide.                    |
| Stepped `code-line-numbers="1\|3-4\|6"`       | Every line highlighted in any step is highlighted at once.          |
| Fixed `code-line-numbers="3"`                | Unchanged.                                                           |

## For extension authors

When reveal.js switches fragments off or on, it fires no `fragmentshown` or `fragmenthidden` events. An extension that changes the slide in response to fragments needs its own signal so it can show its finished state. This extension provides one:

- While steps are off, the `.reveal` element has the class `fragments-off`, for styling.
- Every change fires `fragmentstoggled` on the deck, with `event.enabled`.
- Extensions can start before or after this one, and `?fragments=false` works even without it, so also check the state at start-up.

```js
function showFinishedState() { /* ... */ }
function showCurrentStep() { /* ... */ }

const update = () =>
  Reveal.getConfig().fragments === false ? showFinishedState() : showCurrentStep();

Reveal.on("ready", update);
Reveal.on("fragmentstoggled", update);
```

```css
/* Undo dimming that relies on .current-fragment */
.reveal.fragments-off .my-list .fragment.visible {
  opacity: 1;
}
```

## How it works

reveal.js already has a `fragments` setting. When it is `false`, every fragment is marked visible and navigation skips them. The Lua filter adds a script that switches this setting with `Reveal.configure({ fragments: ... })`. The script also adds the key binding and menu item, remembers the choice, and announces each change for other extensions.

For stepped `code-line-numbers`, Quarto stacks a copy of the code block for each step on top of the original. While steps are off, the script hides those copies and highlights every line from any step on the original block.

## Limitations

- **revealjs only.** In other formats the filter does nothing.
- **Other extensions** that react to `fragmentshown` will not update when steps are switched until they listen for `fragmentstoggled` (see [For extension authors](#for-extension-authors)).
- **Print view** (`?print-pdf`) ignores the setting and uses reveal.js's own `pdf-separate-fragments` option.
- **The choice is shared** between decks on the same site that use this extension. Turning steps off in one deck turns them off in the others. With `remember` on, open windows of the same deck, such as the speaker view, follow a change straight away. With it off, each window keeps its own setting.

## Example

[example.qmd](example.qmd) has a slide for each kind of content. See it [live on GitHub Pages](https://bergam0t.github.io/quarto-fragment-toggle/), or render it with:

```bash
quarto render example.qmd
```

## Generative AI use disclosure and policy

This extension has been written by Claude Opus 5.5.

Unlike my core repositories, where all AI-generated code is reviewed, this is just a small helper for slide generation. I have not reviewed all AI-generated code in this instance, but have tested the resulting extension in my own projects.

We are happy to accept AI-supported contributions to this extension, but reserve the right to reject pull requests which are not felt to add value to the project.

### A note about AI usage from Sammi

I've been coding for over ten years, love the act of coding, and have significant concerns about the ethics and environmental impact of AI. However, I can't deny its utility as a solo maintainer when it comes to making all the features I want to include in my projects a reality. I hope you find these projects useful enough to help offset some of the downsides of AI, and will use them to help do some good in the world, or at least use them to claw back some of your time so you can spend more of it enjoying being human. For my part, I will continue to use AI critically and carefully, and I will try to make environmentally-conscious choices in my personal life to help balance the scales.

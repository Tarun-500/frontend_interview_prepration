<details>
  <summary> 01) What is CSS and what are the different ways to include CSS in an HTML document?</summary>

  <br/>
  <small>   
**CSS (Cascading Style Sheets)** controls the visual presentation, layout, colors, and responsiveness of HTML elements.

There are **3 ways** to include CSS:
1. **Inline CSS:** Directly on an element via the `style` attribute (highest specificity, avoid for maintainability).
2. **Internal CSS:** Inside a `<style>` tag within the `<head>` section (for single-page styles).
3. **External CSS (Best Practice):** Linked via `<link rel="stylesheet" href="styles.css">`—enables caching and reuse across multiple pages.

🎯 **Summary:**

CSS Inclusion = "External stylesheet (`<link>`) is best for caching, scalability, and clean separation!"
  </small>
</details>

<hr />

<details>
  <summary> 02) Explain the CSS Box Model and the role of `box-sizing: border-box`.</summary>

  <br/>
  <small>   
Every HTML element is rendered as a rectangular box consisting of **4 layers** (from inside out):
1. **Content:** Actual text or image.
2. **Padding:** Space between content and border.
3. **Border:** Line surrounding the padding.
4. **Margin:** Outer space separating the element from neighbors.

**`content-box` vs `border-box`:**
- **`content-box` (Default):** `width: 200px` + `padding: 20px` + `border: 5px` = **`250px` total rendered width** (breaks layouts).
- **`border-box`:** Padding and border are included **inside** the `200px` width—making layouts predictable.

```css
*, *::before, *::after {
  box-sizing: border-box;
}
```

🎯 **Summary:**

Box Model = "Content + Padding + Border + Margin" | Always set `box-sizing: border-box` globally!
  </small>
</details>

<hr />

<details>
  <summary> 03) What is CSS Specificity and how is it calculated?</summary>

  <br/>
  <small>   
When multiple CSS rules target the same element, the browser uses **Specificity** weights to decide which rule wins:

1. **Inline Styles (`style="..."`):** `1000`
2. **ID Selectors (`#header`):** `100`
3. **Classes, Attributes & Pseudo-classes (`.btn`, `[type="text"]`, `:hover`):** `10`
4. **Elements & Pseudo-elements (`div`, `p`, `::before`):** `1`
5. **Universal (`*`) & Combinators (`>`, `+`, `~`):** `0`

*(Note: `!important` overrides everything, and if specificity is equal, the rule declared **last** in CSS wins.)*

🎯 **Summary:**

Specificity Hierarchy = "Inline (`1000`) > ID (`100`) > Class/Pseudo-class (`10`) > Tag (`1`)!"
  </small>
</details>

<hr />

<details>
  <summary> 04) What is the difference between `display: none` and `visibility: hidden` (and `opacity: 0`)?</summary>

  <br/>
  <small>   
- **`display: none`:** Completely removes the element from the document flow—takes **zero space**, cannot be clicked, and is ignored by screen readers.
- **`visibility: hidden`:** Hides the element visually, but **preserves its layout space** in the page.
- **`opacity: 0`:** Makes the element completely transparent, **keeps its space**, and **still receives click/hover events** (unless `pointer-events: none` is set).

🎯 **Summary:**

Hiding Elements = "`display: none` (no space) | `visibility: hidden` (keeps space) | `opacity: 0` (transparent + clickable)!"
  </small>
</details>

<hr />

<details>
  <summary> 05) Explain CSS `position` values: `static`, `relative`, `absolute`, `fixed`, and `sticky`.</summary>

  <br/>
  <small>   
- **`static` (Default):** Normal document flow (`top`, `left`, `z-index` have no effect).
- **`relative`:** Positioned relative to its own normal spot (keeps original space) and acts as a reference anchor for `absolute` children.
- **`absolute`:** Removed from normal flow; positioned relative to its **nearest positioned (`relative`/`absolute`/`fixed`) ancestor** (or `<html>` if none exists).
- **`fixed`:** Removed from flow; locked to the **browser viewport**—stays put during scrolling.
- **`sticky`:** Hybrid of `relative` and `fixed`—scrolls normally until hitting a threshold (e.g., `top: 0`), then sticks within its parent container.

🎯 **Summary:**

Position = "`relative` (anchor) | `absolute` (nearest positioned parent) | `fixed` (viewport) | `sticky` (scroll threshold)!"
  </small>
</details>

<hr />

<details>
  <summary> 06) What is the difference between `display: inline`, `block`, and `inline-block`?</summary>

  <br/>
  <small>   
- **`block`:** Starts on a new line, takes full `100%` width, and respects `width`, `height`, `margin`, and `padding` (e.g., `<div>`, `<p>`).
- **`inline`:** Stays on the same line, takes only content width, **ignores `width` and `height`**, and ignores top/bottom `margin` (e.g., `<span>`, `<a>`).
- **`inline-block`:** Stays on the same line like `inline`, **but respects `width`, `height`, and all margins/paddings** like `block`.

🎯 **Summary:**

Display = "`block` (new line + full width) | `inline` (same line, no width/height) | `inline-block` (same line + width/height)!"
  </small>
</details>

<hr />

<details>
  <summary> 07) What is the difference between `rem`, `em`, `px`, `%`, `vh`, and `vw` units?</summary>

  <br/>
  <small>   
- **`px`:** Fixed absolute pixel unit (does not scale with user browser font settings).
- **`rem` (Root `em`):** Relative to the root `<html>` `font-size` (default `16px` ➔ `1.5rem = 24px`). Best for consistent typography and spacing.
- **`em`:** Relative to the **direct parent's** `font-size` (can compound in nested lists). Best for button padding scaling with its own font size.
- **`%`:** Relative to the parent element's dimension.
- **`vw` / `vh`:** `1vw` = 1% of viewport width; `1vh` = 1% of viewport height (use `100dvh` on mobile to avoid address-bar cutoff).

🎯 **Summary:**

Units = "Use `rem` for global scale/fonts, `em` for local component padding, and `dvh/vw` for viewport sizes!"
  </small>
</details>

<hr />

<details>
  <summary> 08) When should you use Flexbox vs CSS Grid?</summary>

  <br/>
  <small>   
- **Flexbox (`display: flex`):** **1-Dimensional** layout system—arranges items either in a single **row** OR a single **column**. Best for navbars, button groups, and centering items.
- **CSS Grid (`display: grid`):** **2-Dimensional** layout system—controls **rows and columns simultaneously**. Best for full-page skeletons, card galleries, and complex dashboards.

```css
/* Perfect Centering with Grid */
.center-box {
  display: grid;
  place-items: center;
}
```

🎯 **Summary:**

Flexbox vs Grid = "Flexbox = 1D (row OR column, content-driven) | Grid = 2D (rows AND columns, layout-driven)!"
  </small>
</details>

<hr />

<details>
  <summary> 09) Explain `flex-grow`, `flex-shrink`, and `flex-basis` (`flex: 1` shorthand).</summary>

  <br/>
  <small>   
These three properties control how flex items size themselves inside a flex container:

1. **`flex-grow`:** How much an item grows relative to siblings when **extra space** is available (`0` = don't grow, `1` = share equally).
2. **`flex-shrink`:** How much an item shrinks when the container is **too small** (`1` = shrink proportionally, `0` = never shrink).
3. **`flex-basis`:** The initial ideal size of an item before extra space is distributed (e.g., `200px` or `auto`).

*(Note: `flex: 1` is shorthand for `flex-grow: 1; flex-shrink: 1; flex-basis: 0%;`.)*

🎯 **Summary:**

Flex Sizing = "`flex-grow` (expand) + `flex-shrink` (compress) + `flex-basis` (starting size)!"
  </small>
</details>

<hr />

<details>
  <summary> 10) How does CSS Grid `auto-fit` vs `auto-fill` with `minmax()` work for responsive grids without media queries?</summary>

  <br/>
  <small>   
Combining `repeat()`, `auto-fit`/`auto-fill`, and `minmax()` creates a fully responsive card grid with **zero media queries**:

```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1rem;
}
```

- **`auto-fit`:** Collapses empty tracks and **stretches** existing cards to fill the full row width.
- **`auto-fill`:** Keeps empty invisible column tracks reserved at the end of the row even if there are fewer items.

🎯 **Summary:**

Responsive Grid = "`repeat(auto-fit, minmax(250px, 1fr))` builds responsive grids without media queries!"
  </small>
</details>

<hr />

<details>
  <summary> 11) What is `z-index` and what creates a new Stacking Context in CSS?</summary>

  <br/>
  <small>   
**`z-index`** controls the vertical stacking order (front-to-back) of elements along the Z-axis. It **only works on positioned elements** (`relative`, `absolute`, `fixed`, `sticky`) or **flex/grid children**.

**Stacking Context:** A 3D conceptual layer where child `z-index` values are isolated from the outside world. A new stacking context is created by:
- `position` (not `static`) with a `z-index` other than `auto`
- `opacity` less than `1` (e.g., `opacity: 0.99`)
- `transform`, `filter`, `perspective`, or `backdrop-filter`
- `isolation: isolate` (cleanest way to create a stacking context without side effects)

🎯 **Summary:**

Stacking Context = "`z-index` is scoped to its parent stacking context—use `isolation: isolate` to contain z-indexes cleanly!"
  </small>
</details>

<hr />

<details>
  <summary> 12) What is Margin Collapsing in CSS and how do you prevent it?</summary>

  <br/>
  <small>   
**Margin Collapsing** happens when the top and bottom vertical margins of two adjacent block elements combine into a **single margin** equal to the **larger** of the two (e.g., `margin-bottom: 30px` + `margin-top: 20px` = `30px` total, not `50px`). Horizontal margins never collapse.

**How to prevent it:**
- Use **Flexbox or Grid** on the parent container (`display: flex; flex-direction: column; gap: 20px;`).
- Add `overflow: auto` or `display: flow-root` (creating a new Block Formatting Context).
- Add `padding` or `border` between the elements.

🎯 **Summary:**

Margin Collapse = "Adjacent vertical block margins merge into the larger one—prevent using Flex/Grid `gap` or `display: flow-root`!"
  </small>
</details>

<hr />

<details>
  <summary> 13) What is the difference between Pseudo-classes (`:`) and Pseudo-elements (`::`)?</summary>

  <br/>
  <small>   
- **Pseudo-classes (Single colon `:`):** Target an existing element in a **specific state** or structural position (e.g., `:hover`, `:focus-visible`, `:nth-child(odd)`, `:disabled`, `:not()`).
- **Pseudo-elements (Double colon `::`):** Style a **specific sub-part** of an element or insert virtual content into the DOM (e.g., `::before`, `::after`, `::placeholder`, `::selection`).

```css
.badge::after {
  content: "NEW"; /* 'content' is mandatory for ::before and ::after */
  margin-left: 6px;
}
```

🎯 **Summary:**

Pseudo = "`:` targets element state (`:hover`) | `::` creates/styles virtual parts (`::before`, `::placeholder`)!"
  </small>
</details>

<hr />

<details>
  <summary> 14) Explain CSS Combinators (` `, `>`, `+`, `~`).</summary>

  <br/>
  <small>   
Combinators define relationships between CSS selectors:

1. **Descendant (`div p`):** Selects all `<p>` inside `<div>` at **any nesting depth**.
2. **Child (`div > p`):** Selects `<p>` that are **direct children** of `<div>` only.
3. **Adjacent Sibling (`h1 + p`):** Selects the single `<p>` **immediately following** `<h1>`.
4. **General Sibling (`h1 ~ p`):** Selects **all `<p>` siblings** appearing after `<h1>` under the same parent.

🎯 **Summary:**

Combinators = "` ` (any descendant) | `>` (direct child) | `+` (next sibling) | `~` (all following siblings)!"
  </small>
</details>

<hr />

<details>
  <summary> 15) What are CSS Custom Properties (Variables) and how do they differ from SCSS variables?</summary>

  <br/>
  <small>   
- **CSS Variables (`--primary-color`):** Live in the browser DOM at **runtime**, inherit down the cascade, can be overridden inside media queries or `.dark` themes, and can be updated dynamically via JavaScript (`element.style.setProperty('--primary', 'red')`).
- **SCSS Variables (`$primary-color`):** Compiled away at **build time** into static CSS values—the browser never sees them and they cannot change dynamically at runtime.

```css
:root {
  --bg-surface: #ffffff;
}
.dark {
  --bg-surface: #0f172a;
}
.card {
  background: var(--bg-surface);
}
```

🎯 **Summary:**

Variables = "CSS `--vars` work at runtime (great for Dark Mode/JS) | SCSS `$vars` compile at build time!"
  </small>
</details>

<hr />

<details>
  <summary> 16) What is the difference between `overflow: hidden`, `overflow: clip`, `scroll`, and `auto`?</summary>

  <br/>
  <small>   
- **`overflow: hidden`:** Clips overflowing content and hides scrollbars, **but still allows programmatic scrolling** via JavaScript (`scrollTo`) and breaks `position: sticky` inside children.
- **`overflow: clip` (Modern CSS):** Clips content cleanly **without creating a scroll container**—uses less memory and **does NOT break `position: sticky`**.
- **`overflow: scroll`:** Always shows scrollbars even if content fits.
- **`overflow: auto`:** Shows scrollbars **only when content overflows**.

🎯 **Summary:**

Overflow = "Use `overflow: auto` for scrollboxes, and `overflow: clip` instead of `hidden` when preserving `position: sticky`!"
  </small>
</details>

<hr />

<details>
  <summary> 17) How do `object-fit` and `aspect-ratio` work for responsive images and videos?</summary>

  <br/>
  <small>   
- **`aspect-ratio`:** Enforces a proportional width-to-height ratio (e.g., `aspect-ratio: 16 / 9;`) without padding-bottom hacks, preventing layout shift (CLS).
- **`object-fit`:** Controls how an `<img>` or `<video>` fills its box when dimensions differ:
  - `cover`: Fills the entire box while preserving aspect ratio (crops edges cleanly—best for avatars/cards).
  - `contain`: Fits the entire image inside without cropping (may leave empty space—best for product logos).

```css
.avatar {
  width: 64px;
  aspect-ratio: 1 / 1;
  object-fit: cover;
  border-radius: 50%;
}
```

🎯 **Summary:**

Media Sizing = "`aspect-ratio` locks container proportions + `object-fit: cover` prevents image stretching!"
  </small>
</details>

<hr />

<details>
  <summary> 18) What is the difference between CSS `transition` and `animation` (`@keyframes`)?</summary>

  <br/>
  <small>   
- **`transition`:** Smoothly animates a property change from **State A to State B** (requires a trigger like `:hover`, `:focus`, or a class toggle).
- **`animation` (`@keyframes`):** Runs complex **multi-step sequences** (`0%`, `50%`, `100%`), can auto-start on page load, loop infinitely (`infinite`), and pause/resume without triggers.

**Performance Tip:** Only animate **`transform`** and **`opacity`**—they run on the GPU compositor thread without triggering expensive Layout Reflows.

🎯 **Summary:**

Motion = "`transition` (A ➔ B on trigger) | `@keyframes` (multi-step, auto/infinite) | Animate `transform` & `opacity` for 60fps!"
  </small>
</details>

<hr />

<details>
  <summary> 19) What is Reflow (Layout) vs Repaint vs Composite in browser rendering?</summary>

  <br/>
  <small>   
1. **Reflow (Layout — Most Expensive):** Recalculates geometry, width, height, and positions of elements in the DOM (triggered by changing `width`, `height`, `top`, `margin`, `font-size`).
2. **Repaint (Medium Cost):** Redraws visual pixels without changing geometry (triggered by changing `color`, `background-color`, `box-shadow`).
3. **Composite (Cheapest — GPU Accelerated):** Combines already painted layers on the GPU (triggered by `transform` and `opacity`).

🎯 **Summary:**

Rendering Cost = "Reflow (`width/top`) > Repaint (`color/bg`) > Composite (`transform/opacity` — fastest)!"
  </small>
</details>

<hr />

<details>
  <summary> 20) What are modern CSS selectors `:has()`, `:is()`, and `:where()`?</summary>

  <br/>
  <small>   
- **`:has()` (The "Parent Selector"):** Styles a parent element based on its children or siblings!
  ```css
  /* Style card only if it contains an image */
  .card:has(img) { padding-top: 0; }
  ```
- **`:is()`:** Groups selectors cleanly and takes the specificity of its **highest-specificity argument**.
- **`:where()`:** Same grouping syntax as `:is()`, but always has **`0` specificity**—ideal for CSS resets and utility overrides.

🎯 **Summary:**

Modern Selectors = "`:has()` styles parents based on children | `:where()` groups selectors with zero specificity!"
  </small>
</details>

<hr />

<details>
  <summary> 21) What is `clamp()` in CSS and how is it used for Fluid Typography?</summary>

  <br/>
  <small>   
`clamp(MIN, PREFERRED, MAX)` locks a value between a minimum and maximum bound while scaling smoothly with the viewport in between—eliminating multiple font-size media queries:

```css
h1 {
  /* Never smaller than 1.75rem, scales at 4vw, never larger than 3rem */
  font-size: clamp(1.75rem, 4vw + 1rem, 3rem);
}
```

🎯 **Summary:**

`clamp(min, val, max)` = "Fluid responsive typography and spacing with zero media queries!"
  </small>
</details>

<hr />

<details>
  <summary> 22) What is the difference between `@import` and `@use` / `@forward` in SCSS?</summary>

  <br/>
  <small>   
- **`@import` (Deprecated):** Pollutes the global namespace (causing variable/mixin naming collisions) and recompiles the same file multiple times if imported across partials.
- **`@use` (Modern Standard):** Loads SCSS files as **namespaced modules** (`variables.$primary`), keeps private members (`$_secret`) hidden, and compiles each stylesheet only once.
- **`@forward`:** Re-exports variables/mixins from multiple partials through a single entry index file.

```scss
@use 'variables' as vars;

.button {
  background: vars.$primary-color;
}
```

🎯 **Summary:**

SCSS Modules = "`@use` replaces deprecated `@import` with namespaces, encapsulation, and faster builds!"
  </small>
</details>

<hr />

<details>
  <summary> 23) What is the difference between `@mixin` and `@extend` in SCSS?</summary>

  <br/>
  <small>   
- **`@mixin` + `@include`:** Accepts **arguments/parameters** (dynamic values) and copies the CSS declarations into every selector where it is included.
- **`@extend`:** Does **not** accept parameters; instead, it groups matching selectors together into a comma-separated selector list in compiled CSS—keeping CSS output smaller for static shared styles.

```scss
@mixin flex-center($gap: 1rem) {
  display: flex;
  align-items: center;
  gap: $gap;
}

.nav { @include flex-center(2rem); }
```

🎯 **Summary:**

SCSS Reuse = "`@mixin` (accepts parameters, duplicates rules) | `@extend` (no parameters, groups selectors)!"
  </small>
</details>

<hr />

<details>
  <summary> 24) What is BEM (Block, Element, Modifier) naming methodology and why is it used?</summary>

  <br/>
  <small>   
**BEM** is a CSS naming convention that prevents specificity wars and makes component structure self-documenting:

- **Block (`.card`):** Standalone component.
- **Element (`.card__title`):** Child part tied to the block (double underscore `__`).
- **Modifier (`.card--featured`):** Variation or state of a block/element (double hyphen `--`).

```html
<div class="card card--featured">
  <h2 class="card__title">Pro Plan</h2>
  <button class="card__btn card__btn--disabled">Buy</button>
</div>
```

🎯 **Summary:**

BEM = "`.block__element--modifier` keeps CSS flat (single-class specificity) and modular!"
  </small>
</details>

<hr />

<details>
  <summary> 25) What are CSS Container Queries (`@container`) and `isolation: isolate` / `will-change`?</summary>

  <br/>
  <small>   
- **Container Queries (`@container`):** Allow a component to adapt its layout based on its **parent container's width** rather than the browser viewport:
  ```css
  .sidebar { container-type: inline-size; }
  @container (min-width: 400px) {
    .card { flex-direction: row; }
  }
  ```
- **`will-change`:** Hints to the browser to promote an element to its own GPU compositor layer before an animation starts (`will-change: transform;`). Overusing it wastes GPU memory—use sparingly only on active animations.

🎯 **Summary:**

Modern CSS = "`@container` queries style based on parent width | `will-change` pre-optimizes GPU layers!"
  </small>
</details>

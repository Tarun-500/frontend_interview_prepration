<details>
  <summary> 01) What is Bootstrap and why is it called a "Mobile-First" framework?</summary>

  <br/>
  <small>   
**Bootstrap** is a popular open-source CSS and JavaScript front-end framework used to build responsive, consistent websites quickly using pre-built components and a 12-column grid system.

**Why Mobile-First?**
- Bootstrap's default CSS styles target **mobile devices (`< 576px`) first** without needing any media queries.
- As screen size increases, layout changes are applied upward using `min-width` media queries (`sm`, `md`, `lg`, `xl`, `xxl`).

🎯 **Summary:**

Bootstrap = "Pre-built UI components + 12-column grid + Mobile-first (`min-width`) responsive breakpoints!"
  </small>
</details>

<hr />

<details>
  <summary> 02) How does the Bootstrap 12-Column Grid System work (`container`, `row`, `col`)?</summary>

  <br/>
  <small>   
Bootstrap's grid system uses **CSS Flexbox** and divides the screen width into **12 equal columns**:

1. **`.container` / `.container-fluid`:** Wraps the grid and provides horizontal padding and alignment.
2. **`.row`:** Acts as a flex wrapper (`display: flex; flex-wrap: wrap;`) with negative horizontal margins to offset column gutters.
3. **`.col-*`:** Direct children of `.row` that define how many of the 12 columns an element spans (e.g., `col-md-6` takes 6/12 = 50% width on medium screens and up).

**Example:**

```html
<div class="container">
  <div class="row">
    <div class="col-12 col-md-6 col-lg-4">Column 1</div>
    <div class="col-12 col-md-6 col-lg-4">Column 2</div>
    <div class="col-12 col-md-12 col-lg-4">Column 3</div>
  </div>
</div>
```

🎯 **Summary:**

Grid = "`.container` ➔ `.row` ➔ `.col-*` (Must total 12 columns per row)!"
  </small>
</details>

<hr />

<details>
  <summary> 03) What is the difference between `.container`, `.container-fluid`, and `.container-{breakpoint}`?</summary>

  <br/>
  <small>   
- **`.container`:** Has a responsive fixed `max-width` that jumps at each breakpoint (`540px`, `720px`, `960px`, `1140px`, `1320px`) and stays centered.
- **`.container-fluid`:** Always spans **`width: 100%`** across every screen size (full-bleed layout).
- **`.container-{breakpoint}` (e.g., `.container-lg`):** Stays `100%` wide until the specified breakpoint (`lg`), and then becomes a fixed `max-width` container above it.

**Example:**

```html
<div class="container">Centered fixed-width box</div>
<div class="container-fluid">Full-width edge-to-edge section</div>
<div class="container-lg">100% wide below lg, fixed width at lg+</div>
```

🎯 **Summary:**

Containers = "`.container` (stepped max-width) | `.container-fluid` (always 100%) | `.container-md` (100% until md)!"
  </small>
</details>

<hr />

<details>
  <summary> 04) What are Bootstrap Breakpoints and what are their exact pixel values in Bootstrap 5?</summary>

  <br/>
  <small>   
Bootstrap 5 has **6 default responsive breakpoints**:

- **`xs` (Extra Small):** `< 576px` (Default, no class infix)
- **`sm` (Small):** `≥ 576px` (Landscape phones)
- **`md` (Medium):** `≥ 768px` (Tablets)
- **`lg` (Large):** `≥ 992px` (Laptops/Desktops)
- **`xl` (Extra Large):** `≥ 1200px` (Large desktops)
- **`xxl` (Extra Extra Large):** `≥ 1400px` (Wide monitors — added in Bootstrap 5)

**Example:**

```html
<!-- Hidden on mobile, visible as flex from 768px (md) upward -->
<div class="d-none d-md-flex">Desktop Menu</div>
```

🎯 **Summary:**

Breakpoints = "`xs` (<576) ➔ `sm` (576) ➔ `md` (768) ➔ `lg` (992) ➔ `xl` (1200) ➔ `xxl` (1400)!"
  </small>
</details>

<hr />

<details>
  <summary> 05) What are the major differences between Bootstrap 4 and Bootstrap 5?</summary>

  <br/>
  <small>   
Bootstrap 5 introduced major modern upgrades over Bootstrap 4:

1. **Removed jQuery:** Switched completely to **Vanilla JavaScript** (`bootstrap.Modal`, `bootstrap.Tooltip`), making bundle size smaller and React/Vue integration cleaner.
2. **Dropped IE 10/11 Support:** Enabled modern CSS features like **CSS Custom Properties (Variables)** (`--bs-primary`).
3. **New `xxl` Breakpoint (`≥ 1400px`):** Added for modern high-resolution displays.
4. **RTL (Right-to-Left) Support:** Built-in support for Arabic/Hebrew layouts (changed `ml-*` / `mr-*` to logical **`ms-*` (start)** and **`me-*` (end)**).
5. **Offcanvas Component & Enhanced Forms:** Added native `.offcanvas` drawer and unified custom form controls.

🎯 **Summary:**

Bootstrap 5 = "No jQuery (Vanilla JS) + CSS Variables + `xxl` breakpoint + RTL (`ms-*` / `me-*`)!"
  </small>
</details>

<hr />

<details>
  <summary> 06) Why did Bootstrap 5 replace `ml-*` / `mr-*` and `pl-*` / `pr-*` with `ms-*` / `me-*` and `ps-*` / `pe-*`?</summary>

  <br/>
  <small>   
To support **RTL (Right-to-Left)** languages alongside LTR (Left-to-Right) languages using CSS Logical Properties:

- **`s` stands for Start:** Left in LTR (English), Right in RTL (Arabic).
- **`e` stands for End:** Right in LTR (English), Left in RTL (Arabic).

**Example:**

```html
<!-- margin-start: 3, padding-end: 4 -->
<div class="ms-3 pe-4">RTL-ready spacing</div>
```

🎯 **Summary:**

Spacing Naming = "`ml/mr` replaced by `ms/me` (Start/End) for automatic LTR & RTL support!"
  </small>
</details>

<hr />

<details>
  <summary> 07) What is the difference between `.col`, `.col-auto`, and `.col-6` in Bootstrap?</summary>

  <br/>
  <small>   
- **`.col` (Equal-width auto layout):** Automatically divides available row space equally among all `.col` siblings (e.g., three `.col` divs = 33.33% width each).
- **`.col-auto` (Content-based width):** Sizes the column strictly based on the **natural width of its content** (`flex: 0 0 auto; width: auto;`).
- **`.col-6` (Fixed column span):** Takes an exact `6/12` (`50%`) width of the row.

**Example:**

```html
<div class="row">
  <div class="col-auto">Short Badge</div>
  <div class="col">Takes remaining space</div>
</div>
```

🎯 **Summary:**

Columns = "`.col` (equal split) | `.col-auto` (fits content width) | `.col-6` (exact 50% width)!"
  </small>
</details>

<hr />

<details>
  <summary> 08) How do Gutters (`g-*`, `gx-*`, `gy-*`) work in Bootstrap 5?</summary>

  <br/>
  <small>   
**Gutters** are the horizontal and vertical gaps between grid columns, controlled via padding on columns and negative margins on `.row` (scale `0` to `5`):

- **`gx-*`:** Horizontal spacing between columns (`gx-4`).
- **`gy-*`:** Vertical spacing between wrapped rows (`gy-3`).
- **`g-*`:** Both horizontal and vertical spacing simultaneously (`g-4`).
- **`g-0`:** Removes all gutters completely.

**Example:**

```html
<div class="row g-4">
  <div class="col-6"><div class="p-3 border">Card 1</div></div>
  <div class="col-6"><div class="p-3 border">Card 2</div></div>
</div>
```

🎯 **Summary:**

Gutters = "Apply `g-*`, `gx-*`, `gy-*` directly on `.row` to control column spacing!"
  </small>
</details>

<hr />

<details>
  <summary> 09) What is Bootstrap Reboot (`bootstrap-reboot.css`)?</summary>

  <br/>
  <small>   
**Reboot** is Bootstrap's opinionated CSS reset built on top of `Normalize.css`.

- It ensures consistent default rendering across Chrome, Firefox, Safari, and Edge.
- Sets `box-sizing: border-box` globally on all elements (`*`).
- Switches font sizing to **`rem`** units for responsive typography scaling and removes default top margins from headings and paragraphs.

🎯 **Summary:**

Reboot = "Cross-browser CSS reset + global `border-box` + `rem`-based base typography!"
  </small>
</details>

<hr />

<details>
  <summary> 10) How do Flexbox utility classes work in Bootstrap (`d-flex`, `justify-content-*`, `align-items-*`)?</summary>

  <br/>
  <small>   
Bootstrap provides responsive Flexbox utilities without writing custom CSS:

- **Enable Flex:** `.d-flex`, `.d-inline-flex`, `.d-md-flex`
- **Direction:** `.flex-row`, `.flex-column`, `.flex-md-row`
- **Main Axis (Horizontal):** `.justify-content-start`, `.justify-content-center`, `.justify-content-between`, `.justify-content-end`
- **Cross Axis (Vertical):** `.align-items-start`, `.align-items-center`, `.align-items-stretch`
- **Gap:** `.gap-1` to `.gap-5`

**Example:**

```html
<div class="d-flex justify-content-between align-items-center gap-3">
  <span>Logo</span>
  <button class="btn btn-primary">Login</button>
</div>
```

🎯 **Summary:**

Flex Utilities = "`d-flex` + `justify-content-*` + `align-items-*` + `gap-*`!"
  </small>
</details>

<hr />

<details>
  <summary> 11) How do you customize Bootstrap's default colors and theme (SCSS Variables vs CSS Variables)?</summary>

  <br/>
  <small>   
There are two ways to customize Bootstrap 5:

1. **SCSS Compilation (Recommended for Deep Customization):**
   Override Bootstrap's `!default` Sass variables **before** importing Bootstrap's SCSS files:
   ```scss
   // custom.scss
   $primary: #2563eb;
   $border-radius: 0.75rem;

   @import "../node_modules/bootstrap/scss/bootstrap";
   ```

2. **CSS Custom Properties (Runtime / Dark Mode):**
   Override `--bs-*` CSS variables directly in your stylesheet without recompiling Sass:
   ```css
   :root {
     --bs-primary: #2563eb;
     --bs-body-font-family: 'Inter', sans-serif;
   }
   ```

🎯 **Summary:**

Customize Bootstrap = "Override `$variables` before `@import` in SCSS, or override `--bs-*` CSS variables at runtime!"
  </small>
</details>

<hr />

<details>
  <summary> 12) What is the difference between `data-bs-toggle` and `data-bs-target` attributes in Bootstrap 5?</summary>

  <br/>
  <small>   
Bootstrap 5 uses `data-bs-*` attributes (namespaced with `bs` to avoid conflicts with other libraries) to trigger interactive JS components without writing JavaScript:

- **`data-bs-toggle`:** Defines **what component/action** to trigger (`modal`, `collapse`, `dropdown`, `offcanvas`, `tab`).
- **`data-bs-target`:** Specifies the **CSS selector (`#id` or `.class`)** of the target element to open/close.

**Example:**

```html
<button class="btn btn-primary" data-bs-toggle="modal" data-bs-target="#deleteModal">
  Open Modal
</button>

<div class="modal fade" id="deleteModal" tabindex="-1">...</div>
```

🎯 **Summary:**

Data Attributes = "`data-bs-toggle` (action type) + `data-bs-target` (target element `#id`)!"
  </small>
</details>

<hr />

<details>
  <summary> 13) What is the difference between a Bootstrap Modal and an Offcanvas component?</summary>

  <br/>
  <small>   
- **Modal (`.modal`):** A centered dialog popup overlay that interrupts user workflow for confirmations, forms, or alerts.
- **Offcanvas (`.offcanvas`):** A hidden sidebar drawer that slides in smoothly from the **left, right, top, or bottom edge** of the viewport (`offcanvas-start`, `offcanvas-end`)—commonly used for mobile navigation menus, shopping carts, and filter panels.

**Example:**

```html
<div class="offcanvas offcanvas-end" tabindex="-1" id="cartDrawer">
  <div class="offcanvas-header"><h5>Your Cart</h5></div>
  <div class="offcanvas-body">Cart items here...</div>
</div>
```

🎯 **Summary:**

Modal vs Offcanvas = "Modal = centered popup dialog | Offcanvas = edge-sliding drawer!"
  </small>
</details>

<hr />

<details>
  <summary> 14) How does Form Validation work in Bootstrap 5 (`.was-validated`, `.is-valid`, `.is-invalid`)?</summary>

  <br/>
  <small>   
Bootstrap supports both browser-native validation styling and custom server/JS validation states:

1. **Browser Validation (`.needs-validation` + `.was-validated`):**
   Add `novalidate` to `<form>`, check `form.checkValidity()` on submit, and add `.was-validated` class to reveal `.valid-feedback` or `.invalid-feedback`.
2. **Manual / React Validation (`.is-valid` / `.is-invalid`):**
   Directly toggle `.is-invalid` on an `<input>` (e.g., from React Hook Form/API error) to display the sibling `.invalid-feedback` message.

**Example:**

```html
<input type="email" class="form-control is-invalid" />
<div class="invalid-feedback">Please enter a valid email address.</div>
```

🎯 **Summary:**

Form Validation = "Use `.was-validated` for native HTML5 checks or `.is-invalid` + `.invalid-feedback` for custom/React validation!"
  </small>
</details>

<hr />

<details>
  <summary> 15) What are Bootstrap Cards, List Groups, and Stretched Links?</summary>

  <br/>
  <small>   
- **Card (`.card`):** A flexible bordered content container with `.card-header`, `.card-img-top`, `.card-body`, `.card-title`, and `.card-footer`.
- **Stretched Link (`.stretched-link`):** Adding `.stretched-link` to an `<a>` tag inside a `.card` makes the **entire card clickable** using a CSS `::after` pseudo-element covering the nearest `position: relative` parent.

**Example:**

```html
<div class="card" style="width: 18rem;">
  <div class="card-body">
    <h5 class="card-title">Product Name</h5>
    <a href="/product/1" class="btn btn-primary stretched-link">View Details</a>
  </div>
</div>
```

🎯 **Summary:**

Stretched Link = "`.stretched-link` makes the entire parent `.card` clickable via `::after`!"
  </small>
</details>

<hr />

<details>
  <summary> 16) How do `order-*` and `offset-*` classes work in the Bootstrap Grid?</summary>

  <br/>
  <small>   
- **`.order-*` (`order-1` to `order-5`, `order-first`, `order-last`):** Visually reorders grid columns across breakpoints without changing the HTML DOM order (e.g., image on top on mobile, on right on desktop).
- **`.offset-*` (`offset-md-3`):** Pushes a column to the right by adding left margin equal to that number of columns (e.g., `col-md-6 offset-md-3` centers a 6-column box).

**Example:**

```html
<div class="row">
  <div class="col-md-6 order-2 order-md-1">Text Content</div>
  <div class="col-md-6 order-1 order-md-2">Hero Image</div>
</div>
```

🎯 **Summary:**

Grid Positioning = "`.order-*` changes visual sequence | `.offset-*` adds left column spacing!"
  </small>
</details>

<hr />

<details>
  <summary> 17) What is the difference between `.d-none` vs `.invisible`, and how do responsive display utilities work?</summary>

  <br/>
  <small>   
- **`.d-none`:** Applies `display: none !important;`—completely removes the element from layout flow (takes zero space).
- **`.invisible`:** Applies `visibility: hidden !important;`—hides the element visually, but it **still occupies layout space**.
- **Responsive Display:** Combine breakpoints like `.d-none .d-lg-block` (hidden on mobile/tablet, visible on desktop `≥ 992px`).

🎯 **Summary:**

Visibility = "`.d-none` removes space (`display: none`) | `.invisible` keeps empty space (`visibility: hidden`)!"
  </small>
</details>

<hr />

<details>
  <summary> 18) How do you use Bootstrap safely inside a React project (Bootstrap vs React-Bootstrap)?</summary>

  <br/>
  <small>   
Directly loading Bootstrap's vanilla JS bundle (`bootstrap.bundle.min.js`) in React can cause conflicts because Bootstrap JS mutates the **Real DOM** directly, bypassing React's **Virtual DOM**.

**Best Practices in React:**
1. **CSS-Only Import:** Import only `bootstrap/dist/css/bootstrap.min.css` and manage modal/dropdown open states with React `useState`.
2. **Use `react-bootstrap` or `reactstrap`:** Dedicated React component libraries (`<Modal>`, `<Accordion>`, `<Dropdown>`) that rebuild Bootstrap's JS behavior natively using React state and props.

🎯 **Summary:**

Bootstrap in React = "Use `react-bootstrap` or CSS-only import so Bootstrap JS never clashes with React's Virtual DOM!"
  </small>
</details>

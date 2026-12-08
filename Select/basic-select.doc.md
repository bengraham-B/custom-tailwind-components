# Dropdown Component — Full Overview

A walkthrough of the component from four angles: **structure & positioning**, **styling**, **the JavaScript**, and **how they interact**.

---

## 1. Structure & Positioning

### The DOM skeleton

```
body (flex, centered)
└── card (static)
    ├── header
    └── wrapper (relative ← the anchor)
        ├── button#dropdownTrigger
        └── div#dropdownMenu (absolute ← positioned against wrapper)

└── div#dropdownBackdrop (fixed inset-0, sibling of card)
```

### The key: the wrapper is `relative`

```html
<div class="relative w-full no-overflow-clip">
    <button id="dropdownTrigger">…</button>
    <div id="dropdownMenu" class="absolute top-[calc(100%+8px)] left-0 …">…</div>
</div>
```

An `absolute` element positions itself against its **nearest positioned ancestor** — any ancestor with `position: relative | absolute | fixed | sticky`. Without `relative` on the wrapper, the browser walks up the tree until it finds one, or falls back to the **initial containing block** (the viewport). That would put the panel at the top-left of the screen.

With `relative` on the wrapper, `top` / `left` on the panel resolve against the **wrapper's box**. Since the trigger is `w-full`, the wrapper's box === the trigger's box. So:

| Class | Computed effect |
|---|---|
| `top-[calc(100%+8px)]` | Panel's top sits **8px below the wrapper's bottom** (= 8px below the trigger) |
| `left-0` | Panel's left aligns with the wrapper's left |
| `w-full` | Panel's width matches the wrapper (= trigger width) |
| `z-50` | Above the backdrop (`z-40`) and the trigger |

The `100%` in `top` resolves against the **wrapper's height**, not the viewport — because the wrapper is now the containing block. That's why the gap is always exactly 8px regardless of the trigger's height.

> **Fix from Step 3:** the panel must be *inside* the `relative` wrapper. If it were a sibling, its nearest positioned ancestor would be the viewport and `top-[calc(100%+8px)]` would be wrong.

### Why the backdrop is outside the card

```html
<div id="dropdownBackdrop" class="fixed inset-0 z-40 bg-transparent hidden"></div>
```

- `fixed` positions against the **viewport**, not any ancestor.
- Being a **sibling of the card** (not inside it) means no future parent `overflow`, `transform`, or `filter` can break its `fixed` behavior. (`transform` on an ancestor makes `fixed` children behave like `absolute` — a classic gotcha.)
- `hidden` = `display: none` when closed. When opened, it becomes a full-screen transparent click target.

### Why `no-overflow-clip` exists

```css
.no-overflow-clip { overflow: visible !important; }
```

If any ancestor of the panel had `overflow: hidden | auto | scroll`, the panel would be **clipped** to that ancestor's box — the part hanging below the trigger would be cut off. The helper class guarantees the wrapper (and its parent card) stay `overflow: visible`. Applied to both the wrapper and the card.

---

## 2. Styles — design system alignment

### The trigger

```html
class="w-full flex items-center justify-between bg-white border border-[#CBD3D9] rounded-[10px] 
       px-4 py-3 text-left text-[#1B2730] text-sm font-medium 
       hover:border-[#0B6E6E] 
       focus:outline-none focus:ring-2 focus:ring-[#0B6E6E] focus:ring-opacity-20 
       transition-colors"
```

| Class | Purpose |
|---|---|
| `flex items-center justify-between` | Label left, chevron right, vertically centered |
| `border border-[#CBD3D9]` | Your **input border** color |
| `rounded-[10px]` | Your **standard button/input radius** |
| `hover:border-[#0B6E6E]` | **Brand teal** border on hover |
| `focus:ring-2 focus:ring-[#0B6E6E] focus:ring-opacity-20` | 2px teal ring at 20% opacity on focus |
| `transition-colors` | Smooth border/background transition |

> **Gotcha:** there must be **no space** after `focus:`. `focus: ring-2` is two classes — a bare `focus:` (does nothing) and `ring-2` (always-on ring).

### The chevron

```html
class="w-5 h-5 text-[#5B6B76] transition-transform duration-200"
```

- `transition-transform duration-200` pre-wires the rotation. When JS sets `style.transform = 'rotate(180deg)'`, it animates over 200ms.
- Rotation is done via **inline style** (`element.style.transform = …`) rather than toggling a Tailwind class like `rotate-180`, because inline `style` doesn't conflict with the class list and doesn't require rebuilding the `class` attribute string.

### The panel

```html
class="absolute top-[calc(100%+8px)] left-0 z-50 w-full 
       bg-white border border-[#E1E6EA] rounded-[12px] shadow-xl 
       hidden overflow-hidden"
```

| Class | Purpose |
|---|---|
| `rounded-[12px]` | Your **dropdown** radius |
| `border-[#E1E6EA]` | Default border |
| `shadow-xl` | High-elevation drop shadow |
| `overflow-hidden` | Clips the list items' hover backgrounds to the panel's rounded corners |
| `hidden` | `display: none` while closed |

> **Note:** `overflow-hidden` *on the panel itself* is different from `no-overflow-clip` on the *wrapper*. The first clips children of the panel to its rounded corners. The second prevents an *ancestor* from clipping the panel.

### The list

```html
<ul class="max-h-80 overflow-y-auto custom-scroll py-1" id="dropdownList">
```

| Class | Purpose |
|---|---|
| `max-h-80` | 20rem (320px) — list grows up to this, then scrolls |
| `overflow-y-auto` | Scrollbar appears **only when needed** |
| `py-1` | Tiny gap so first/last item's hover background clears the panel's rounded corners |
| `custom-scroll` | WebKit scrollbar styling (see below) |

```css
.custom-scroll::-webkit-scrollbar { width: 6px; }
.custom-scroll::-webkit-scrollbar-track { background: #EEF1F3; border-radius: 10px; }
.custom-scroll::-webkit-scrollbar-thumb { background: #CBD3D9; border-radius: 10px; }
.custom-scroll::-webkit-scrollbar-thumb:hover { background: #8A979F; }
```

Firefox uses its native scrollbar — accepted trade-off (could add `scrollbar-width` / `scrollbar-color` if needed).

### The items

```html
class="dropdown-item flex items-center justify-between px-4 py-3 text-sm text-[#1B2730] 
       cursor-pointer hover:bg-[#E8F4F4] transition-colors"
```

| Class | Purpose |
|---|---|
| `flex items-center justify-between` | Label left, checkmark right |
| `hover:bg-[#E8F4F4]` | **Brand tint** hover |
| `cursor-pointer` | Mouse pointer on hover |

The checkmark SVG has class `checkmark … hidden` — always present in the DOM, just hidden. Showing/hiding is a one-class toggle, cheaper than creating/destroying DOM nodes.

---

## 3. The JavaScript — what each block does

The whole script is an **IIFE** (`(function () { … })()`) so its variables don't leak into global scope. It runs once, right after the DOM is parsed (since the `<script>` is at the bottom of `<body>`).

### DOM references

```js
const trigger       = document.getElementById('dropdownTrigger');
const menu          = document.getElementById('dropdownMenu');
const backdrop      = document.getElementById('dropdownBackdrop');
const chevron       = document.getElementById('chevronIcon');
const selectedLabel = document.getElementById('selectedLabel');
const items         = document.querySelectorAll('.dropdown-item');
```

`getElementById` returns a single element; `querySelectorAll` returns a static `NodeList` (a snapshot — fine here because the items don't change).

### Open / close helpers

```js
function openDropdown() {
    menu.classList.remove('hidden');
    backdrop.classList.remove('hidden');
    trigger.setAttribute('aria-expanded', 'true');
    chevron.style.transform = 'rotate(180deg)';
}

function closeDropdown() {
    menu.classList.add('hidden');
    backdrop.classList.add('hidden');
    trigger.setAttribute('aria-expanded', 'false');
    chevron.style.transform = 'rotate(0deg)';
}
```

Both helpers keep **four pieces of state** in sync:

1. Panel visibility
2. Backdrop visibility
3. `aria-expanded` (screen-reader signal)
4. Chevron rotation

Having one place per direction means every close path (backdrop, item, Escape) does the *exact same thing*. No copy-paste drift, no "I forgot to reset the chevron" bugs.

### 1. Trigger click → toggle

```js
trigger.addEventListener('click', function (e) {
    e.stopPropagation();
    const isOpen = !menu.classList.contains('hidden');
    if (isOpen) closeDropdown();
    else        openDropdown();
});
```

- **`e.stopPropagation()`** — prevents the click from bubbling. If we had a document-level `click` handler, that handler might fire too and immediately close the panel (the "opens and closes instantly" bug).
- **DOM as source of truth** — the toggle reads the current state (`!menu.classList.contains('hidden')`) rather than a separate boolean variable. No risk of the boolean drifting from what's on screen.

### 2. Backdrop click → close

```js
backdrop.addEventListener('click', closeDropdown);
```

One line. The backdrop covers the viewport when open, so **any click outside the panel** hits the backdrop → closes.

> **Bonus behavior:** clicking the trigger *while the panel is open* hits the backdrop (it's `z-40`, above the trigger) and closes — exactly the "click trigger again to close" behavior, without the trigger handler needing to fire.

### 3. Item click → select

```js
items.forEach(function (item) {
    item.addEventListener('click', function (e) {
        e.stopPropagation();

        const value = item.getAttribute('data-value');
        selectedLabel.textContent = value;

        items.forEach(function (i) {
            i.setAttribute('aria-selected', 'false');
            const cm = i.querySelector('.checkmark');
            if (cm) cm.classList.add('hidden');
        });

        item.setAttribute('aria-selected', 'true');
        const currentCm = item.querySelector('.checkmark');
        if (currentCm) currentCm.classList.remove('hidden');

        closeDropdown();
    });
});
```

Step-by-step:

1. **Read `data-value`** — e.g. `"Option Three"`. Keeping the value in an attribute (rather than scraping text content, which might have whitespace) is more robust.
2. **Reset all items** — every row's `aria-selected="false"`, every checkmark gets `hidden`.
3. **Then mark the clicked item** — `aria-selected="true"`, its checkmark loses `hidden`.
   > **Order matters:** resetting after marking would undo the selection.
4. **`closeDropdown()`** — reuses the same helper.

`e.stopPropagation()` prevents the item click from bubbling further (defense in depth — protects against future document-level handlers).

### 4. Escape key → close + refocus

```js
document.addEventListener('keydown', function (e) {
    if (e.key === 'Escape' && !menu.classList.contains('hidden')) {
        closeDropdown();
        trigger.focus();
    }
});
```

- **Attached to `document`**, not the trigger — so it fires regardless of what has focus. Pressing Escape works even if focus is on a list item or the body.
- **Guard `!menu.classList.contains('hidden')`** — prevents unnecessary work + `focus()` stealing focus when the panel is already closed.
- **`trigger.focus()`** — returns keyboard focus to the trigger, the expected affordance after Escape. A screen-reader user then hears the trigger's current label.

### 5. Clicks inside the menu don't bubble

```js
menu.addEventListener('click', function (e) {
    e.stopPropagation();
});
```

Belt-and-braces. The item handlers already `stopPropagation`, but this catches clicks on the **header**, **footer**, or **padding** of the list. Without it, a click on the header could bubble to a future document-level handler. Cost: zero.

---

## 4. How it all works together — a timeline

### Opening

1. User clicks trigger.
2. Trigger handler → `isOpen` is `false` → `openDropdown()`.
3. Panel loses `hidden` → `display: block` → appears.
4. Backdrop loses `hidden` → becomes a full-screen `z-40` layer.
5. `aria-expanded` becomes `"true"`.
6. Chevron `transform` becomes `rotate(180deg)` → transitions over 200ms.
7. Panel is `z-50` (above the backdrop), so it's clickable. Everything outside the panel hits the backdrop.

### Selecting an item

1. User clicks a row.
2. Item handler → label updates, all rows reset, clicked row marked, panel closes.
3. Backdrop disappears → outside clicks stop being intercepted.
4. `aria-expanded="false"`, chevron back to `0deg`.

### Clicking outside

1. Backdrop (only visible when open) receives the click.
2. `closeDropdown()` runs — same final state as selecting.

### Pressing Escape

1. Document-level keydown fires.
2. Panel is open → `closeDropdown()` runs, then `trigger.focus()`.

Every path funnels through `openDropdown()` / `closeDropdown()`, so the panel, backdrop, `aria-expanded`, and chevron are **always in sync**. That's the design invariant that keeps this component bug-free as it grows.

---

## TL;DR

- **Positioning:** `relative` wrapper + `absolute` panel with `top-[calc(100%+8px)]` is what makes the panel hang 8px under the trigger. `z-50` panel / `z-40` backdrop gives the click ordering. `overflow-hidden` on the panel clips the rounded corners; `no-overflow-clip` on ancestors prevents them clipping the panel.
- **Styling:** every class maps to a token from your design system — `#CBD3D9` input border, `#E1E6EA` default border, `#0B6E6E` brand teal, `#E8F4F4` brand tint, `#12405F` navy header, `rounded-[10px]` button / `rounded-[12px]` panel, `shadow-xl`. The `transition-*` classes pre-wire animations so JS only has to change the end state.
- **JavaScript:** two helpers (`openDropdown` / `closeDropdown`) that sync four pieces of state, five event listeners (trigger, backdrop, each item, Escape, menu-bubble-stop), and a DOM-as-source-of-truth toggle that avoids a drifting boolean. That's it — ~40 lines of actual logic.
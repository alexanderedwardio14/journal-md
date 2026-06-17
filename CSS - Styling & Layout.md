# CSS — Styling & Layout

> Dokumentasi CSS: dari selektor dasar sampai layout modern (Flexbox, Grid, Animations).

## Daftar Isi

- [Apa itu CSS?](#apa-itu-css)
- [Cara Pakai CSS](#cara-pakai-css)
- [Selektor](#selektor)
- [Box Model](#box-model)
- [Units & Values](#units--values)
- [Typography](#typography)
- [Colors & Background](#colors--background)
- [Display & Positioning](#display--positioning)
- [Flexbox](#flexbox)
- [Grid](#grid)
- [Responsive Design](#responsive-design)
- [Transitions & Animations](#transitions--animations)
- [Pseudo-classes & Pseudo-elements](#pseudo-classes--pseudo-elements)
- [Custom Properties (CSS Variables)](#custom-properties-css-variables)
- [Modern CSS](#modern-css)
- [Utility Frameworks (Tailwind)](#utility-frameworks-tailwind)
- [Best Practices](#best-practices)
- [Referensi](#referensi)

---

## Apa itu CSS?

**CSS (Cascading Style Sheets)** adalah bahasa untuk mendeskripsikan **bagaimana** elemen HTML ditampilkan — warna, ukuran, layout, animasi, dan responsive behavior.

```
HTML = Struktur  (apa yang ada)
CSS  = Tampilan (bagaimana tampil)

Cascade: Inline > ID > Class > Element
Specificity: (inline:1000) > (#id:100) > (.class:10) > (element:1)
```

---

## Cara Pakai CSS

```html
<!-- 1. Inline (langsung di element — specificity tertinggi) -->
<p style="color: red; font-size: 16px;">Teks merah</p>

<!-- 2. Internal (di <style> tag) -->
<head>
    <style>
        p { color: blue; }
    </style>
</head>

<!-- 3. External (file .css terpisah — RECOMMENDED) -->
<head>
    <link rel="stylesheet" href="style.css">
</head>
```

```css
/* External: style.css */

/* Reset / Normalize */
*,
*::before,
*::after {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

/* Base styles */
body {
    font-family: 'Inter', system-ui, sans-serif;
    line-height: 1.6;
    color: #1a1a1a;
}
```

---

## Selektor

```css
/* ── BASIC SELECTORS ── */

*                    { }  /* Universal — semua element */
p                    { }  /* Type — semua <p> */
.class               { }  /* Class — semua element dengan class="class" */
#id                  { }  /* ID — element dengan id="id" */
[attr]               { }  /* Attribute — element yang punya attr */
[attr="value"]       { }  /* Attribute value */
[attr~="value"]       { }  /* Attribute contains word */
[attr*="value"]       { }  /* Attribute contains substring */
[attr^="value"]       { }  /* Attribute starts with */
[attr$="value"]       { }  /* Attribute ends with */

/* ── COMBINATOR SELECTORS ── */
div p                { }  /* Descendant — <p> di dalam <div> (kedalaman berapa saja) */
div > p              { }  /* Direct child — <p> anak langsung <div> */
div + p              { }  /* Adjacent sibling — <p> tepat setelah <div> */
div ~ p              { }  /* General sibling — <p> setelah <div> (bisa tidak tepat) */

/* ── GROUPING ── */
h1, h2, h3           { }  /* Multiple selectors */

/* ── ATTRIBUTE SELECTORS (practical) ── */
input[type="email"]       { }
a[href^="https"]          { }  /* Links that start with https */
a[href$=".pdf"]           { }  /* PDF links */
a[href*="example.com"]    { }  /* Links containing domain */
img:not([alt])            { }  /* Images without alt — untuk debug accessibility */
input:disabled            { }
input:checked             { }
```

---

## Box Model

```
┌─────────────────────────────────────────────────────┐
│                    BOX MODEL                         │
│                                                      │
│  ┌──────────────────────────────────────────────┐   │
│  │                 MARGIN (luar)                 │   │
│  │  ┌────────────────────────────────────────┐  │   │
│  │  │           BORDER                       │  │   │
│  │  │  ┌──────────────────────────────────┐  │  │   │
│  │  │  │        PADDING (dalam)           │  │  │   │
│  │  │  │  ┌────────────────────────────┐  │  │  │   │
│  │  │  │  │      CONTENT               │  │  │  │   │
│  │  │  │  │  width × height             │  │  │  │   │
│  │  │  │  └────────────────────────────┘  │  │  │   │
│  │  │  └──────────────────────────────────┘  │  │   │
│  │  └────────────────────────────────────────┘  │   │
│  └──────────────────────────────────────────────┘   │
│                                                      │
│  DEFAULT (content-box):                              │
│  Total width = width + padding-left + padding-right │
│               + border-left + border-right           │
│               + margin-left + margin-right           │
│                                                      │
│  BORDER-BOX (recommended):                           │
│  Total width = width (padding & border included)    │
│  + margin-left + margin-right                        │
└─────────────────────────────────────────────────────┘
```

```css
/* PENTING: Selalu gunakan border-box */
*,
*::before,
*::after {
    box-sizing: border-box;
}

/* Box Model shorthand */
.element {
    margin: 10px;                    /* semua sisi */
    margin: 10px 20px;               /* atas-bawah | kiri-kanan */
    margin: 10px 20px 15px;          /* atas | kiri-kanan | bawah */
    margin: 10px 20px 15px 5px;      /* atas | right | bottom | left (clockwise) */

    padding: 10px 20px;              /* shorthand sama */

    border: 2px solid #ccc;          /* width | style | color */
    border-radius: 8px;

    /* Individual sides */
    margin-top: 10px;
    padding-left: 15px;
    border-bottom: 1px solid #eee;
}
```

---

## Units & Values

```css
.element {
    /* ── ABSOLUTE ── */
    width: 300px;           /* Pixel — fixed */
    font-size: 16pt;        /* Point — print */

    /* ── RELATIVE ── */
    font-size: 1rem;        /* Relative to root font-size (default: 16px) */
    font-size: 1.5em;       /* Relative to parent font-size */
    width: 50%;             /* 50% dari parent width */
    font-size: 80%;          /* 80% dari parent font-size */

    /* ── VIEWPORT ── */
    width: 100vw;           /* 100% viewport width */
    height: 100vh;          /* 100% viewport height */
    width: 50vw;
    font-size: 3vmin;       /* 3% dari viewport minimum dimension */
    font-size: 3vmax;       /* 3% dari viewport maximum dimension */

    /* ── CSS FUNCTIONS ── */
    width: calc(100% - 40px);         /* Calculate */
    width: min(90%, 1200px);         /* Minimum of values */
    width: max(300px, 50%);          /* Maximum of values */
    width: clamp(300px, 50%, 1200px); /* Min, preferred, max */

    /* ── COLORS ── */
    color: red;                      /* Named color */
    color: #ff0000;                  /* HEX */
    color: #f00;                     /* HEX shorthand */
    color: #ff0000aa;                /* HEX + alpha */
    color: rgb(255, 0, 0);           /* RGB */
    color: rgba(255, 0, 0, 0.5);     /* RGBA */
    color: hsl(0, 100%, 50%);        /* HSL */
    color: hsla(0, 100%, 50%, 0.5);  /* HSLA */
    color: oklch(62% 0.15 30);       /* OKLCH (perceptual) */
    color: color-mix(in sred, blue, red); /* Mix colors */
}
```

---

## Typography

```css
body {
    font-family: 'Inter', -apple-system, BlinkMacSystemFont,
                 'Segoe UI', Roboto, sans-serif;

    /* System font stack (fallback terbaik) */
    font-family: system-ui, -apple-system, sans-serif;

    font-size: 1rem;        /* 16px default */
    font-weight: 400;       /* normal */
    line-height: 1.6;       /* 1.5-1.7 untuk body text */
    letter-spacing: 0.01em; /* sedikit spacing untuk readability */
    color: #1a1a1a;
}

h1 {
    font-size: clamp(1.8rem, 4vw, 3rem);  /* Responsive font */
    font-weight: 700;
    line-height: 1.2;
    letter-spacing: -0.02em;  /* Tightening untuk heading */
}

h2 {
    font-size: clamp(1.4rem, 3vw, 2rem);
    font-weight: 600;
    line-height: 1.3;
}

p {
    max-width: 72ch;         /* Optimal reading width */
    margin-bottom: 1.5rem;
}

/* Text utilities */
.text-center   { text-align: center; }
.text-right    { text-align: right; }
.truncate      { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.uppercase     { text-transform: uppercase; }
.bold          { font-weight: 700; }
.italic        { font-style: italic; }
.underline     { text-decoration: underline; }
.no-underline  { text-decoration: none; }
.line-through  { text-decoration: line-through; }

/* Custom font */
@font-face {
    font-family: 'CustomFont';
    src: url('/fonts/customfont.woff2') format('woff2');
    font-weight: 400;
    font-style: normal;
    font-display: swap;  /* Tampilkan fallback dulu */
}
```

---

## Colors & Background

```css
.element {
    /* ── BACKGROUND ── */
    background-color: #ffffff;
    background-color: transparent;

    /* Gradient */
    background: linear-gradient(135deg, #667eea, #764ba2);
    background: linear-gradient(to right, #0f0c29, #302b63, #24243e);
    background: radial-gradient(circle, #ff6b6b, #ee5a24);
    background: conic-gradient(from 0deg, red, yellow, green, blue, red);

    /* Image */
    background-image: url('bg.jpg');
    background-size: cover;          /* Fill container */
    background-size: contain;        /* Fit inside */
    background-position: center;
    background-repeat: no-repeat;
    background-attachment: fixed;    /* Parallax effect */

    /* Shorthand */
    background: #fff url('bg.jpg') center/cover no-repeat;

    /* Multiple backgrounds */
    background:
        linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)),
        url('hero.jpg') center/cover;

    /* Background blur */
    backdrop-filter: blur(10px);
    -webkit-backdrop-filter: blur(10px);

    /* Opacity */
    opacity: 0.9;                    /* Whole element + children */
    background-color: rgb(0 0 0 / 0.5);  /* Only background */

    /* Blend modes */
    background-blend-mode: multiply;
    mix-blend-mode: difference;
}
```

---

## Display & Positioning

```css
/* ── DISPLAY ── */
.display-block       { display: block; }
.display-inline      { display: inline; }
.display-inline-block { display: inline-block; }  /* Inline tapi bisa width/height */
.display-flex        { display: flex; }
.display-grid        { display: grid; }
.display-none        { display: none; }
.hidden              { visibility: hidden; }      /* Tetap ambil space */

/* ── VISIBILITY ── */
.invisible {
    visibility: hidden;      /* Hidden tapi tetap ada di layout */
}
.gone {
    display: none;           /* Hilang total dari layout */
}
.transparent {
    opacity: 0;              /* Invisible tapi bisa di-klik */
}

/* ── POSITION ── */
.static {
    position: static;        /* Default — normal flow */
}
.relative {
    position: relative;      /* Offset dari posisi normalnya */
    top: 10px;
    left: 20px;
}
.absolute {
    position: absolute;      /* Relative ke ancestor terdekat yang positioned */
    top: 0;
    right: 0;
}
.fixed {
    position: fixed;         /* Relative ke viewport */
    top: 0;
    left: 0;
    width: 100%;
    z-index: 1000;
}
.sticky {
    position: sticky;        /* Hybrid: relative sampai threshold, lalu fixed */
    top: 0;
    z-index: 100;
}

/* ── Z-INDEX ── */
/* Hanya bekerja pada element yang positioned (non-static) */
/* Default: auto (0) — urutan di DOM menentukan stacking */
.z-0    { z-index: 0; }
.z-10   { z-index: 10; }
.z-50   { z-index: 50; }
.z-100  { z-index: 100; }
.z-auto { z-index: auto; }

/* ── OVERFLOW ── */
.overflow-auto     { overflow: auto; }      /* Scroll kalau perlu */
.overflow-hidden   { overflow: hidden; }    /* Clip content */
.overflow-scroll   { overflow: scroll; }    /* Always show scrollbar */
.overflow-x-auto   { overflow-x: auto; }    /* Horizontal scroll only */
.overflow-y-auto   { overflow-y: auto; }    /* Vertical scroll only */

/* ── STACKING CONTEXT ── */
/* Setiap z-index "terisolasi" dalam stacking context */
/* Stacking context baru dibuat oleh: positioned + z-index, opacity, transform, filter, etc. */
```

---

## Flexbox

```
┌──────────────────────────────────────────────────────────────┐
│                       FLEXBOX                                 │
│                                                               │
│  CONTAINER (display: flex)         ITEMS                      │
│  ┌──────────────────────────┐      ┌─────┐ ┌─────┐ ┌─────┐  │
│  │ justify-content          │      │  1  │ │  2  │ │  3  │  │
│  │ (MAIN AXIS)              │      └─────┘ └─────┘ └─────┘  │
│  │ ──────────────────────▶  │                                │
│  │ align-items              │      Main Axis: horizontal     │
│  │ (CROSS AXIS)             │      Cross Axis: vertical      │
│  │ ──────────               │                                │
│  │ │                        │      Kalau flex-direction:     │
│  │ ▼                        │      column → dibalik         │
│  └──────────────────────────┘                                │
└──────────────────────────────────────────────────────────────┘
```

```css
/* ── FLEX CONTAINER ── */
.flex-container {
    display: flex;

    /* Direction */
    flex-direction: row;             /* Default: left→right */
    flex-direction: row-reverse;     /* Right→left */
    flex-direction: column;          /* Top→bottom */
    flex-direction: column-reverse;  /* Bottom→top */

    /* Wrapping */
    flex-wrap: nowrap;               /* Default: semua di satu baris */
    flex-wrap: wrap;                 /* Wrap ke baris baru */
    flex-wrap: wrap-reverse;

    /* Shorthand */
    flex-flow: row wrap;

    /* Main axis alignment (justify) */
    justify-content: flex-start;     /* Default */
    justify-content: flex-end;
    justify-content: center;
    justify-content: space-between;
    justify-content: space-around;
    justify-content: space-evenly;

    /* Cross axis alignment (items) */
    align-items: stretch;            /* Default: stretch */
    align-items: flex-start;
    align-items: flex-end;
    align-items: center;
    align-items: baseline;           /* Text baseline */

    /* Cross axis alignment (content — multi-line) */
    align-content: flex-start;
    align-content: flex-end;
    align-content: center;
    align-content: space-between;
    align-content: space-around;
    align-content: stretch;

    /* Gap */
    gap: 1rem;
    gap: 1rem 2rem;                  /* row-gap column-gap */
    row-gap: 1rem;
    column-gap: 2rem;
}

/* ── FLEX ITEMS ── */
.flex-item {
    flex-grow: 0;      /* Default: 0 = jangan grow */
    flex-shrink: 1;    /* Default: 1 = bisa shrink */
    flex-basis: auto;  /* Default: ukuran content */

    /* Shorthand: grow shrink basis */
    flex: 0 1 auto;    /* Default */
    flex: 1;           /* flex: 1 1 0 — grow + shrink equally */
    flex: 0 0 200px;   /* Fixed 200px, no grow, no shrink */
    flex: 1 0 auto;    /* Grow, don't shrink, start from content size */

    /* Individual alignment override */
    align-self: auto;
    align-self: flex-start;
    align-self: flex-end;
    align-self: center;
    align-self: stretch;

    /* Order */
    order: 0;          /* Default */
    order: -1;         /* Pindah ke depan */
    order: 1;          /* Pindah ke belakang */
}

/* ── COMMON FLEX PATTERNS ── */
/* Center everything */
.center-all {
    display: flex;
    justify-content: center;
    align-items: center;
}

/* Push last item to right */
.push-right {
    margin-left: auto;
}

/* Equal width columns */
.equal-columns {
    display: flex;
    gap: 1rem;
}
.equal-columns > * {
    flex: 1;
}

/* Sidebar layout */
.with-sidebar {
    display: flex;
    gap: 2rem;
}
.sidebar {
    flex: 0 0 250px;      /* Fixed sidebar */
}
.main-content {
    flex: 1;              /* Fill remaining space */
}
```

---

## Grid

```
┌──────────────────────────────────────────┐
│                  CSS GRID                 │
│                                           │
│  grid-template-columns: 200px 1fr 200px  │
│                                           │
│  ┌────────┬─────────────────┬────────┐   │
│  │  200px │    1fr          │  200px │   │
│  │  200px │    1fr          │  200px │   │
│  │  200px │    1fr          │  200px │   │
│  └────────┴─────────────────┴────────┘   │
│                                           │
│  Explicit: rows + columns ditentukan      │
│  Implicit: sisanya auto-generated         │
│  Lines: garis pembatas (1-based)          │
│  Tracks: row/column                       │
│  Cells: 1 kotak                         │
│  Areas: gabungan cells yang diberi nama   │
└──────────────────────────────────────────┘
```

```css
/* ── GRID CONTAINER ── */
.grid-container {
    display: grid;

    /* Define columns */
    grid-template-columns: 1fr 1fr 1fr;           /* 3 equal */
    grid-template-columns: 250px 1fr 250px;       /* Sidebar + content */
    grid-template-columns: repeat(3, 1fr);        /* 3 equal (shorthand) */
    grid-template-columns: repeat(auto-fill, minmax(250px, 1fr)); /* Responsive */
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));  /* No empty tracks */

    /* Define rows */
    grid-template-rows: auto 1fr auto;            /* Header content footer */
    grid-template-rows: repeat(3, 100px);

    /* Gap */
    gap: 1.5rem;
    row-gap: 1rem;
    column-gap: 2rem;

    /* Alignment */
    justify-items: start;     /* Horizontal per cell */
    justify-items: center;
    justify-items: stretch;   /* Default */
    align-items: start;       /* Vertical per cell */
    align-items: center;
    align-items: stretch;     /* Default */

    /* Content alignment (geser seluruh grid kalau grid lebih kecil dari container) */
    justify-content: center;
    align-content: center;

    /* Named grid areas */
    grid-template-areas:
        "header  header  header"
        "sidebar content aside"
        "footer  footer  footer";
}

/* ── GRID PLACEMENT ── */
.header  { grid-area: header; }
.sidebar { grid-area: sidebar; }
.content { grid-area: content; }
.aside   { grid-area: aside; }
.footer  { grid-area: footer; }

/* ── GRID ITEMS ── */
.grid-item {
    /* Line-based placement */
    grid-column-start: 1;
    grid-column-end: 3;
    grid-column: 1 / 3;           /* Shorthand: start / end */
    grid-column: 1 / -1;          /* Span sampai akhir */
    grid-column: 1 / span 2;      /* Span 2 columns */
    grid-column: 1;               /* Default: hanya di column 1 */

    grid-row: 1 / 3;

    /* Shorthand */
    grid-area: 1 / 1 / 3 / 3;     /* row-start / col-start / row-end / col-end */

    /* Self alignment override */
    justify-self: center;
    align-self: center;
}

/* ── COMMON GRID PATTERNS ── */

/* Auto-responsive cards */
.card-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 1.5rem;
}

/* Holy Grail Layout */
.holy-grail {
    display: grid;
    grid-template-columns: 200px 1fr 200px;
    grid-template-rows: auto 1fr auto;
    grid-template-areas:
        "header  header  header"
        "sidebar content aside"
        "footer  footer  footer";
    min-height: 100vh;
}

/* 12-column layout */
.layout-12col {
    display: grid;
    grid-template-columns: repeat(12, 1fr);
    gap: 1.5rem;
}
.span-6 { grid-column: span 6; }
.span-4 { grid-column: span 4; }
.span-3 { grid-column: span 3; }

/* Centering */
.grid-center {
    display: grid;
    place-items: center;  /* Shorthand justify-items + align-items */
}
```

---

## Responsive Design

```css
/* ── MEDIA QUERIES ── */

/* Mobile First (recommended): start dari mobile, tambah kompleksitas */
/* Base style = mobile */
.container {
    padding: 1rem;
}

/* Tablet */
@media (min-width: 768px) {
    .container {
        padding: 2rem;
        max-width: 720px;
        margin: 0 auto;
    }
}

/* Desktop */
@media (min-width: 1024px) {
    .container {
        max-width: 960px;
    }
}

/* Large Desktop */
@media (min-width: 1280px) {
    .container {
        max-width: 1200px;
    }
}

/* ── BREAKPOINT STANDARDS ── */
/*
  sm:  640px   — Large phones
  md:  768px   — Tablets
  lg:  1024px  — Laptops
  xl:  1280px  — Desktops
  2xl: 1536px  — Large screens
*/

/* ── FEATURE QUERIES ── */
@media (hover: hover) {
    /* Hover only on devices that support it (not touch) */
    .button:hover { background: #333; }
}

@media (prefers-color-scheme: dark) {
    :root {
        --bg: #1a1a1a;
        --text: #f0f0f0;
    }
}

@media (prefers-reduced-motion: reduce) {
    *, *::before, *::after {
        animation-duration: 0.01ms !important;
        transition-duration: 0.01ms !important;
    }
}

@media (orientation: portrait) {
    /* Portrait mode */
}

@media print {
    .no-print { display: none; }
}

/* ── CONTAINER QUERIES (Modern) ── */
/* Style berdasarkan container width, bukan browser width */
.card-container {
    container-type: inline-size;
    container-name: card;
}

@container card (min-width: 400px) {
    .card {
        display: flex;
        gap: 1rem;
    }
    .card img {
        width: 40%;
    }
}

/* ── RESPONSIVE TYPOGRAPHY ── */
/* Clamp = min, preferred, max */
html {
    font-size: clamp(14px, 1vw + 10px, 18px);
}

h1 { font-size: clamp(1.8rem, 5vw, 3.5rem); }
h2 { font-size: clamp(1.4rem, 4vw, 2.5rem); }
h3 { font-size: clamp(1.2rem, 3vw, 1.8rem); }
```

---

## Transitions & Animations

```css
/* ── TRANSITIONS ── */
.button {
    background: #3b82f6;
    color: white;
    transition: background 0.3s ease;
}
.button:hover {
    background: #2563eb;
}

/* Multiple properties */
.card {
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}
.card:hover {
    transform: translateY(-4px);
    box-shadow: 0 10px 30px rgb(0 0 0 / 0.15);
}

/* Transition with delay */
.dropdown {
    transition: opacity 0.2s ease 0.1s, transform 0.3s ease;
}

/* ── KEYFRAME ANIMATIONS ── */
@keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
}

@keyframes slideUp {
    from {
        opacity: 0;
        transform: translateY(20px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@keyframes spin {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
}

@keyframes pulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.5; }
}

@keyframes bounce {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-10px); }
}

/* Animation shorthand: name duration timing-function delay iteration direction fill-mode */
.animated {
    animation: slideUp 0.5s ease-out forwards;
}

.loading {
    animation: spin 1s linear infinite;
}

.pulse {
    animation: pulse 2s ease-in-out infinite;
}

/* Stagger animations */
.stagger > *:nth-child(1) { animation-delay: 0.1s; }
.stagger > *:nth-child(2) { animation-delay: 0.2s; }
.stagger > *:nth-child(3) { animation-delay: 0.3s; }
.stagger > *:nth-child(4) { animation-delay: 0.4s; }
```

---

## Pseudo-classes & Pseudo-elements

```css
/* ── PSEUDO-CLASSES (state) ── */
a:link          { }  /* Link yang belum dikunjungi */
a:visited       { }  /* Link yang sudah dikunjungi */
a:hover         { }  /* Mouse over */
a:active        { }  /* Sedang diklik */
a:focus         { }  /* Keyboard focused */
a:focus-visible { }  /* Focus ring (keyboard saja, bukan click) */
a:focus-within  { }  /* Container yang punya focused element */

input:checked   { }  /* Checkbox/radio terpilih */
input:disabled  { }  /* Disabled input */
input:enabled   { }  /* Enabled input */
input:required  { }  /* Input yang required */
input:optional  { }  /* Input yang optional */
input:valid     { }  /* Valid input */
input:invalid   { }  /* Invalid input */
input:in-range  { }  /* Numeric in range */
input:read-only { }  /* Readonly */

/* Structural pseudo-classes */
li:first-child  { }
li:last-child   { }
li:nth-child(3) { }            /* Item ke-3 */
li:nth-child(odd)  { }         /* 1st, 3rd, 5th... */
li:nth-child(even) { }         /* 2nd, 4th, 6th... */
li:nth-child(3n)   { }         /* 3rd, 6th, 9th... */
li:nth-child(n+4)  { }         /* Dari item 4 ke atas */
li:nth-child(-n+3) { }         /* 3 item pertama */

li:first-of-type { }           /* First li di parent */
li:last-of-type  { }
li:only-child    { }           /* Single child */
li:empty         { }           /* No children */

/* ── PSEUDO-ELEMENTS ── */
.element::before {
    content: "→ ";             /* Required! */
    color: blue;
}

.element::after {
    content: "";
    display: block;
    width: 50px;
    height: 2px;
    background: currentColor;
}

::selection {
    background: #3b82f6;       /* Text selection color */
    color: white;
}

::placeholder {
    color: #999;               /* Input placeholder */
    font-style: italic;
}

input::file-selector-button {
    /* Style the file input button */
    background: #3b82f6;
    color: white;
    border: none;
    padding: 0.5rem 1rem;
    border-radius: 4px;
}

/* First letter/line */
p::first-letter {
    font-size: 2em;
    font-weight: bold;
    float: left;
    margin-right: 0.1em;
}

p::first-line {
    font-weight: bold;
}
```

---

## Custom Properties (CSS Variables)

```css
/* ── DEFINE VARIABLES ── */
:root {
    /* Colors */
    --color-primary: #3b82f6;
    --color-primary-dark: #2563eb;
    --color-secondary: #8b5cf6;
    --color-success: #22c55e;
    --color-warning: #f59e0b;
    --color-error: #ef4444;

    /* Neutral */
    --color-white: #ffffff;
    --color-gray-50: #f9fafb;
    --color-gray-100: #f3f4f6;
    --color-gray-200: #e5e7eb;
    --color-gray-300: #d1d5db;
    --color-gray-500: #6b7280;
    --color-gray-700: #374151;
    --color-gray-900: #111827;

    /* Typography */
    --font-sans: 'Inter', system-ui, sans-serif;
    --font-mono: 'JetBrains Mono', 'Fira Code', monospace;

    /* Spacing */
    --space-1: 0.25rem;   /* 4px */
    --space-2: 0.5rem;    /* 8px */
    --space-3: 0.75rem;   /* 12px */
    --space-4: 1rem;      /* 16px */
    --space-6: 1.5rem;    /* 24px */
    --space-8: 2rem;      /* 32px */
    --space-12: 3rem;     /* 48px */
    --space-16: 4rem;     /* 64px */

    /* Border radius */
    --radius-sm: 4px;
    --radius-md: 8px;
    --radius-lg: 12px;
    --radius-xl: 16px;
    --radius-full: 9999px;

    /* Shadows */
    --shadow-sm: 0 1px 2px rgb(0 0 0 / 0.05);
    --shadow-md: 0 4px 6px rgb(0 0 0 / 0.1);
    --shadow-lg: 0 10px 15px rgb(0 0 0 / 0.1);
    --shadow-xl: 0 20px 25px rgb(0 0 0 / 0.15);

    /* Transitions */
    --transition-fast: 150ms ease;
    --transition-base: 300ms ease;
    --transition-slow: 500ms ease;

    /* Z-index */
    --z-dropdown: 100;
    --z-sticky: 200;
    --z-overlay: 300;
    --z-modal: 400;
    --z-toast: 500;
}

/* ── DARK MODE ── */
@media (prefers-color-scheme: dark) {
    :root {
        --color-bg: var(--color-gray-900);
        --color-text: var(--color-gray-100);
        --color-surface: var(--color-gray-700);
    }
}

/* Atau manual toggle */
[data-theme="dark"] {
    --color-bg: var(--color-gray-900);
    --color-text: var(--color-gray-100);
    --color-surface: var(--color-gray-700);
}

/* ── USE VARIABLES ── */
.button {
    background: var(--color-primary);
    color: var(--color-white);
    padding: var(--space-2) var(--space-4);
    border-radius: var(--radius-md);
    transition: background var(--transition-fast);
}
.button:hover {
    background: var(--color-primary-dark);
}

/* ── FALLBACK ── */
.element {
    color: var(--custom-color, #3b82f6);  /* Fallback ke #3b82f6 kalau --custom-color tidak ada */
}
```

---

## Modern CSS

```css
/* ── :has() — Parent Selector ── */
/* Style parent berdasarkan child */
.card:has(img) {
    /* Card yang punya image */
    display: grid;
    grid-template-columns: 200px 1fr;
}

.form-group:has(input:invalid) {
    /* Form group yang punya invalid input */
    border-color: var(--color-error);
}

/* ── NESTING (Native CSS Nesting) ── */
.card {
    padding: 1rem;
    border: 1px solid #eee;

    & .title {
        font-size: 1.2rem;
        font-weight: 600;
    }

    & .body {
        color: #666;
    }

    &:hover {
        box-shadow: 0 4px 12px rgb(0 0 0 / 0.1);
    }

    &.featured {
        border-color: var(--color-primary);
    }
}

/* ── SUBGRID ── */
.grid-parent {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
}
.grid-child {
    display: grid;
    grid-column: span 3;
    grid-template-columns: subgrid;  /* Inherit parent's columns */
}

/* ── LAYER (@layer) ── */
@layer reset, base, components, utilities;

@layer base {
    body { font-family: system-ui; }
}

@layer components {
    .button { padding: 0.5rem 1rem; }
}

@layer utilities {
    .text-center { text-align: center; }
}

/* ── CONTAINER QUERIES ── */
.card-wrapper {
    container-type: inline-size;
}

@container (min-width: 400px) {
    .card {
        flex-direction: row;
    }
}

/* ── SCROLL-DRIVEN ANIMATIONS ── */
@keyframes fade-in {
    from { opacity: 0; }
    to { opacity: 1; }
}

.animate-on-scroll {
    animation: fade-in linear;
    animation-timeline: view();
    animation-range: entry 0% entry 100%;
}

/* ── COLOR SCHEME ── */
/* Support light + dark mode sekaligus */
:root {
    color-scheme: light dark;
}

/* ── ACCENT COLOR ── */
/* Style checkbox, radio, range, progress */
:root {
    accent-color: #3b82f6;
}

/* ── ASPECT RATIO ── */
.video-container {
    aspect-ratio: 16 / 9;
    width: 100%;
}

/* ── CONTENT VISIBILITY ── */
/* Performance: skip rendering off-screen content */
.section {
    content-visibility: auto;
    contain-intrinsic-size: 0 500px;
}
```

---

## Utility Frameworks (Tailwind)

```css
/* ── TAILWIND CSS ── */
/* Utility-first CSS framework */

/* Install */
/* npm install -D tailwindcss @tailwindcss/vite */

/* tailwind.config.js */
/** @type {import('tailwindcss').Config} */
export default {
    content: ['./index.html', './src/**/*.{js,ts,jsx,tsx}'],
    theme: {
        extend: {
            colors: {
                brand: {
                    50: '#eff6ff',
                    500: '#3b82f6',
                    900: '#1e3a5f',
                },
            },
            fontFamily: {
                sans: ['Inter', 'system-ui', 'sans-serif'],
            },
        },
    },
    plugins: [],
};
```

```html
<!-- Tailwind utility classes -->
<div class="max-w-4xl mx-auto px-4 py-8">
    <h1 class="text-3xl font-bold text-gray-900 dark:text-white mb-4">
        Judul Halaman
    </h1>
    <p class="text-gray-600 dark:text-gray-300 leading-relaxed">
        Konten halaman...
    </p>
    <button class="mt-4 px-6 py-2 bg-blue-500 hover:bg-blue-600 text-white rounded-lg transition-colors">
        Klik Saya
    </button>
</div>

<!-- Responsive -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
    <div class="p-6 bg-white dark:bg-gray-800 rounded-xl shadow-md hover:shadow-lg transition-shadow">
        <h3 class="text-lg font-semibold mb-2">Card Title</h3>
        <p class="text-gray-500">Card content...</p>
    </div>
</div>
```

---

## Best Practices

```
┌──────────────────────────────────────────────────────────────┐
│                  CSS BEST PRACTICES                           │
│                                                               │
│  1. Mobile First                                              │
│     Style mobile dulu, tambah kompleksitas via min-width      │
│                                                               │
│  2. Use CSS Custom Properties                                 │
│     Variabel untuk colors, spacing, fonts — konsisten         │
│                                                               │
│  3. BEM Naming Convention                                     │
│     .block__element--modifier                                 │
│     .card__title--featured                                    │
│                                                               │
│  4. Avoid !important                                          │
│     Kalau butuh !important, specificity-nya salah              │
│                                                               │
│  5. Use Flexbox / Grid, bukan float                           │
│     Float hanya untuk text wrapping (seperti di koran)        │
│                                                               │
│  6. Minimize repaints/reflows                                 │
│     Animate transform/opacity, bukan width/height/top/left    │
│                                                               │
│  7. Use will-change untuk heavy animations                    │
│     .animated { will-change: transform, opacity; }            │
│                                                               │
│  8. Contain untuk isolate                                     │
│     .component { contain: layout style paint; }               │
│                                                               │
│  9. Logical properties untuk RTL support                      │
│     margin-inline-start (bukan margin-left)                   │
│     padding-block-end (bukan padding-bottom)                  │
│                                                               │
│  10. Test di real devices                                     │
│      DevTools responsive mode ≠ real device behavior          │
└──────────────────────────────────────────────────────────────┘
```

---

## Referensi

- **MDN Web Docs (CSS):** https://developer.mozilla.org/en-US/docs/Web/CSS
- **CSS Tricks:** https://css-tricks.com
- **Flexbox Froggy:** https://flexboxfroggy.com — Learn Flexbox
- **Grid Garden:** https://cssgridgarden.com — Learn Grid
- **Can I Use:** https://caniuse.com
- **Tailwind CSS:** https://tailwindcss.com/docs

---

*Dibuat: 2026-06-16 | Updated: 2026-06-16*

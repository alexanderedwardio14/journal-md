# Tailwind CSS — Utility-First Framework

> Dokumentasi lengkap Tailwind CSS: konsep, utility classes, layout, responsive, dan praktik terbaik.

## Daftar Isi

- [Apa itu Tailwind CSS?](#apa-itu-tailwind-css)
- [Filosofi](#filosofi)
- [Instalasi](#instalasi)
- [Konfigurasi](#konfigurasi)
- [Utility Classes](#utility-classes)
  - [Layout](#layout)
  - [Flexbox & Grid](#flexbox--grid)
  - [Spacing](#spacing)
  - [Sizing](#sizing)
  - [Typography](#typography)
  - [Colors & Background](#colors--background)
  - [Borders & Effects](#borders--effects)
  - [Filters](#filters)
  - [Transitions & Animation](#transitions--animation)
  - [Transforms](#transforms)
  - [Interactivity & State](#interactivity--state)
- [Responsive Design](#responsive-design)
- [Dark Mode](#dark-mode)
- [Components & Reusability](#components--reusability)
- [Plugins](#plugins)
- [Best Practices](#best-practices)
- [Cheat Sheet](#cheat-sheet)
- [Referensi](#referensi)

---

## Apa itu Tailwind CSS?

**Tailwind CSS** adalah **utility-first CSS framework** yang memberikan low-level utility classes langsung di HTML. Bukan framework yang kasih pre-built components (seperti Bootstrap) — Tailwind kasih "building blocks" untuk desain custom tanpa tulis CSS manual.

```html
<!-- Tailwind: utility classes di HTML -->
<div class="max-w-md mx-auto bg-white rounded-xl shadow-md overflow-hidden p-6">
    <h1 class="text-2xl font-bold text-gray-900 mb-2">Card Title</h1>
    <p class="text-gray-600">Card content goes here.</p>
    <button class="mt-4 px-4 py-2 bg-blue-500 hover:bg-blue-600 text-white rounded-lg">
        Click Me
    </button>
</div>
```

### vs Bootstrap / Component Libraries

| Aspek | Tailwind CSS | Bootstrap |
|---|---|---|
| **Approach** | Utility-first | Component-based |
| **Customization** | Highly customizable | Override needed |
| **Bundle size** | Small (purge unused) | Larger (~25KB min) |
| **Design system** | You define it | Their design system |
| **Learning curve** | Medium (learn classes) | Low (pre-built) |
| **File size** | ~10KB (after purge) | ~25KB+ |
| **Not opinionated** | ✅ Yes | ❌ No |

---

## Filososi

```
COMPOSE, JANGAN OVERRIDE

Bootstrap: "Pre-built card component, customize nanti"
Tailwind:  "Build card dari utilities: bg-white rounded-lg shadow p-6"

✅ Utility classes = reusable + consistent
❌ Custom CSS = harder to maintain
```

---

## Instalasi

### Vite + Tailwind (Recommended 2025)

```bash
# Buat project Vite
npm create vite@latest my-app -- --template react

cd my-app

# Install Tailwind CSS v4
npm install tailwindcss @tailwindcss/vite

# JANGAN pakai tailwindcss init (v4 tidak perlu!)
```

```js
// vite.config.js
import { defineConfig } from 'vite'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
    plugins: [tailwindcss()],
})
```

```css
/* src/style.css — That's it! */
@import "tailwindcss";
```

```js
// main.jsx
import './style.css'
```

### Next.js

```bash
npx create-next-app@latest my-app
# Pilih tailwind saat setup

# Atau tambah manual:
npm install tailwindcss @tailwindcss/postcss postcss
```

```js
// postcss.config.mjs
export default {
    plugins: {
        "@tailwindcss/postcss": {},
    },
}
```

```css
/* app/globals.css */
@import "tailwindcss";
```

### Tanpa Build Tools (CDN)

```html
<!-- Untuk prototyping saja — JANGAN untuk production -->
<script src="https://cdn.tailwindcss.com"></script>
```

### CLI Standalone

```bash
npm install -D tailwindcss @tailwindcss/cli

# Build
npx tailwindcss -i ./src/input.css -o ./dist/output.css --watch
```

---

## Konfigurasi

### Tailwind v4 (2025)

```css
/* style.css */
@import "tailwindcss";

/* Custom theme dengan CSS custom properties */
@theme {
    /* Colors */
    --color-brand-50: #eff6ff;
    --color-brand-100: #dbeafe;
    --color-brand-500: #3b82f6;
    --color-brand-600: #2563eb;
    --color-brand-900: #1e3a5f;

    /* Fonts */
    --font-display: "Inter", system-ui, sans-serif;
    --font-mono: "JetBrains Mono", monospace;

    /* Spacing */
    --spacing-18: 4.5rem;
    --spacing-88: 22rem;

    /* Breakpoints */
    --breakpoint-3xl: 1920px;

    /* Animation */
    --animate-fade-in: fade-in 0.5s ease-out;
    --animate-slide-up: slide-up 0.3s ease-out;

    /* Keyframes */
    @keyframes fade-in {
        from { opacity: 0; }
        to { opacity: 1; }
    }

    @keyframes slide-up {
        from { opacity: 0; transform: translateY(10px); }
        to { opacity: 1; transform: translateY(0); }
    }

    /* Box shadow */
    --shadow-glow: 0 0 15px rgb(59 130 246 / 0.5);
}
```

### Arbitrary Values

```html
<!-- Pakai arbitrary values kalau tidak ada preset -->
<div class="top-[117px]">
<div class="bg-[#1da1f2]">
<div class="text-[22px]">
<div class="grid-cols-[200px_1fr_200px]">
<div class="w-[calc(100%-2rem)]">
```

---

## Utility Classes

### Layout

```html
<!-- Display -->
<div class="block">...</div>
<div class="inline">...</div>
<div class="inline-block">...</div>
<div class="flex">...</div>
<div class="grid">...</div>
<div class="hidden">...</div>

<!-- Position -->
<div class="static">...</div>
<div class="relative">...</div>
<div class="absolute top-0 right-0">...</div>
<div class="fixed bottom-0 left-0">...</div>
<div class="sticky top-0">...</div>

<!-- Overflow -->
<div class="overflow-auto">...</div>
<div class="overflow-hidden">...</div>
<div class="overflow-x-auto">...</div>

<!-- Z-index -->
<div class="z-0">...</div>
<div class="z-10">...</div>
<div class="z-50">...</div>
<div class="z-auto">...</div>

<!-- Visibility -->
<div class="visible">...</div>
<div class="invisible">...</div>
<div class="collapse">...</div>

<!-- Isolation -->
<div class="isolate">...</div>
```

### Flexbox & Grid

```html
<!-- ── FLEXBOX ── -->
<div class="flex flex-row flex-wrap items-center justify-between gap-4">
    <div class="flex-1">Item 1</div>
    <div class="flex-1">Item 2</div>
    <div class="flex-shrink-0">Fixed</div>
</div>

<!-- Flex direction -->
<div class="flex flex-row">...</div>
<div class="flex flex-col">...</div>
<div class="flex flex-wrap">...</div>
<div class="flex flex-nowrap">...</div>

<!-- Justify (main axis) -->
<div class="flex justify-start">...</div>
<div class="flex justify-center">...</div>
<div class="flex justify-end">...</div>
<div class="flex justify-between">...</div>
<div class="flex justify-around">...</div>
<div class="flex justify-evenly">...</div>

<!-- Align (cross axis) -->
<div class="flex items-start">...</div>
<div class="flex items-center">...</div>
<div class="flex items-end">...</div>
<div class="flex items-stretch">...</div>
<div class="flex items-baseline">...</div>

<!-- Grow / Shrink -->
<div class="flex-1">...</div>         <!-- flex: 1 1 0% -->
<div class="flex-auto">...</div>       <!-- flex: 1 1 auto -->
<div class="flex-initial">...</div>    <!-- flex: 0 1 auto -->
<div class="flex-none">...</div>       <!-- flex: none -->

<!-- ── GRID ── -->
<div class="grid grid-cols-3 gap-4">
    <div>Col 1</div>
    <div>Col 2</div>
    <div>Col 3</div>
</div>

<!-- Grid columns -->
<div class="grid grid-cols-1">...</div>
<div class="grid grid-cols-2">...</div>
<div class="grid grid-cols-3">...</div>
<div class="grid grid-cols-4">...</div>
<div class="grid grid-cols-12">...</div>

<!-- Auto responsive -->
<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">

<!-- Grid span -->
<div class="col-span-2">...</div>
<div class="col-span-3">...</div>
<div class="col-span-12">...</div>
<div class="col-start-2 col-end-4">...</div>

<!-- Grid rows -->
<div class="grid grid-rows-3 grid-flow-col">...</div>

<!-- Gap -->
<div class="gap-4">...</div>
<div class="gap-x-4 gap-y-6">...</div>
<div class="gap-4">...</div>

<!-- Place items (center everything) -->
<div class="grid place-items-center h-64">
    <div>Centered content</div>
</div>

<!-- Subgrid -->
<div class="grid grid-cols-3">
    <div class="grid col-span-3 grid-cols-subgrid">
        <div>sub 1</div>
        <div>sub 2</div>
        <div>sub 3</div>
    </div>
</div>
```

### Spacing

```html
<!-- Scale: 0, 0.5, 1, 1.5, 2, 3, 4, 5, 6, 8, 10, 12, 16, 20, 24, 32, 40, 48, 56, 64, 72, 80, 96 -->
<!-- Default: 1 unit = 0.25rem = 4px -->

<!-- Padding -->
<div class="p-4">...</div>              <!-- All: 1rem -->
<div class="px-4">...</div>             <!-- Horizontal: 1rem -->
<div class="py-4">...</div>             <!-- Vertical: 1rem -->
<div class="pt-4">...</div>             <!-- Top: 1rem -->
<div class="pr-4">...</div>             <!-- Right: 1rem -->
<div class="pb-4">...</div>             <!-- Bottom: 1rem -->
<div class="pl-4">...</div>             <!-- Left: 1rem -->

<!-- Margin -->
<div class="m-4">...</div>
<div class="mx-auto">...</div>          <!-- Center horizontal -->
<div class="-mt-4">...</div>            <!-- Negative margin -->
<div class="m-auto">...</div>

<!-- Space between children -->
<div class="space-y-4">...</div>        <!-- Vertical gap -->
<div class="space-x-4">...</div>        <!-- Horizontal gap -->
<div class="space-y-reverse space-y-4">...</div>
```

### Sizing

```html
<!-- Width -->
<div class="w-4">...</div>              <!-- 1rem -->
<div class="w-1/2">...</div>           <!-- 50% -->
<div class="w-full">...</div>          <!-- 100% -->
<div class="w-screen">...</div>        <!-- 100vw -->
<div class="w-auto">...</div>          <!-- auto -->
<div class="w-fit">...</div>           <!-- fit-content -->
<div class="w-max">...</div>           <!-- max-content -->
<div class="w-min">...</div>           <!-- min-content -->
<div class="min-w-0">...</div>
<div class="min-w-full">...</div>
<div class="max-w-md">...</div>        <!-- Max width: 28rem -->
<div class="max-w-lg">...</div>        <!-- 32rem -->
<div class="max-w-xl">...</div>        <!-- 36rem -->
<div class="max-w-2xl">...</div>       <!-- 42rem -->
<div class="max-w-4xl">...</div>       <!-- 56rem -->
<div class="max-w-6xl">...</div>       <!-- 72rem -->
<div class="max-w-7xl">...</div>       <!-- 80rem -->
<div class="max-w-screen-xl">...</div> <!-- 1280px -->
<div class="max-w-full">...</div>

<!-- Height -->
<div class="h-4">...</div>
<div class="h-1/2">...</div>
<div class="h-full">...</div>
<div class="h-screen">...</div>        <!-- 100vh -->
<div class="h-dvh">...</div>           <!-- Dynamic viewport height (mobile) -->
<div class="min-h-screen">...</div>
<div class="max-h-64">...</div>

<!-- Size (width + height) -->
<div class="size-4">...</div>          <!-- w-4 h-4 -->
<div class="size-full">...</div>       <!-- w-full h-full -->
```

### Typography

```html
<!-- Font Family -->
<p class="font-sans">...</p>           <!-- system-ui -->
<p class="font-serif">...</p>          <!-- Georgia, serif -->
<p class="font-mono">...</p>           <!-- monospace -->

<!-- Font Size -->
<p class="text-xs">...</p>             <!-- 0.75rem -->
<p class="text-sm">...</p>             <!-- 0.875rem -->
<p class="text-base">...</p>           <!-- 1rem -->
<p class="text-lg">...</p>             <!-- 1.125rem -->
<p class="text-xl">...</p>             <!-- 1.25rem -->
<p class="text-2xl">...</p>            <!-- 1.5rem -->
<p class="text-3xl">...</p>            <!-- 1.875rem -->
<p class="text-4xl">...</p>            <!-- 2.25rem -->
<p class="text-5xl">...</p>            <!-- 3rem -->
<p class="text-6xl">...</p>            <!-- 3.75rem -->
<p class="text-7xl">...</p>            <!-- 4.5rem -->
<p class="text-8xl">...</p>            <!-- 6rem -->

<!-- Font Weight -->
<p class="font-thin">...</p>           <!-- 100 -->
<p class="font-light">...</p>          <!-- 300 -->
<p class="font-normal">...</p>         <!-- 400 -->
<p class="font-medium">...</p>         <!-- 500 -->
<p class="font-semibold">...</p>       <!-- 600 -->
<p class="font-bold">...</p>           <!-- 700 -->

<!-- Text Alignment -->
<p class="text-left">...</p>
<p class="text-center">...</p>
<p class="text-right">...</p>
<p class="text-justify">...</p>

<!-- Text Color -->
<p class="text-gray-900">...</p>
<p class="text-blue-500">...</p>
<p class="text-brand-600">...</p>
<p class="text-transparent">...</p>
<p class="text-current">...</p>        <!-- currentColor -->

<!-- Text Decoration -->
<p class="underline">...</p>
<p class="line-through">...</p>
<p class="no-underline">...</p>
<p class="underline decoration-wavy">...</p>
<p class="underline decoration-2">...</p>
<p class="underline underline-offset-4">...</p>

<!-- Line Height -->
<p class="leading-none">...</p>        <!-- 1 -->
<p class="leading-tight">...</p>        <!-- 1.25 -->
<p class="leading-snug">...</p>        <!-- 1.375 -->
<p class="leading-normal">...</p>       <!-- 1.5 -->
<p class="leading-relaxed">...</p>      <!-- 1.625 -->
<p class="leading-loose">...</p>        <!-- 2 -->

<!-- Letter Spacing -->
<p class="tracking-tighter">...</p>    <!-- -0.05em -->
<p class="tracking-tight">...</p>       <!-- -0.025em -->
<p class="tracking-normal">...</p>      <!-- 0 -->
<p class="tracking-wide">...</p>        <!-- 0.025em -->
<p class="tracking-wider">...</p>       <!-- 0.05em -->
<p class="tracking-widest">...</p>      <!-- 0.1em -->

<!-- Text Transform -->
<p class="uppercase">...</p>
<p class="lowercase">...</p>
<p class="capitalize">...</p>
<p class="normal-case">...</p>

<!-- Text Overflow -->
<p class="truncate">...</p>            <!-- ellipsis -->
<p class="text-ellipsis">...</p>       <!-- ellipsis -->
<p class="text-clip">...</p>           <!-- clip -->

<!-- Whitespace -->
<p class="whitespace-normal">...</p>
<p class="whitespace-nowrap">...</p>
<p class="whitespace-pre">...</p>
<p class="whitespace-pre-wrap">...</p>

<!-- Word Break -->
<p class="break-normal">...</p>
<p class="break-words">...</p>
<p class="break-all">...</p>

<!-- Line Clamp (truncate multi-line) -->
<p class="line-clamp-2">...</p>   <!-- Max 2 lines -->
<p class="line-clamp-3">...</p>   <!-- Max 3 lines -->
```

### Colors & Background

```html
<!-- ── TEXT COLORS ── -->
<!-- Pattern: text-{color}-{shade} -->
<p class="text-slate-50">...</p>
<p class="text-slate-100">...</p>
<p class="text-slate-200">...</p>
<p class="text-slate-500">...</p>
<p class="text-slate-700">...</p>
<p class="text-slate-900">...</p>

<!-- Semua color palettes: slate, gray, zinc, neutral, stone, red, orange, amber,
     yellow, lime, green, emerald, teal, cyan, sky, blue, indigo, violet,
     purple, fuchsia, pink, rose -->
<!-- Shades: 50, 100, 200, 300, 400, 500, 600, 700, 800, 900, 950 -->

<!-- With opacity: text-blue-500/50 -->
<p class="text-blue-500/75">...</p>     <!-- 75% opacity -->
<p class="text-black/50">...</p>
<p class="text-white/80">...</p>

<!-- Arbitrary colors -->
<p class="text-[#1da1f2]">...</p>
<p class="text-[rgb(59,130,246)]">...</p>
<p class="text-[oklch(62%_0.15_30)]">...</p>

<!-- ── BACKGROUND COLORS ── -->
<div class="bg-blue-500">...</div>
<div class="bg-blue-500/50">...</div>   <!-- 50% opacity -->
<div class="bg-transparent">...</div>
<div class="bg-gradient-to-r from-blue-500 to-purple-500">...</div>
<div class="bg-gradient-to-br from-cyan-400 via-blue-500 to-purple-600">...</div>
<div class="bg-[url('/hero.jpg')] bg-cover bg-center">...</div>

<!-- Gradient directions: to-t, to-tr, to-r, to-br, to-b, to-bl, to-l, to-tl -->

<!-- Gradient color stops -->
<div class="bg-gradient-to-r from-white via-gray-200 to-white">...</div>

<!-- ── BORDER COLORS ── -->
<div class="border border-gray-300">...</div>
<div class="border-2 border-blue-500/50">...</div>
<div class="border-t border-gray-200">...</div>    <!-- Top only -->
<div class="border-x border-gray-200">...</div>    <!-- Left + right -->
```

### Borders & Effects

```html
<!-- Border Width -->
<div class="border">...</div>              <!-- 1px all -->
<div class="border-2">...</div>            <!-- 2px all -->
<div class="border-4">...</div>            <!-- 4px all -->
<div class="border-t-2">...</div>          <!-- 2px top -->
<div class="border-x-2">...</div>          <!-- 2px left + right -->

<!-- Border Radius -->
<div class="rounded">...</div>             <!-- 0.25rem -->
<div class="rounded-md">...</div>           <!-- 0.375rem -->
<div class="rounded-lg">...</div>           <!-- 0.5rem -->
<div class="rounded-xl">...</div>           <!-- 0.75rem -->
<div class="rounded-2xl">...</div>          <!-- 1rem -->
<div class="rounded-3xl">...</div>          <!-- 1.5rem -->
<div class="rounded-full">...</p>           <!-- 9999px (circle) -->
<div class="rounded-t-lg">...</div>         <!-- Top only -->
<div class="rounded-br-xl">...</div>        <!-- Bottom-right only -->

<!-- Border Style -->
<div class="border-solid">...</div>
<div class="border-dashed">...</div>
<div class="border-dotted">...</div>
<div class="border-double">...</div>
<div class="border-none">...</div>

<!-- Divide (border between children) -->
<div class="divide-y divide-gray-200">
    <div class="py-4">Item 1</div>    <!-- Bottom border -->
    <div class="py-4">Item 2</div>    <!-- Bottom border -->
    <div class="py-4">Item 3</div>    <!-- Bottom border -->
</div>

<!-- Outline -->
<div class="outline outline-2 outline-blue-500 outline-offset-2">...</div>
<div class="ring-2 ring-blue-500 ring-offset-2">...</div>  <!-- Box-shadow ring -->

<!-- Box Shadow -->
<div class="shadow-sm">...</div>
<div class="shadow">...</div>
<div class="shadow-md">...</div>
<div class="shadow-lg">...</div>
<div class="shadow-xl">...</div>
<div class="shadow-2xl">...</div>
<div class="shadow-inner">...</div>
<div class="shadow-none">...</div>
<div class="shadow-[0_0_15px_rgb(59,130,246,0.5)]">...</div>  <!-- Custom shadow -->
```

### Filters

```html
<!-- Blur -->
<div class="blur-sm">...</div>
<div class="blur">...</div>
<div class="blur-md">...</div>
<div class="blur-lg">...</div>
<div class="blur-xl">...</div>
<div class="blur-2xl">...</div>
<div class="blur-3xl">...</div>

<!-- Brightness -->
<div class="brightness-50">...</div>      <!-- 50% -->
<div class="brightness-100">...</div>     <!-- 100% (default) -->
<div class="brightness-125">...</div>     <!-- 125% -->
<div class="brightness-200">...</div>     <!-- 200% -->

<!-- Contrast -->
<div class="contrast-50">...</div>
<div class="contrast-100">...</div>
<div class="contrast-125">...</div>

<!-- Grayscale -->
<div class="grayscale">...</div>          <!-- 100% -->
<div class="grayscale-0">...</div>        <!-- 0% -->

<!-- Opacity -->
<div class="opacity-0">...</div>          <!-- Invisible -->
<div class="opacity-50">...</div>         <!-- 50% -->
<div class="opacity-100">...</div>        <!-- 100% -->

<!-- Backdrop Filter (glassmorphism) -->
<div class="backdrop-blur-sm bg-white/30">
    Glass effect
</div>
```

### Transitions & Animation

```html
<!-- Transition -->
<div class="transition-all duration-300 ease-in-out">...</div>
<div class="transition-colors duration-200">...</div>
<div class="transition-transform duration-500 ease-out">...</div>
<div class="transition-opacity duration-150">...</div>

<!-- Duration -->
<div class="duration-75">...</div>         <!-- 75ms -->
<div class="duration-150">...</div>        <!-- 150ms -->
<div class="duration-300">...</div>        <!-- 300ms -->
<div class="duration-500">...</div>        <!-- 500ms -->
<div class="duration-700">...</div>        <!-- 700ms -->
<div class="duration-1000">...</div>       <!-- 1s -->

<!-- Easing -->
<div class="ease-linear">...</div>
<div class="ease-in">...</div>            <!-- cubic-bezier(0.4,0,1,1) -->
<div class="ease-out">...</div>           <!-- cubic-bezier(0,0,0.2,1) -->
<div class="ease-in-out">...</div>        <!-- cubic-bezier(0.4,0,0.2,1) -->

<!-- Animation -->
<div class="animate-spin">...</div>
<div class="animate-ping">...</div>
<div class="animate-pulse">...</div>
<div class="animate-bounce">...</div>
<div class="animate-fade-in">...</div>     <!-- Custom -->
<div class="animate-slide-up">...</div>   <!-- Custom -->
```

### Transforms

```html
<!-- Scale -->
<div class="scale-100">...</div>
<div class="scale-110">...</div>
<div class="scale-125">...</div>
<div class="scale-x-110">...</div>
<div class="scale-y-110">...</div>

<!-- Rotate -->
<div class="rotate-0">...</div>
<div class="rotate-45">...</div>
<div class="rotate-90">...</div>
<div class="rotate-180">...</div>

<!-- Translate -->
<div class="translate-x-4">...</div>
<div class="translate-y-4">...</div>
<div class="-translate-y-4">...</div>

<!-- Skew -->
<div class="skew-x-3">...</div>
<div class="skew-y-3">...</div>

<!-- Transform origin -->
<div class="origin-center">...</div>
<div class="origin-top">...</div>
<div class="origin-top-right">...</div>
<div class="origin-bottom-left">...</div>

<!-- Combined -->
<div class="hover:scale-105 hover:-translate-y-1 hover:shadow-xl transition-all duration-300">
    Hover card
</div>
```

### Interactivity & State

```html
<!-- Hover -->
<button class="bg-blue-500 hover:bg-blue-600">...</button>

<!-- Focus -->
<input class="focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent">

<!-- Active (pressed) -->
<button class="bg-blue-500 active:bg-blue-700 active:scale-95">...</button>

<!-- Group hover -->
<div class="group">
    <img class="group-hover:scale-110 transition-transform">
    <h3 class="group-hover:text-blue-500">Title</h3>
</div>

<!-- Peer state -->
<input type="checkbox" class="peer" id="toggle">
<label class="peer-checked:text-green-500" for="toggle">Label</label>

<!-- Disabled -->
<button class="disabled:opacity-50 disabled:cursor-not-allowed" disabled>

<!-- Checked -->
<input type="checkbox" class="checked:bg-blue-500 checked:border-blue-500">

<!-- First / Last / Odd / Even -->
<li class="first:pt-0">...</li>
<li class="last:pb-0">...</li>
<li class="odd:bg-gray-50 even:bg-white">...</li>

<!-- Sticky header with group -->
<div class="group/header">
    <header class="group-has-[.scrolled]/header:shadow-md">

<!-- Cursor -->
<div class="cursor-pointer">...</div>
<div class="cursor-not-allowed">...</div>
<div class="cursor-wait">...</div>
<div class="cursor-grab active:cursor-grabbing">...</div>

<!-- Select -->
<div class="select-none">...</div>
<div class="select-all">...</div>
<div class="select-text">...</div>
```

---

## Responsive Design

```html
<!-- Mobile First — min-width breakpoints -->
<!-- sm: 640px | md: 768px | lg: 1024px | xl: 1280px | 2xl: 1536px -->

<!-- Responsive text -->
<h1 class="text-2xl md:text-4xl lg:text-5xl">
    Responsive Heading
</h1>

<!-- Responsive grid -->
<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-4">
    <div>Card</div>
    <div>Card</div>
    <div>Card</div>
    <div>Card</div>
</div>

<!-- Responsive flex -->
<div class="flex flex-col md:flex-row gap-4">
    <div class="md:w-1/3">Sidebar</div>
    <div class="md:w-2/3">Content</div>
</div>

<!-- Responsive padding -->
<div class="p-4 md:p-6 lg:p-8">

<!-- Show/hide per breakpoint -->
<div class="block md:hidden">Mobile only</div>
<div class="hidden md:block lg:hidden">Tablet only</div>
<div class="hidden lg:block">Desktop only</div>

<!-- Max-width container -->
<div class="container mx-auto px-4 sm:px-6 lg:px-8">

<!-- Arbitrary breakpoint -->
<div class="min-[800px]:flex">
<div class="max-[799px]:hidden">
```

---

## Dark Mode

```html
<!-- Strategy: media (system preference) -->
<html class="">  <!-- Tailwind pakai prefers-color-scheme otomatis -->

<!-- Strategy: class (manual toggle) -->
<html class="dark">  <!-- Add 'dark' class untuk enable dark mode -->

<!-- Usage -->
<div class="bg-white dark:bg-gray-900 text-gray-900 dark:text-white">
    <p class="text-gray-600 dark:text-gray-300">Content</p>
    <button class="bg-blue-500 dark:bg-blue-600 text-white">
        Button
    </button>
</div>

<div class="bg-gray-100 dark:bg-gray-800 border border-gray-200 dark:border-gray-700">
    Card
</div>

<!-- Example: Complete dark mode card -->
<article class="bg-white dark:bg-gray-900 rounded-xl shadow-lg dark:shadow-gray-900/50 p-6 border border-gray-100 dark:border-gray-800">
    <h2 class="text-xl font-bold text-gray-900 dark:text-white mb-2">
        Card Title
    </h2>
    <p class="text-gray-600 dark:text-gray-400 mb-4">
        Card description with proper dark mode contrast.
    </p>
    <button class="px-4 py-2 bg-blue-500 hover:bg-blue-600 dark:bg-blue-600 dark:hover:bg-blue-700 text-white rounded-lg transition-colors">
        Action
    </button>
</article>
```

```css
/* Enable dark mode via class */
@import "tailwindcss";

@custom-variant dark (&:where(.dark, .dark *));
```

---

## Components & Reusability

### Approach 1: @apply (Use sparingly)

```css
@layer components {
    .btn {
        @apply px-4 py-2 rounded-lg font-medium transition-colors duration-200;
    }
    .btn-primary {
        @apply bg-blue-500 hover:bg-blue-600 text-white;
    }
    .btn-secondary {
        @apply bg-gray-200 hover:bg-gray-300 text-gray-900 dark:bg-gray-700 dark:hover:bg-gray-600 dark:text-white;
    }
    .card {
        @apply bg-white dark:bg-gray-900 rounded-xl shadow-lg p-6 border border-gray-100 dark:border-gray-800;
    }
    .input {
        @apply w-full px-4 py-2 rounded-lg border border-gray-300 dark:border-gray-600 bg-white dark:bg-gray-800 text-gray-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-blue-500;
    }
    .label {
        @apply block text-sm font-medium text-gray-700 dark:text-gray-300 mb-1;
    }
}
```

### Approach 2: Template Components (Recommended)

```html
<!-- components/card.html -->
<article class="bg-white dark:bg-gray-900 rounded-xl shadow-lg p-6 border border-gray-100 dark:border-gray-800">
    <h2 class="text-xl font-bold text-gray-900 dark:text-white mb-2">
        {{ title }}
    </h2>
    <p class="text-gray-600 dark:text-gray-400 mb-4">{{ description }}</p>
    <button class="px-4 py-2 bg-blue-500 hover:bg-blue-600 text-white rounded-lg transition-colors">
        {{ buttonText }}
    </button>
</article>
```

### Approach 3: JSX/TSX Components (React/Next.js)

```jsx
// components/Button.jsx
function Button({ variant = "primary", children, ...props }) {
    const base = "px-4 py-2 rounded-lg font-medium transition-colors duration-200 disabled:opacity-50 disabled:cursor-not-allowed";
    const variants = {
        primary: "bg-blue-500 hover:bg-blue-600 text-white",
        secondary: "bg-gray-200 hover:bg-gray-300 text-gray-900 dark:bg-gray-700 dark:hover:bg-gray-600 dark:text-white",
        danger: "bg-red-500 hover:bg-red-600 text-white",
        ghost: "hover:bg-gray-100 dark:hover:bg-gray-800 text-gray-900 dark:text-white",
    };
    return (
        <button className={`${base} ${variants[variant]}`} {...props}>
            {children}
        </button>
    );
}

// Usage
<Button variant="primary">Save</Button>
<Button variant="secondary">Cancel</Button>
<Button variant="danger" disabled>Delete</Button>

// components/Card.jsx
function Card({ title, children, className = "", ...props }) {
    return (
        <article className={`bg-white dark:bg-gray-900 rounded-xl shadow-lg p-6 border border-gray-100 dark:border-gray-800 ${className}`} {...props}>
            {title && (
                <h2 className="text-xl font-bold text-gray-900 dark:text-white mb-4">
                    {title}
                </h2>
            )}
            {children}
        </article>
    );
}
```

---

## Plugins

```bash
# Official plugins
npm install @tailwindcss/forms
npm install @tailwindcss/typography
npm install @tailwindcss/container-queries
```

```css
/* style.css */
@import "tailwindcss";
@plugin "@tailwindcss/forms";
@plugin "@tailwindcss/typography";
@plugin "@tailwindcss/container-queries";
```

```html
<!-- Typography plugin — auto-style HTML content -->
<article class="prose prose-lg dark:prose-invert">
    <h1>Article Title</h1>
    <p>Auto-styled paragraph...</p>
    <pre><code>Code block</code></pre>
</article>

<!-- Container queries plugin -->
<div class="container-type: inline-size">
    <div class="card @lg:card-wide @md:card-compact">
</div>
```

---

## Best Practices

```
┌──────────────────────────────────────────────────────────────┐
│                 TAILWIND BEST PRACTICES                        │
│                                                               │
│  1. Use component abstractions for repeated patterns           │
│     — DRY, jangan copy-paste 20 classes yang sama            │
│                                                               │
│  2. Use CSS custom properties (@theme) untuk design tokens     │
│     — Colors, spacing, fonts → theme variables                │
│                                                               │
│  3. Extend, jangan overwrite                                  │
│     — Tambah values di @theme, jangan replace default         │
│                                                               │
│  4. Mobile first                                              │
│     — Style base = mobile, tambah md:, lg:, xl:               │
│                                                               │
│  5. Consistent spacing scale                                  │
│     — Gunakan spacing token, jangan arbitrary values random    │
│                                                               │
│  6. Semantic color names                                      │
│     --color-primary, --color-error, bukan --color-blue       │
│                                                               │
│  7. Optimize for production                                    │
│     — Tailwind purge otomatis, hasilkan <10KB CSS             │
│                                                               │
│  8. Group hover/peer state untuk complex interactions         │
│                                                               │
│  9. Dark mode from day one                                    │
│     — Selalu sertakan dark: variant dari awal                 │
│                                                               │
│ 10. Use container queries untuk component-level responsive    │
│      Dibbungkus → responsive, bukan window                   │
└──────────────────────────────────────────────────────────────┘
```

---

## Cheat Sheet

```
┌──────────────────────────────────────────────────────────────┐
│               TAILWIND QUICK REFERENCE                        │
│                                                               │
│  LAYOUT                                                       │
│  flex | grid | block | inline | hidden                       │
│  relative | absolute | fixed | sticky                        │
│                                                               │
│  SIZING                                                       │
│  w-full | w-1/2 | w-screen | max-w-7xl                       │
│  h-full | h-screen | min-h-screen | h-dvh                    │
│  size-16 (w + h)                                             │
│                                                               │
│  SPACING                                                      │
│  p-4 | px-4 | py-4 | pt-4                                   │
│  m-4 | mx-auto | -mt-4                                      │
│  space-y-4 | gap-4                                           │
│                                                               │
│  TYPOGRAPHY                                                   │
│  text-sm | text-lg | text-3xl                                │
│  font-bold | font-medium                                     │
│  text-center | text-blue-500                                 │
│  truncate | line-clamp-3                                     │
│  leading-relaxed | tracking-wide                             │
│                                                               │
│  COLORS                                                       │
│  bg-blue-500 | text-white | border-gray-300                  │
│  bg-blue-500/50 (opacity)                                    │
│  bg-gradient-to-r from-blue-500 to-purple-500               │
│                                                               │
│  BORDERS                                                      │
│  border | border-2 | rounded-lg | rounded-full               │
│  divide-y divide-gray-200                                    │
│                                                               │
│  EFFECTS                                                      │
│  shadow-lg | shadow-inner                                    │
│  blur | brightness-75 | contrast-125                         │
│  backdrop-blur-sm                                            │
│                                                               │
│  STATES                                                       │
│  hover:bg-blue-600 focus:ring-2 active:scale-95              │
│  disabled:opacity-50                                         │
│  dark:bg-gray-900                                            │
│                                                               │
│  RESPONSIVE                                                   │
│  sm: | md: | lg: | xl: | 2xl:                                │
│  Example: text-sm md:text-lg lg:text-xl                      │
│                                                               │
│  ANIMATION                                                    │
│  transition-all duration-300 ease-in-out                     │
│  hover:scale-105 hover:-translate-y-1                        │
│  animate-spin | animate-pulse | animate-bounce               │
└──────────────────────────────────────────────────────────────┘
```

---

## Referensi

- **Tailwind Docs:** https://tailwindcss.com/docs
- **Tailwind UI (paid):** https://tailwindui.com — Official component library
- **Tailwind Play:** https://play.tailwindcss.com — Browser playground
- **Headless UI:** https://headlessui.com — Unstyled accessible components
- **DaisyUI:** https://daisyui.com — Tailwind component library
- **shadcn/ui:** https://ui.shadcn.com — Copy-paste React components
- **Hypercolor:** https://hypercolor.dev — Gradient presets

---

*Dibuat: 2026-06-16 | Updated: 2026-06-16*

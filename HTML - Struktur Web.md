# HTML — Struktur Web

> Dokumentasi HTML: dari dasar sampai semantic HTML modern.

## Daftar Isi

- [Apa itu HTML?](#apa-itu-html)
- [Struktur Dasar HTML](#struktur-dasar-html)
- [Elemen Text](#elemen-text)
- [Link & Media](#link--media)
- [List](#list)
- [Table](#table)
- [Forms](#forms)
- [Semantic HTML](#semantic-html)
- [HTML5 API](#html5-api)
- [SEO & Meta Tags](#seo--meta-tags)
- [Accessibility (a11y)](#accessibility-a11y)
- [Referensi](#referensi)

---

## Apa itu HTML?

**HTML (HyperText Markup Language)** adalah bahasa markup standar untuk membuat struktur halaman web. Bukan bahasa pemrograman — HTML mendeskripsikan **apa** yang ada di halaman, bukan **bagaimana** kerjanya.

```
HTML = Struktur & Konten    (apa yang tampil)
CSS  = Styling & Layout     (bagaimana tampilnya)
JS   = Interaktivitas       (bagaimana perilakunya)
```

---

## Struktur Dasar HTML

```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Halaman Pertama Saya</title>
    <meta name="description" content="Belajar HTML dari nol">
    <meta name="author" content="Nama Kamu">

    <!-- OpenGraph untuk social media -->
    <meta property="og:title" content="Halaman Pertama Saya">
    <meta property="og:description" content="Belajar HTML dari nol">
    <meta property="og:image" content="https://example.com/image.jpg">
    <meta property="og:url" content="https://example.com">
    <meta property="og:type" content="website">

    <!-- Favicon -->
    <link rel="icon" type="image/svg+xml" href="/favicon.svg">

    <!-- CSS -->
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <nav>
            <a href="/">Home</a>
            <a href="/about">About</a>
        </nav>
    </header>

    <main>
        <h1>Halo Dunia</h1>
        <p>Ini halaman HTML pertama saya.</p>
    </main>

    <footer>
        <p>&copy; 2026 Nama Kamu</p>
    </footer>

    <!-- JavaScript -->
    <script src="script.js"></script>
</body>
</html>
```

---

## Elemen Text

```html
<!-- Heading (h1-h6) — h1 hanya 1 per halaman -->
<h1>Judul Utama</h1>
<h2>Subtitle</h2>
<h3>Section</h3>

<!-- Paragraph -->
<p>Ini paragraf. Bisa jalan panjang dan wrap otomatis.</p>

<!-- Inline text elements -->
<p>
    <strong>Teks bold/penting</strong>        <!-- penting/strong -->
    <em>Teks italic/emphasis</em>               <!-- penekanan -->
    <mark>Teks highlighted</mark>              <!-- highlight -->
    <small>Teks kecil</small>                  <!-- catatan kecil -->
    <del>Teks dicoret</del>                    <!-- deleted -->
    <ins>Teks ditambahkan</ins>                <!-- inserted -->
    H<sub>2</sub>O                             <!-- subscript -->
    x<sup>2</sup>                             <!-- superscript -->
    <abbr title="HyperText Markup">HTML</abbr> <!-- abbreviation -->
    <code>inline code</code>                    <!-- code inline -->
    <kbd>Ctrl + S</kbd>                        <!-- keyboard shortcut -->
</p>

<!-- Preformatted text -->
<pre>
    Ini teks preformatted.
    Spasi    dan baris baru di-preserve.
</pre>

<!-- Code block -->
<pre><code>
function hello() {
    console.log("Halo!");
}
</code></pre>

<!-- Blockquote -->
<blockquote cite="https://source.com">
    <p>Quote yang panjang dari sumber lain.</p>
    <footer>— <cite>Nama Penulis</cite></footer>
</blockquote>

<!-- Horizontal rule -->
<hr>

<!-- Line break -->
<p>Baris pertama<br>Baris kedua</p>

<!-- Container generik -->
<div>Block container</div>       <!-- block -->
<span>Inline container</span>    <!-- inline -->
```

---

## Link & Media

```html
<!-- Anchor / Link -->
<a href="https://example.com">Link eksternal</a>
<a href="https://example.com" target="_blank" rel="noopener noreferrer">
    Buka di tab baru
</a>
<a href="/about">Link internal</a>
<a href="#section2">Jump ke section</a>
<a href="mailto:email@example.com">Kirim email</a>
<a href="tel:+6281234567890">Telepon</a>
<a href="file.pdf" download>Download file</a>

<!-- Image -->
<img src="image.jpg" alt="Deskripsi gambar untuk accessibility" width="800" height="600">

<!-- Responsive image -->
<img
    srcset="small.jpg 480w,
            medium.jpg 800w,
            large.jpg 1200w"
    sizes="(max-width: 600px) 480px,
           (max-width: 1000px) 800px,
           1200px"
    src="medium.jpg"
    alt="Deskripsi gambar"
>

<!-- Picture element (different format) -->
<picture>
    <source srcset="image.avif" type="image/avif">
    <source srcset="image.webp" type="image/webp">
    <img src="image.jpg" alt="Deskripsi">
</picture>

<!-- Figure + caption -->
<figure>
    <img src="chart.png" alt="Grafik penjualan 2025">
    <figcaption>Grafik penjualan Q1-Q4 2025</figcaption>
</figure>

<!-- Video -->
<video controls width="640" preload="metadata" poster="thumbnail.jpg">
    <source src="video.mp4" type="video/mp4">
    <source src="video.webm" type="video/webm">
    <track src="subs-id.vtt" kind="subtitles" srclang="id" label="Indonesia">
    Browser tidak support video.
</video>

<!-- Audio -->
<audio controls>
    <source src="audio.mp3" type="audio/mpeg">
    <source src="audio.ogg" type="audio/ogg">
</audio>

<!-- Embed external content -->
<iframe
    src="https://maps.google.com/embed?..."
    width="600"
    height="450"
    loading="lazy"
    title="Lokasi kantor">
</iframe>

<!-- SVG inline -->
<svg width="100" height="100" viewBox="0 0 100 100">
    <circle cx="50" cy="50" r="40" fill="blue"/>
</svg>
```

---

## List

```html
<!-- Unordered List -->
<ul>
    <li>Item 1</li>
    <li>Item 2</li>
    <li>
        Item 3
        <ul>
            <li>Sub-item 3.1</li>
            <li>Sub-item 3.2</li>
        </ul>
    </li>
</ul>

<!-- Ordered List -->
<ol type="1" start="5">
    <li>Langkah pertama</li>
    <li>Langkah kedua</li>
    <li value="10">Langsung ke 10</li>
</ol>

<!-- Description List (term + definition) -->
<dl>
    <dt>HTML</dt>
    <dd>HyperText Markup Language — struktur web</dd>

    <dt>CSS</dt>
    <dd>Cascading Style Sheets — styling web</dd>

    <dt>JS</dt>
    <dd>JavaScript — interaktivitas web</dd>
</dl>
```

---

## Table

```html
<table>
    <caption>Laporan Penjualan 2025</caption>
    <thead>
        <tr>
            <th scope="col">Produk</th>
            <th scope="col">Q1</th>
            <th scope="col">Q2</th>
            <th scope="col">Total</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Laptop</th>
            <td>100</td>
            <td>150</td>
            <td>250</td>
        </tr>
        <tr>
            <th scope="row">Mouse</th>
            <td>500</td>
            <td>600</td>
            <td>1100</td>
        </tr>
    </tbody>
    <tfoot>
        <tr>
            <th scope="row">Total</th>
            <td>600</td>
            <td>750</td>
            <td>1350</td>
        </tr>
    </tfoot>
</table>
```

---

## Forms

```html
<form action="/api/login" method="POST" novalidate>
    <!-- Text inputs -->
    <div>
        <label for="email">Email:</label>
        <input type="email" id="email" name="email"
               required placeholder="nama@email.com"
               autocomplete="email">
    </div>

    <div>
        <label for="password">Password:</label>
        <input type="password" id="password" name="password"
               required minlength="8"
               autocomplete="current-password">
    </div>

    <!-- Other input types -->
    <div>
        <label for="phone">Telepon:</label>
        <input type="tel" id="phone" name="phone"
               pattern="[0-9]{10,13}"
               placeholder="081234567890">
    </div>

    <div>
        <label for="website">Website:</label>
        <input type="url" id="website" name="website"
               placeholder="https://example.com">
    </div>

    <div>
        <label for="age">Umur:</label>
        <input type="number" id="age" name="age"
               min="17" max="99">
    </div>

    <div>
        <label for="birthdate">Tanggal Lahir:</label>
        <input type="date" id="birthdate" name="birthdate">
    </div>

    <div>
        <label for="meeting">Meeting:</label>
        <input type="datetime-local" id="meeting" name="meeting">
    </div>

    <div>
        <label for="color">Warna Favorit:</label>
        <input type="color" id="color" name="color" value="#3b82f6">
    </div>

    <div>
        <label for="range">Satisfaction (1-10):</label>
        <input type="range" id="range" name="satisfaction"
               min="1" max="10" value="7">
        <output id="range-value">7</output>
    </div>

    <div>
        <label for="file">Upload Foto:</label>
        <input type="file" id="file" name="photo"
               accept="image/*" multiple>
    </div>

    <div>
        <label for="search">Pencarian:</label>
        <input type="search" id="search" name="q"
               placeholder="Cari...">
    </div>

    <!-- Select / Dropdown -->
    <div>
        <label for="country">Negara:</label>
        <select id="country" name="country">
            <option value="">-- Pilih --</option>
            <optgroup label="Asia">
                <option value="id" selected>Indonesia</option>
                <option value="sg">Singapura</option>
            </optgroup>
            <optgroup label="Eropa">
                <option value="de">Jerman</option>
                <option value="fr">Prancis</option>
            </optgroup>
        </select>
    </div>

    <!-- Datalist (autocomplete) -->
    <div>
        <label for="browser">Browser:</label>
        <input list="browsers" id="browser" name="browser" placeholder="Pilih browser">
        <datalist id="browsers">
            <option value="Chrome">
            <option value="Firefox">
            <option value="Safari">
            <option value="Edge">
        </datalist>
    </div>

    <!-- Radio -->
    <fieldset>
        <legend>Gender:</legend>
        <label>
            <input type="radio" name="gender" value="male"> Laki-laki
        </label>
        <label>
            <input type="radio" name="gender" value="female"> Perempuan
        </label>
    </fieldset>

    <!-- Checkbox -->
    <div>
        <label>
            <input type="checkbox" name="agree" value="yes" required>
            Saya setuju dengan syarat & ketentuan
        </label>
    </div>

    <div>
        <fieldset>
            <legend>Hobi:</legend>
            <label><input type="checkbox" name="hobi" value="coding"> Coding</label>
            <label><input type="checkbox" name="hobi" value="gaming"> Gaming</label>
            <label><input type="checkbox" name="hobi" value="reading"> Reading</label>
        </fieldset>
    </div>

    <!-- Textarea -->
    <div>
        <label for="message">Pesan:</label>
        <textarea id="message" name="message" rows="5" cols="50"
                  placeholder="Tulis pesan..."></textarea>
    </div>

    <!-- Submit -->
    <button type="submit">Login</button>
    <button type="reset">Reset</button>
</form>
```

---

## Semantic HTML

```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Judul Halaman</title>
</head>
<body>
    <!-- HEADER: Top of page or section -->
    <header>
        <a href="/" aria-label="Logo Company">
            <img src="logo.svg" alt="Company" width="150" height="40">
        </a>
        <nav aria-label="Navigasi utama">
            <ul>
                <li><a href="/" aria-current="page">Home</a></li>
                <li><a href="/about">Tentang</a></li>
                <li><a href="/blog">Blog</a></li>
                <li><a href="/contact">Kontak</a></li>
            </ul>
        </nav>
    </header>

    <!-- MAIN: Primary content (hanya 1 per page) -->
    <main>
        <article>
            <header>
                <h1>Judul Artikel</h1>
                <p>
                    <time datetime="2025-06-15">15 Juni 2025</time>
                    oleh <a href="/author/john">John Doe</a>
                </p>
            </header>

            <p>Konten artikel di sini...</p>

            <section>
                <h2>Section 1</h2>
                <p>Isi section...</p>
                <details>
                    <summary>Lihat selengkapnya</summary>
                    <p>Konten tambahan yang bisa di-collapse.</p>
                </details>
            </section>

            <section>
                <h2>Section 2</h2>
                <p>Isi section lain...</p>
            </section>
        </article>

        <!-- ASIDE: Sidebar / content yang loosely related -->
        <aside aria-label="Artikel terkait">
            <h2>Artikel Terkait</h2>
            <ul>
                <li><a href="/artikel-1">Judul Artikel 1</a></li>
                <li><a href="/artikel-2">Judul Artikel 2</a></li>
            </ul>
        </aside>
    </main>

    <!-- FOOTER: Bottom of page -->
    <footer>
        <p>&copy; 2026 Company Name</p>
        <nav aria-label="Footer navigation">
            <a href="/privacy">Privacy Policy</a>
            <a href="/terms">Terms of Service</a>
        </nav>
    </footer>
</body>
</html>
```

### Semantic Elements Cheat Sheets

```
┌────────────────────────────────────────────────────────┐
│              SEMANTIC HTML ELEMENTS                     │
│                                                        │
│  <header>   — Top of page/section                      │
│  <nav>      — Navigation links                         │
│  <main>     — Primary content (1 per page)             │
│  <article>  — Self-contained content                   │
│  <section>  — Thematic grouping                        │
│  <aside>    — Sidebar / tangential content             │
│  <footer>   — Bottom of page/section                   │
│  <figure>   — Image/diagram with caption               │
│  <figcaption> — Caption for figure                     │
│  <details>  — Collapsible content                      │
│  <summary>  — Visible heading for details              │
│  <time>     — Date/time machine-readable               │
│  <mark>     — Highlighted text                         │
│  <dialog>   — Modal dialog                            │
│  <template> — Inert HTML template for JS              │
│  <slot>     — Web Component slot                      │
└────────────────────────────────────────────────────────┘
```

---

## HTML5 API Penting

```html
<!-- Details/Summary — Accordion tanpa JS -->
<details>
    <summary>Apa itu HTML?</summary>
    <p>HTML adalah bahasa markup untuk membuat halaman web.</p>
</details>

<!-- Dialog — Modal tanpa JS library -->
<dialog id="modal">
    <h2>Judul Modal</h2>
    <p>Isi modal</p>
    <form method="dialog">
        <button>Tutup</button>
    </form>
</dialog>

<!-- Progress & Meter -->
<progress value="70" max="100">70%</progress>
<meter value="0.6" min="0" max="1" low="0.3" high="0.8" optimum="0.7">60%</meter>

<!-- Template — Inert HTML untuk JS clone -->
<template id="card-template">
    <div class="card">
        <h3 class="card-title"></h3>
        <p class="card-body"></p>
    </div>
</template>

<!-- Picture — Art direction -->
<picture>
    <source media="(min-width: 1200px)" srcset="hero-large.jpg">
    <source media="(min-width: 768px)" srcset="hero-medium.jpg">
    <img src="hero-small.jpg" alt="Hero image">
</picture>
```

```javascript
// Progress bar update
const progress = document.querySelector('progress');
progress.value = 85;

// Dialog
const dialog = document.getElementById('modal');
dialog.showModal();   // Open as modal (with backdrop)
dialog.show();        // Open as non-modal
dialog.close();       // Close
```

---

## SEO & Meta Tags

```html
<head>
    <!-- Essential -->
    <title>Judul Halaman — Brand (max 60 karakter)</title>
    <meta name="description" content="Deskripsi halaman. Max 160 karakter. Mencangkup keyword utama. Ajakan action.">

    <!-- OpenGraph (Facebook, LinkedIn, WhatsApp) -->
    <meta property="og:title" content="Judul untuk social media">
    <meta property="og:description" content="Deskripsi untuk preview">
    <meta property="og:image" content="https://example.com/og-image-1200x630.jpg">
    <meta property="og:url" content="https://example.com/page">
    <meta property="og:type" content="article">
    <meta property="og:site_name" content="Nama Site">

    <!-- Twitter Card -->
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:site" content="@username">
    <meta name="twitter:title" content="Judul">
    <meta name="twitter:description" content="Deskripsi">
    <meta name="twitter:image" content="https://example.com/twitter-image.jpg">

    <!-- Technical -->
    <meta name="robots" content="index, follow">
    <link rel="canonical" href="https://example.com/canonical-url">

    <!-- Structured Data (JSON-LD) -->
    <script type="application/ld+json">
    {
        "@context": "https://schema.org",
        "@type": "Article",
        "headline": "Judul Artikel",
        "author": {
            "@type": "Person",
            "name": "Nama Penulis"
        },
        "datePublished": "2025-06-15",
        "image": "https://example.com/image.jpg"
    }
    </script>
</head>
```

---

## Accessibility (a11y)

```html
<!-- ARIA Labels untuk screen readers -->
<nav aria-label="Navigasi utama">
    <a href="/" aria-current="page">Home</a>
</nav>

<!-- Skip link untuk keyboard users -->
<a href="#main" class="skip-link">Skip to main content</a>
<main id="main" tabindex="-1">

<!-- Alt text untuk images -->
<img src="chart.png" alt="Penjualan Q1 2025: Rp 50M, naik 25% dari Q4 2024">

<!-- Decorative image (tidak perlu alt) -->
<img src="decoration.svg" alt="" role="presentation">

<!-- Form accessibility -->
<label for="email">Email (required)</label>
<input type="email" id="email" name="email"
       required aria-required="true"
       aria-invalid="true"
       aria-describedby="email-error">
<span id="email-error" role="alert">Email tidak valid</span>

<!-- Live region untuk dynamic updates -->
<div aria-live="polite" id="status">
    <!-- Screen readers akan membacanya saat konten berubah -->
</div>

<!-- Landmark roles (utsual sudah implicit) -->
<main role="main">...</main>
<nav role="navigation">...</nav>
<aside role="complementary">...</aside>

<!-- Toggle button -->
<button aria-expanded="false"
        aria-controls="menu"
        onclick="toggleMenu()">
    Menu
</button>
<ul id="menu" hidden>
    <li><a href="/home">Home</a></li>
</ul>

<!-- Dialog — auto-focus trap + aria -->
<dialog aria-labelledby="dialog-title" aria-modal="true">
    <h2 id="dialog-title">Konfirmasi</h2>
    <p>Yakin mau hapus?</p>
    <button autofocus>Batal</button>
    <button>Hapus</button>
</dialog>
```

---

## Referensi

- **MDN Web Docs (HTML):** https://developer.mozilla.org/en-US/docs/Web/HTML
- **HTML Spec:** https://html.spec.whatwg.org
- **A11y Project:** https://www.a11yproject.com
- **Can I Use:** https://caniuse.com — Browser support checks
- **Schema.org:** https://schema.org — Structured data reference

---

*Dibuat: 2026-06-16 | Updated: 2026-06-16*

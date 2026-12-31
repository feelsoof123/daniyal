<div align="center">

<img src="assets/icons/android-chrome-192x192.png" alt="Sheikh Daniyal Ansari Logo" width="88" height="88" />

# Sheikh Daniyal Ansari — Official Website & Tools

**Custom Website Development Portfolio · Engineering Utilities · Free Online Calculators**

A fast, luxury dark-gold, bilingual (**English / اردو RTL**) web platform and utility suite built with pure **HTML5, CSS3 & Vanilla JavaScript** — zero frameworks, zero build step, PWA-ready, and deployed on GitHub Pages.

<p>
  <a href="https://feelsoof123.github.io/daniyal/">
    <img src="https://img.shields.io/badge/Live_Demo-Visit_Site-d9b56d?style=for-the-badge&logo=githubpages&logoColor=17130b" alt="Live Demo" />
  </a>
  <a href="https://feelsoof123.github.io/daniyal/freetools.html">
    <img src="https://img.shields.io/badge/Free_Tools-9_Calculators-1e293b?style=for-the-badge&logo=calculator&logoColor=f1d79d" alt="9 Free Tools" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge" alt="MIT License" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Bilingual-EN_%7C_اردو_RTL-d9b56d?style=flat-square" alt="Bilingual English and Urdu" />
  <img src="https://img.shields.io/badge/PWA-Ready-5A0FC8?style=flat-square&logo=pwa&logoColor=white" alt="PWA Ready" />
  <img src="https://img.shields.io/badge/Dependencies-Zero-0ea5e9?style=flat-square" alt="Zero Dependencies" />
</p>

<p>
  <a href="#-project-overview">Overview</a> •
  <a href="#-key-features">Features</a> •
  <a href="#-free-online-tools--calculators">Tools (9)</a> •
  <a href="#-project-structure">Structure</a> •
  <a href="#-local-setup">Local Setup</a> •
  <a href="#-github-pages-deployment">Deployment</a> •
  <a href="#-contact">Contact</a>
</p>

</div>

---

## 📌 Project Overview

This repository powers the official website and free utilities hub of **Sheikh Daniyal Ansari**. It serves two core purposes:

1. **Developer Portfolio & Services (`index.html`)** — A luxury dark-gold portfolio showcasing custom HTML/CSS/JS web development services, process, trust indicators, bilingual **English / اردو (RTL)** switching, Dark/Light theme persistence, and a direct WhatsApp enquiry flow.
2. **Free Online Tools & Calculators Hub (`freetools.html`)** — A searchable dashboard hosting **9 specialized online tools** covering traditional esoteric sciences (Abjad & Takseer-e-Jafar), Pakistani land & construction calculations, precision mechanical/fabrication math, and hardware keyboard diagnostics.

---

## ✨ Key Features

| Feature | Details |
| :--- | :--- |
| 🎨 **Luxury Dark-Gold UI** | Refined obsidian-and-gold design system with responsive mobile-first layouts |
| 🌗 **Dark / Light Theme** | Smooth theme toggle persisted across pages via `localStorage` |
| 🌐 **Bilingual (EN / اردو)** | One-click English ↔ Urdu translation with automatic `RTL` layout switching |
| 🧰 **9 Specialized Tools** | Cleanly organized under `tools/` with semantic URLs and live search on `freetools.html` |
| 📱 **PWA & SEO Ready** | Includes `manifest.json`, complete favicon/icon suite, `robots.txt`, `sitemap.xml`, canonical & Open Graph tags |
| 🔤 **Offline Local Fonts** | Bundled `Inter` and `Noto Nastaliq Urdu` `.woff2` fonts in `assets/fonts/` |
| 🕹️ **Interactive 404 Page** | Custom animated starfield, witty bilingual messages, live tool finder, **smart auto-redirect for old URLs**, and a playable *Catch the Golden SD Orb* mini-game |
| ⚡ **Zero Dependencies** | Core site requires no build tools, bundlers, npm install, or backend server |
| 💬 **WhatsApp Integration** | Enquiry form prepares a pre-filled WhatsApp message for instant client communication |

---

## 🧮 Free Online Tools & Calculators

Explore all tools on the central hub: **[freetools.html](https://feelsoof123.github.io/daniyal/freetools.html)**

| # | Tool | Category | File | Description |
| :-: | :--- | :--- | :--- | :--- |
| 1 | **Abjad Calculator** | Esoteric / Urdu | [`tools/abjad-calculator.html`](tools/abjad-calculator.html) | Calculates Abjad Qamri, Shamsi, and Malfozi numerical values |
| 2 | **Takseer-e-Jafar (جفری تکسیر)** | Esoteric / Urdu | [`tools/takseer-e-jafar.html`](tools/takseer-e-jafar.html) | Jafri Takseer letter manipulation (صدر موخر و موخر صدر) & table layout |
| 3 | **UnitX Pro Calculator** | Conversion | [`tools/unitx-calculator.html`](tools/unitx-calculator.html) | Converts length, weight, area, volume & Pakistani land measurements |
| 4 | **Lambai Unit Converter** | Conversion | [`tools/length-converter.html`](tools/length-converter.html) | Precision converter: mm, soot, cm, inch, foot, gaz, meter & km |
| 5 | **BuildCalc PK (Construction Cost)** | Construction | [`tools/construction-cost.html`](tools/construction-cost.html) | Estimates house construction cost in Pakistan based on covered area & rates |
| 6 | **3 Hole Equal Gap Calculator** | Engineering | [`tools/three-hole-gap.html`](tools/three-hole-gap.html) | Equidistant hole center positions & spacing with visual technical drawing |
| 7 | **GXDiag Keyboard Tester** | Diagnostics | [`tools/keyboard-tester.html`](tools/keyboard-tester.html) | Interactive key tester to detect stuck, ghosted, or non-working keys |
| 8 | **MS Sheet Calculator** | Fabrication | [`tools/ms-sheet-calculator.html`](tools/ms-sheet-calculator.html) | Calculates Mild Steel (MS) sheet weight, size dimensions & estimates |
| 9 | **Circle Running MM Calculator** | Engineering | [`tools/circle-mm-calculator.html`](tools/circle-mm-calculator.html) | Precision circle running millimeter calculations & unit conversions |

> [!TIP]
> **Legacy Bookmark Friendly:** Old links like `/calculator.html` through `/calculator_8.html` are automatically detected by [`404.html`](404.html) and redirected cleanly to their new semantic path under `tools/`.

---

## 📁 Project Structure

```text
daniyal-main/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md            # Structured bug report template
│   │   └── feature_request.md       # New tool / feature suggestion template
│   └── pull_request_template.md     # PR checklist template
├── assets/
│   ├── css/
│   │   └── style.css                # Centralized theme stylesheet & font declarations
│   ├── fonts/
│   │   ├── Inter-400.woff2          # Local Inter Regular
│   │   ├── Inter-600.woff2          # Local Inter SemiBold
│   │   ├── Inter-700.woff2          # Local Inter Bold
│   │   ├── NotoNastaliqUrdu-400.woff2
│   │   └── NotoNastaliqUrdu-700.woff2
│   ├── icons/
│   │   ├── android-chrome-192x192.png
│   │   ├── android-chrome-512x512.png
│   │   ├── apple-touch-icon.png
│   │   ├── favicon-16x16.png
│   │   └── favicon-32x32.png
│   ├── images/
│   │   ├── abjad-logo.png           # Abjad Calculator logo
│   │   └── takseer-e-jafar-logo.png # Takseer-e-Jafar logo
│   └── js/
│       └── script.js                # Reusable core JS (nav, reveal, WhatsApp, year)
├── tools/
│   ├── abjad-calculator.html        # Abjad Calculator
│   ├── circle-mm-calculator.html    # Circle Running MM Calculator
│   ├── construction-cost.html       # BuildCalc PK Construction Cost Estimator
│   ├── keyboard-tester.html         # GXDiag Professional Keyboard Tester
│   ├── length-converter.html        # Lambai Unit Converter
│   ├── ms-sheet-calculator.html     # Mild Steel (MS) Sheet Calculator
│   ├── takseer-e-jafar.html         # Jafri Takseer Calculator
│   ├── three-hole-gap.html          # 3 Hole Equal Gap Calculator
│   └── unitx-calculator.html        # UnitX Professional Calculator
├── .gitattributes                   # Consistent LF line endings & binary rules
├── .gitignore                       # Ignores OS, editor, log & temp files
├── .nojekyll                        # Disables Jekyll processing on GitHub Pages
├── 404.html                         # Interactive 404 page + smart redirects + mini-game
├── CHANGELOG.md                     # Version history & release notes
├── CONTRIBUTING.md                  # Guide for adding tools & opening PRs
├── LICENSE                          # MIT License
├── README.md                        # Project documentation (you are here)
├── SECURITY.md                      # Responsible disclosure policy
├── favicon.ico                      # Multi-resolution site icon (16px–256px)
├── freetools.html                   # Searchable Free Online Tools hub
├── index.html                       # Main portfolio & services landing page
├── manifest.json                    # Progressive Web App (PWA) manifest
├── robots.txt                       # Search engine crawler instructions
└── sitemap.xml                      # XML sitemap covering all live pages & tools
```

---

## 💻 Local Setup

No installation or package manager is required.

### Option 1 — Quick Open
Double-click `index.html` or `freetools.html` to open directly in any modern browser.

### Option 2 — Local Development Server (Recommended)
Running a local server ensures `404.html`, `manifest.json`, and root-relative paths behave just like GitHub Pages:

```bash
# Clone the repository
git clone https://github.com/feelsoof123/daniyal.git
cd daniyal

# Start a local server with Python
python -m http.server 8080
```

Then visit **`http://localhost:8080`** in your browser.

---

## 🚀 GitHub Pages Deployment

### Method A — Push via Git CLI (Recommended)

```bash
git init
git add .
git commit -m "chore: organize repository structure, upgrade 404 & README"
git branch -M main
git remote add origin https://github.com/feelsoof123/daniyal.git
git push -u origin main
```

### Method B — Upload via GitHub Website

1. Open **[github.com/feelsoof123/daniyal](https://github.com/feelsoof123/daniyal)**.
2. Click **Add file → Upload files**.
3. Drag and drop all files and folders (keep `index.html`, `404.html`, `.nojekyll`, `assets/`, and `tools/` at root level).
4. Click **Commit changes**.

### Enable GitHub Pages

1. Go to **Repository → Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Branch: **`main`** · Folder: **`/ (root)`**.
4. Click **Save**.

Your live site will be available at **`https://feelsoof123.github.io/daniyal/`**.

---

## 🔧 Adding a New Tool

Want to expand the hub with another calculator? Follow these 4 quick steps:

1. Create `tools/<your-tool-name>.html` using lowercase kebab-case naming.
2. Link shared icons (`../favicon.ico`, `../assets/icons/...`, `../manifest.json`) and a back link to `../freetools.html`.
3. Add a card entry in [`freetools.html`](freetools.html) and update [`sitemap.xml`](sitemap.xml).
4. Document the new tool in the [Tools table](#-free-online-tools--calculators) above and [`CHANGELOG.md`](CHANGELOG.md).

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for full guidelines.

> [!NOTE]
> **Performance Tip:** `assets/images/takseer-e-jafar-logo.png` is currently `1024×1024` (~1.4 MB). Compressing it or exporting a `256×256` WebP/PNG version will make `freetools.html` load even faster on mobile networks.

---

## 📄 Documentation & Governance

- [📋 Changelog (`CHANGELOG.md`)](CHANGELOG.md)
- [🤝 Contributing Guide (`CONTRIBUTING.md`)](CONTRIBUTING.md)
- [🔒 Security Policy (`SECURITY.md`)](SECURITY.md)
- [⚖️ MIT License (`LICENSE`)](LICENSE)

---

## 📞 Contact & Enquiries

| Channel | Details |
| :--- | :--- |
| **Developer** | Sheikh Daniyal Ansari |
| **Call Only** | `0333-1255512` |
| **Call & WhatsApp** | `0311-1855512` — [Chat on WhatsApp ↗](https://wa.me/923111855512) |
| **JazzCash (Payments Only)** | `0300-0210419` |
| **Email** | [`feelsoof123@gmail.com`](mailto:feelsoof123@gmail.com) |
| **GitHub** | [`@feelsoof123`](https://github.com/feelsoof123) |
| **Live Website** | [feelsoof123.github.io/daniyal](https://feelsoof123.github.io/daniyal/) |

---

<div align="center">

Made with craftsmanship by **Sheikh Daniyal Ansari** · Custom HTML, CSS & JavaScript

If you found these free tools useful, consider giving this repository a ⭐ **Star** on GitHub!

</div>

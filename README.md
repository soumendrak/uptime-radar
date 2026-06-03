<div align="center">
  <img src="https://raw.githubusercontent.com/soumendrak/uptime-radar/main/logo.svg" alt="Uptime Radar Logo" width="120">
  <h1>📡 Uptime Radar</h1>
  <p><strong>Single-file endpoint availability & latency monitor</strong></p>

  <!-- Badges -->
  <p>
    <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT">
    <img src="https://img.shields.io/badge/version-1.0.0-orange.svg" alt="Version 1.0.0">
    <img src="https://img.shields.io/badge/build-passing-green.svg" alt="Build: Passing">
    <img src="https://img.shields.io/badge/dependencies-0-brightgreen.svg" alt="Zero Dependencies">
    <img src="https://img.shields.io/badge/PRs-welcome-ff69b4.svg" alt="PRs Welcome">
  </p>
</div>

---

## 📋 Description

**Uptime Radar** is a lightweight, single-file HTML application that monitors endpoint availability and latency in real time. It runs entirely in your browser — no server, no build step, no dependencies.

Ping any URL with `fetch()` in `no-cors` mode, see green/red status at a glance, track response times with sparkline history charts, and keep an eye on overall uptime percentages. Your endpoint list is persisted in `localStorage`.

Perfect for developers who want a quick dashboard to watch their services without spinning up a monitoring stack.

---

## ✨ Features

- ✅ **Zero external dependencies** — pure HTML, CSS, and vanilla JS
- 🔄 **Auto-pings every 30 seconds** with visible countdown
- 🟢🔴 **Status indicators** — green (up), red (down), orange (checking)
- 📈 **Sparkline history** — last 40 pings per endpoint with latency visualization
- 📊 **Summary cards** — Total, Up, Down, Checking, Uptime%
- ➕➖ **Add/remove endpoints** — persisted in localStorage
- 🌙 **Dark theme** — easy on the eyes with CSS custom properties
- 📱 **Fully responsive** — desktop, tablet (<768px), mobile (<480px)
- ⌨️ **Terminal aesthetic** — monospace font throughout

---

## 🚀 Getting Started

### Option 1: GitHub Pages (hosted)

Visit: **https://soumendrak.github.io/uptime-radar**

### Option 2: Open directly

```bash
# Clone the repo
git clone https://github.com/soumendrak/uptime-radar.git
cd uptime-radar

# Open in browser (any of these)
open index.html
# or
xdg-open index.html
# or double-click in Finder/Explorer
```

### Option 3: Use as a bookmarklet

Copy the contents of `index.html` into a bookmark URL prefix `javascript:` to launch from any tab.

---

## ⚙️ How It Works

| Mechanism | Detail |
|-----------|--------|
| **Pinging** | `fetch(url, { mode: 'no-cors' })` — works on any origin |
| **Status** | Opaque response = up; network error = down; timeout after 10s |
| **Latency** | Measured client-side via `performance.now()` |
| **History** | Last 40 pings per endpoint, stored in localStorage |
| **Persistence** | Endpoint URLs and ping history survive page reloads |

> **Note:** `no-cors` mode gives an opaque response — we can't read the body or status code, but we can detect network reachability. If the fetch completes without throwing a TypeError, the endpoint is considered reachable.

---

## 🔧 Default Endpoints

- `https://nini.ekathi.com`
- `https://reader.soumendrak.com`
- `https://cover.soumendrak.com`

You can add or remove any URL via the dashboard.

---

## 🎨 Customization

Edit the CSS variables in `:root` to change the theme:

```css
--bg: #0f0f1a;      /* Background */
--surface: #1a1a2e; /* Card surface */
--accent: #ff6b35;  /* Accent (orange) */
--text: #e0e0e0;    /* Text color */
```

---

## 📸 Screenshot

<!-- Screenshot placeholder — replace with actual screenshot URL -->
<p align="center">
  <img src="https://raw.githubusercontent.com/soumendrak/uptime-radar/main/screenshot.png" alt="Uptime Radar Screenshot" width="700">
  <br>
  <em>Uptime Radar dashboard showing endpoint status and sparkline charts</em>
</p>

---

## 🛡️ License

MIT — see [LICENSE](LICENSE) for details.

---

<p align="center">
  Made with ⚡ by <a href="https://github.com/soumendrak">soumendrak</a>
</p>

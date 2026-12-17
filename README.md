# MAD_10

<!-- ARCH-OVERVIEW:START -->
## 🏗️ Architecture at a Glance

**Noted.**, a small notes and to-do Progressive Web App (PWA) built for a mobile application development (MAD) lab.

### Architecture diagram

```mermaid
flowchart LR
    U["User"] --> UI["index.html<br/>note composer · category filter"]
    UI --> JS["js/ app logic"]
    JS --> LS[("localStorage<br/>notes")]
    SW["service-worker.js<br/>Cache Storage"] --> UI
    MF["manifest.json<br/>icons · theme colour"] --> INSTALL["Install to home screen"]
```

### Basic workflow

1. Type a note, choose a category (for example Personal) and save it.
2. Notes are stored in the browser's **localStorage**, so they stay after a reload.
3. The **service worker** caches the app files, so it opens offline.
4. The **web manifest** lets the app be installed on a phone's home screen.

### Tech stack

| Part | Technologies |
|---|---|
| Frontend | HTML5, CSS3, vanilla JavaScript |
| PWA | Service worker (Cache API), Web App Manifest |
| Storage | localStorage |

### Algorithms

| Technique | Purpose |
|---|---|
| **Network-first for pages, cache-first for assets** | Loads fresh pages when online and falls back to the cached app offline |
| **Old-cache clean-up on activate** | Removes outdated caches when a new version is installed |

No machine-learning model is used.
<!-- ARCH-OVERVIEW:END -->

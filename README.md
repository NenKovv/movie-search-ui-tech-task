# Interactive Movie Library

Vanilla JavaScript technical assignment: search movies via **OMDb API**, view **modal details**, and manage **Favorites** in `localStorage` — **no frameworks, no libraries**, single-file app (`index.html`).

> ✅ Designed to match a typical frontend coding challenge brief: DOM manipulation, async `fetch`, state in localStorage, and clean separation of concerns.

---

## 📦 Features (mapped to common requirements)

- **Search by title** using `fetch()` + `async/await` (OMDb API).
- **Render results** as responsive cards (poster, title, year).
- **Modal details** (poster, year, genre, runtime, plot).
- **Favorites list** with add/remove; persisted in `localStorage`.
- **No page reload** — UI updates dynamically.
- **Error handling** (e.g., “Movie not found”, network errors).
- **Accessible-ish UI**: ARIA roles on modal and live regions for status.

---

## 🧩 Tech constraints

- **Vanilla** HTML/CSS/JS (no React/Vue/jQuery, no build step).
- **Single file**: `index.html` contains everything (HTML, styles, JS).
- **Web APIs only**: DOM, `fetch`, `localStorage`.
- **Inline SVG logo** (no external icon requests).

---

## 🚀 Quick Start

1. Get a free OMDb API key: https://www.omdbapi.com/apikey.aspx  
2. Open `index.html` and replace the placeholder:

   ```js
   const apiKey = 'YOUR_OMDB_API_KEY_HERE';
   ```

3. Open `index.html` in your browser (double click)  
   _Optional_: run a tiny local server (not required, but handy):

   ```bash
   # any of these works
   python -m http.server 8080
   npx serve
   ```

   Then visit `http://localhost:8080`.

---

## 🗂️ File structure

```
repo/
└─ index.html   # Single-file solution: HTML + CSS + JS
```

---

## 🏗️ Architecture & Design Patterns

- **Module / Revealing Module pattern**
  - `MovieService(apiKey)` → `search(title)`, `details(imdbID)`
  - `FavoritesManager()` → `list()`, `has(id)`, `add(movie)`, `remove(id)`
  - `UIController(movieService, favorites)` → wires events & renders

- **Dependency Injection**  
  `UIController` receives `movieService` and `favorites` as dependencies (easy to swap/mocks in tests).

- **Facade**  
  `MovieService` hides raw API calls and URL plumbing.

- **MVC-lite separation**  
  - Model: favorites store (+ simple movie objects)  
  - View: render helpers (`card`, `renderResults`, `renderFavorites`)  
  - Controller: event handlers (`onSearch`, `openDetails`, `toggleFavorite`)

---

## 🖥️ UI Overview

- **Header** with inline SVG logo, tabs (“Search”/“Favorites”), and search form.
- **Search view** shows a grid of movie cards (responsive, side-by-side).
- **Favorites view** renders saved cards from `localStorage`.
- **Modal** shows extended info with an action to add/remove favorite.

---

## ⚙️ How it works (high level flow)

1. User enters a query → `onSearch()` calls `MovieService.search()`.
2. App renders results as cards → each card has **Details** and **Add/Remove Favorite**.
3. **Details** opens a modal → `MovieService.details()` fetches full plot/metadata.
4. Favorites state is persisted via `FavoritesManager` to `localStorage`.
5. Switching to **Favorites** tab renders the saved list, kept in sync with actions.

---

## 🔐 API Key notes

- Store your personal key only locally for this test.  
- For production, back-end proxying & secrets management would be required.

---

## 🧪 Assessor checklist (self-contained demo)

- [ ] Search works (`fetch`, async/await).
- [ ] DOM is created/updated dynamically (cards, modal, buttons).
- [ ] Error paths handled (network or `Response: False` from OMDb).
- [ ] Favorites persist between page reloads (`localStorage`).
- [ ] No frameworks/libraries; one `index.html` file.
- [ ] Code is modular and commented (Module/DI/Facade patterns).

---

## ♿ Accessibility & UX touches

- `aria-live="polite"` for status updates.
- Modal uses a backdrop with `aria-modal="true"` and `role="dialog"`.
- Titles truncate with tooltip to avoid overlaps; cards form a responsive grid.

---

## ✨ Possible extensions (not required)

- Debounced search input.
- Client-side caching (decorator around `MovieService.details`).
- Pagination via OMDb `page` parameter.
- Adapter for a different provider (e.g., TMDB) with the same UI.

---

### Credits

- Data courtesy of [OMDb API](https://www.omdbapi.com/).  
- Inline SVG icon (custom clapperboard) to keep layout crisp and self-contained.

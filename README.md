# Task 5 — React Custom Hook: `useFetch`

A polished React application demonstrating a production-grade `useFetch` custom hook that fetches data from a REST API.

---

## 🪝 The `useFetch` Hook

**File:** `src/useFetch.js`

### Signature
```js
const { data, loading, error, refetch } = useFetch(url);
```

### Return Values
| Value | Type | Description |
|---|---|---|
| `data` | `any \| null` | Parsed JSON response, or `null` if not yet loaded |
| `loading` | `boolean` | `true` while the request is in-flight |
| `error` | `string \| null` | Error message if the fetch failed, otherwise `null` |
| `refetch` | `Function` | Manually re-trigger the fetch |

### Hooks Used Internally
- **`useState`** — manages `data`, `loading`, and `error` state
- **`useEffect`** — triggers the fetch when the URL changes; cleans up on unmount
- **`useCallback`** — memoises the `fetchData` function to prevent unnecessary re-runs
- **`useRef`** — holds the `AbortController` so in-flight requests can be cancelled

---

## 🗂 Project Structure

```
src/
├── useFetch.js         # Custom hook (main deliverable)
├── App.jsx             # Root component: consumes useFetch, renders UI
├── App.css             # Global styles
├── ProductCard.jsx     # Individual product card component
├── ProductCard.module.css
└── main.jsx            # React entry point
index.html
vite.config.js
```

---

## ✅ Requirements Checklist

- [x] Hook named `useFetch`
- [x] Accepts a `url` parameter
- [x] Uses the native `fetch` API
- [x] Returns `data`, `loading`, `error`
- [x] Also exposes `refetch` for manual retry
- [x] Uses `useState`, `useEffect`, `useCallback`
- [x] Handles loading state (spinner)
- [x] Handles error state (message + retry button)
- [x] Abort controller cancels stale requests on cleanup
- [x] Styled with CSS (dark editorial theme)
- [x] Consumes the hook in a React component that displays API data

---

## 🚀 Getting Started

```bash
npm install
npm run dev
```

Build for production:
```bash
npm run build
```

Deploy to Netlify by pointing it at the repo root with:
- **Build command:** `npm run build`
- **Publish directory:** `dist`

---

## 🔌 API Endpoint

```
https://api.escuelajs.co/api/v1/products?limit=40
```

Returns an array of product objects with `id`, `title`, `price`, `images[]`, and `category.name`.

---

## 🎨 Design Decisions

- **Dark editorial aesthetic** — warm blacks (`#0f0e0d`) with a gold accent (`#c9a84c`) inspired by luxury print magazines. Chosen to make the product grid feel curated rather than generic.
- **Abort controller pattern** — every new fetch cancels the previous one, preventing race conditions when the URL changes.
- **Category filter** — categories are derived dynamically from the API response using `Set`, so no hardcoding is needed.
- **Image fallback** — if an image URL is invalid or fails to load, a placeholder glyph is shown instead of a broken `<img>` tag.
- **Hook state panel** — a live inspector at the bottom of the page shows the current `data`, `loading`, and `error` values so the hook behaviour is transparent.

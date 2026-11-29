# Devoir Développement Web — Mobile-First Landing Page

A web development assignment: a responsive landing page built **mobile-first** in HTML and CSS. The page is in French.

## What it shows

The page explains the benefits of the mobile-first approach in six cards:

- Design responsive
- Performance optimisée
- Accessibilité
- SEO friendly
- Maintenance facile
- Support multi-navigateurs

It also has a navigation bar (Accueil, Services, Portfolio, À propos, Blog, Contact) and a footer.

## Mobile-first approach

The base styles in `style.css` target small screens. A media query then upgrades the layout for larger screens (progressive enhancement), instead of starting from a desktop layout and shrinking it.

## Run locally

Open `index.html` in a browser, or:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Files

| File | Description |
|---|---|
| `index.html` | Page structure |
| `style.css` | Mobile-first styles and breakpoint |
| `cell_classification.ipynb` | Cell-classification notebook, not part of the web assignment (a separate version is in the [cell-classification](https://github.com/mbedjoko/cell-classification) repo) |

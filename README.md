# Verdant — Modern Mobile Discovery

A responsive, no-build frontend prototype inspired by the saved Mobile.ir homepage and Huawei Mate 90 Air product page.

## Design direction
Minimalism × Soft UI × Kinetics × Nature Claymorphism.

## Run locally
No package installation or build step is required.

1. Extract the ZIP.
2. Open `index.html` in a modern browser.

For a local development server (optional):
```bash
python -m http.server 8000
```
Then visit http://localhost:8000.

## Included
- Responsive Persian RTL interface with English toggle.
- Mobile-first navigation.
- Product discovery cards using selected product images from the supplied archive.
- Search and category filters.
- Product detail modal.
- Two-device comparison selection interaction.
- Custom SVG logo, hero phone illustration and botanical decoration.
- Reduced-motion support.

## Project structure
```text
verdant-mobile/
├── index.html
├── styles.css
├── app.js
├── README.md
└── assets/
    ├── brand-mark.svg
    ├── products/
    ├── illustrations/
    ├── icons/
    └── textures/
```

## Data note
The original archive contained saved browser pages, not a source application or backend. Product names and selected imagery are drawn from those saved pages. Several specification labels in this prototype are illustrative UI examples, not verified device specifications. There is no live database, authentication, seller integration, or backend search.

## Asset note
Selected product images are carried over from the user-provided archive for this prototype. The SVG logo, botanical illustration and hero smartphone illustration are original project assets. Remove or replace any third-party images before commercial publication unless you have the necessary rights.

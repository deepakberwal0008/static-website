# Static Portfolio Website

A clean, responsive static HTML5, CSS3, and vanilla JavaScript personal portfolio website ready to host on GitHub Pages.

## Features

- Semantic HTML5 structure with skip link and ARIA labels
- Light and dark theme toggle with `localStorage` persistence
- Responsive layout and mobile navigation menu
- Interactive project category filtering (`All`, `Web`, `Tools`, `UI/UX`)
- Client-side contact form validation and one-click email copy
- Automated GitHub Pages deployment via GitHub Actions

## Project Structure

```text
.
├── .github/workflows/deploy.yml  # GitHub Pages deployment workflow
├── .gitignore
├── index.html                    # Main portfolio page
├── styles.css                    # Responsive styling & dark/light themes
├── script.js                     # Interactive UI behavior
└── README.md
```

## Preview Locally

Open `index.html` directly in your browser, or run a local static server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Enable GitHub Pages

1. Go to your repository on GitHub: **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **GitHub Actions**.
3. Push to `main` (or run the **Deploy Static Website to GitHub Pages** workflow manually) to publish your site at `https://deepakberwal0008.github.io/static-website/`.

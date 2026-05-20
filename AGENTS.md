## Cursor Cloud specific instructions

This is a minimal static HTML/CSS website (GitHub Pages "Hello World" starter). There are no build tools, package managers, or runtime dependencies.

### Running the dev server

```bash
python3 -m http.server 8080
```

This serves files from the repository root at `http://localhost:8080/`.

### Project structure

- `index.html` — main page
- `styles.css` — stylesheet
- `images/` — static assets

### Notes

- No linting, testing frameworks, or build steps exist in this project.
- The page loads an external GIF from `octodex.github.com`; it will still render without internet, but the image won't display.
- Any static HTTP server (Python, Node `npx serve`, etc.) can serve this project for local development.

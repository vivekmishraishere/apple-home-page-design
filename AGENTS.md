## Cursor Cloud specific instructions

This is a static HTML/CSS site (Apple homepage clone). There are no build tools, package managers, tests, or linting configured.

### Running the site

Serve files with any static HTTP server:

```
python3 -m http.server 8080
```

Then open `http://localhost:8080/` in a browser.

### Key notes

- The site loads Remix Icon CSS from `cdn.jsdelivr.net` and product images from `apple.com` CDN — **internet access is required** for full rendering.
- The custom font `sf-pro-text_regular.woff2` and `iphone.jpg` are bundled locally.
- There is no JavaScript, no backend, no database, no build step, no package manager, and no test suite.
- Opening via `file://` may cause font-loading issues; always use an HTTP server.

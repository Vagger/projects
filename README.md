# Projects by Vahe

Static personal project hub for https://projects.vahe.info. HTML and CSS; no dependencies or build step.

## Local preview

Run `python3 -m http.server 8000` in this directory, then open http://localhost:8000.

## Publish

1. Commit and push these files to GitHub.
2. Open repository Settings → Pages. Select Deploy from a branch, your default branch, and / (root).
3. Set the custom domain to projects.vahe.info (also recorded in CNAME).
4. In the DNS provider for vahe.info, add a CNAME named projects pointing to Vagger.github.io. Replace any conflicting record for that name only.
5. Once DNS validates and the certificate is ready, enable Enforce HTTPS in GitHub Pages.

The CV links to https://cv.vahe.info, which is managed separately.

## Editing

Update content and project cards in index.html. Change colors and layout in styles.css. Replace the coming-soon card when another project is ready.

NPG FOUNDATION - Static Website

Deployment: GitHub Pages via GitHub Actions (no Vercel, no build step)

Repository setup:
1. Create a GitHub repository, e.g. npg-foundation-site.
2. Upload the contents of this folder to the repository root (index.html must be at root).
3. Push to the main branch.
4. In GitHub: Settings > Pages > Build and deployment > Source: GitHub Actions.
5. The workflow at .github/workflows/pages.yml deploys automatically on pushes to main.
   It can also be run manually from Actions > Deploy static website to GitHub Pages.

Files:
- index.html: home page
- about.html, business.html, news.html, together.html, info.html: detail pages
- assets/: image assets
- .nojekyll: disables Jekyll processing

No npm install, build command, environment variables, or secrets are required.

Note: Contact details and some informational/news copy are sample content and should be replaced with verified official information before public launch.

# Joseph Fallah Yondah — Personal Website

This repository contains a static personal website for Joseph Fallah Yondah.

- Files: `index.html`, `assets/` (images), and a simple stylesheet inside the HTML.
- Deployed to GitHub Pages via GitHub Actions (automatic on push to `main`).

How to preview locally

1. From the project root run a simple HTTP server (Python):

```powershell
python -m http.server 8000
# then open http://localhost:8000 in your browser
```

How to update the site

- Edit `index.html` or replace images in `assets/images/`.
- Commit and push to the `main` branch — the GitHub Actions workflow will deploy the updated site.

Notes

- If you prefer SSH for pushing, add your public key to GitHub and switch the remote URL to the SSH form.
- To use a custom domain, add a `CNAME` file to the repository root and configure DNS accordingly.

Contact

- Email: josephfallahyondahsnr@gmail.com


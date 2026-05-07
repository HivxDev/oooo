# Heart — deployment notes

This project is a Vite + React app prepared for Netlify deployment.

Quick local commands:

```bash
npm install
npm run dev      # run local dev server
npm run build    # produce production-ready files in dist/
npm run test     # run tests
```

Netlify deployment (recommended):

1. Push your repo to GitHub (or GitLab/Bitbucket).
2. In Netlify, click "New site from Git" and connect your repo.
3. Set Build command: `npm run build` and Publish directory: `dist`.
4. Deploy — Netlify will build and publish your site.

Notes:
- `netlify.toml` and `public/_redirects` are included to support SPA routing.
- A GitHub Actions workflow is included at `.github/workflows/ci.yml` to run build and tests on push/PR.
- Consider adding Netlify environment variables under Site settings if you need secrets.

If you want, I can create a branch and open a PR with these changes and the CI workflow.

GitHub Actions Netlify deploy setup:

- Add repository secrets in GitHub: `NETLIFY_AUTH_TOKEN` (your Netlify personal access token) and `NETLIFY_SITE_ID` (site ID from Netlify site settings).
- The workflow `.github/workflows/deploy-netlify.yml` will run on pushes to `main` and deploy the `dist/` folder to Netlify.

To get the `NETLIFY_AUTH_TOKEN`: create a personal access token in your Netlify user settings. To get `NETLIFY_SITE_ID`: in your Netlify site settings, the Site ID is shown under "Site information".

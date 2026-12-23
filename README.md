# Roxen Dynamics — static site

Deploy this folder as-is.

```
site/
  index.html
  img/            (screenshots + logos)
```

## Vercel

**Option A — drag and drop**
1. Go to vercel.com/new
2. Drag this `site` folder onto the drop zone
3. Framework preset: **Other**. No build command, no output directory.
4. Deploy.

**Option B — Git**
1. Commit the contents of this folder at the repo root (`index.html` and `img/`).
2. Import the repo in Vercel, preset **Other**, leave build settings empty.
3. Deploy.

## Custom domain
Project → Settings → Domains → add `roxendynamics.com`. Vercel gives you the DNS
records to set at your registrar. The OG/JSON-LD metadata already points at
`https://www.roxendynamics.com`, so no code change is needed once the domain is live.

## Notes
- `index.html` is fully self-contained (fonts, CSS, runtime inlined). It only needs
  `img/` sitting beside it.
- The contact form does not submit yet. To make it work, either point the form at a
  Formspree endpoint (one attribute change) or add a Vercel serverless function at
  `api/contact.js` using Resend/SendGrid.

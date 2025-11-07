# Lendware Calculator — GitHub Pages

This folder is prepped for GitHub Pages with custom domain **calc.lendware.com**.

## Deploy
1) Create a repo (e.g., `lendware-calculator`).
2) Push these files (including the `CNAME` file).

```bash
git init
git branch -M main
git add .
git commit -m "Deploy Lendware calculator"
git remote add origin https://github.com/<YOUR_USER>/lendware-calculator.git
git push -u origin main
```

3) Repo → **Settings → Pages** → Source: `main` / `/root`.
4) Wait for SSL, then enable **Enforce HTTPS**.

DNS already handled by the `CNAME` file; ensure your DNS has:
- CNAME  `calc` → `<YOUR_USER>.github.io`

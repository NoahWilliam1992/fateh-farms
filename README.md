# Fateh Farms (fateh.farm)

Static one-page site for Fateh Farms, Sargodha Kinnow. No build step: `index.html` plus `assets/`.

## Edit
- **WhatsApp number:** `WA_NUMBER` near the top of the `<script>` in `index.html`.
- **Photos:** replace `assets/orchard.jpg`, `assets/crate.jpg`, `assets/kinnow-close.jpg`, keeping the same names (4:3, 4:3, 1:1).
- **Retail prices:** `PRICE` in the script. Wholesale price range: the `800` and `1300` in the `wholesale()` function.

## Deploy on Vercel
1. Push this repo to GitHub.
2. In Vercel: Add New, Project, import the repo. Framework preset: Other. Leave build and output settings empty.
3. Settings, Domains: add `fateh.farm` and `www.fateh.farm`.
4. In Namecheap, Advanced DNS: `A` record `@` to `76.76.21.21`, `CNAME` record `www` to `cname.vercel-dns.com` (use the values Vercel shows if they differ).

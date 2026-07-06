# UAE TrustCore Website

Static HTML website prepared for GitHub source control and free Cloudflare Pages hosting.

## Recommended deployment

### 1. Create the GitHub repository

Create a repository named `uae-trustcore-website`. A private repository is supported by Cloudflare Pages.

Upload these files to the root of the repository:

- `index.html`
- `favicon.svg`
- `og-image.png`
- `_headers`
- `.nojekyll`
- `.gitignore`

### 2. Connect GitHub to Cloudflare Pages

1. Sign in to Cloudflare.
2. Open **Workers & Pages**.
3. Select **Create application** > **Pages** > **Connect to Git**.
4. Authorize GitHub and select the repository.
5. Use these settings:
   - Production branch: `main`
   - Framework preset: `None`
   - Build command: `exit 0`
   - Build output directory: `.`
6. Select **Save and Deploy**.

Cloudflare will provide a free `*.pages.dev` address. Every push to `main` will automatically update the live site.

## Push from a local computer

```bash
git init
git add .
git commit -m "Initial UAE TrustCore website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/uae-trustcore-website.git
git push -u origin main
```

## Before publishing

1. Replace all client-logo and case-study placeholders with approved content.
2. Confirm the email address used by the contact buttons.
3. Update the canonical URL and Open Graph image URL in `index.html` after the final domain is known.
4. Add privacy and terms pages before enabling analytics or collecting personal information.

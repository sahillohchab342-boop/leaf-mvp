# Attaching Custom Domain (copy/paste steps)

## Option A — Vercel (recommended)
1. In Vercel dashboard -> Domains -> Add Domain -> enter your domain (e.g., app.yourdomain.com)
2. Vercel will show DNS records to add. At your DNS provider, add CNAME record:
   - Name: app
   - Type: CNAME
   - Value: cname.vercel-dns.com
3. Wait for verification. Vercel will provision SSL automatically.

## Option B — Netlify
1. Add domain in Netlify site settings -> Domain management -> Add custom domain
2. Netlify will provide DNS records (CNAME or ALIAS). Add accordingly.
3. Netlify provisions SSL automatically.

## If you want an apex domain (yourdomain.com)
- Use ALIAS/ANAME records if supported, or create `www` CNAME and set up redirect from apex to www.

## OAuth redirect URIs
When configuring Google OAuth, add redirect URI:
  - https://<your-domain>/api/auth/callback/google
Also for Vercel preview, add preview URL if you test in previews.

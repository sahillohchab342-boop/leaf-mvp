# Leaf — AI PDF App (MVP scaffold)

This repository is a **ready-to-deploy scaffold** for the Leaf AI PDF app with branding, PWA support, and placeholders for AI, OCR, OAuth, Stripe billing, and collaboration.

## What you get
- Next.js frontend scaffold with Tailwind configuration
- Branded assets (SVG logo, manifest)
- PWA manifest, robots.txt, sitemap
- API placeholders for upload and health check
- Deployment configs for Vercel / Netlify
- `.env.example` showing required keys and variables
- Detailed instructions below to finish deployment and go live

## Quick start (local)
1. Install deps: `npm install`
2. Start dev server: `npm run dev`
3. Open http://localhost:3000

## Required production configuration (you must provide keys)
Create a `.env.local` with following variables:
```
# AI provider (OpenAI, etc.)
OPENAI_API_KEY=sk-...

# OAuth (Google)
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...

# Stripe (for billing hooks)
STRIPE_SECRET_KEY=...

# Storage (S3)
S3_BUCKET=...
S3_REGION=...
S3_ACCESS_KEY_ID=...
S3_SECRET_ACCESS_KEY=...

# App domain (for canonical URLs & OAuth redirect)
APP_ORIGIN=https://preview.leaf.app
```

## Deploy (recommended: Vercel)
1. Push to GitHub
2. Import project into Vercel
3. Set environment variables in Vercel dashboard (use `.env.local` values)
4. Deploy — Vercel will build and provide a preview URL.
5. To attach a custom domain later, add it in Vercel and update DNS (CNAME to Vercel target).

## One-click domain readiness
This scaffold includes DNS-friendly canonical settings and `manifest.webmanifest` for PWA. You can attach any domain via Vercel/Netlify/DNS following their guides. See `domain-attach.md` for copy/paste DNS instructions.

## Next steps to finish MVP
- Implement S3 signed upload (server-side) and secure file storage.
- Wire AI calls (embeddings + LLM) and usage quota checks.
- Add OCR integration (Tesseract or 3rd-party OCR API) for scanned PDFs.
- Implement collaborative annotations (websocket server; e.g., Socket.IO)
- Implement Stripe billing (plans + usage enforcement)
- Add admin dashboard and analytics
- Convert placeholder icons to PNGs (192/512) and upload to `public/icons/`

## Notes
This scaffold provides a **complete, deployable front-end** and the essential scaffolding for backend tasks. It cannot by itself run AI/OCR/Stripe integrations until API keys are provided and the corresponding backend code is implemented.

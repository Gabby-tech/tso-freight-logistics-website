# TSO Freight & Logistics — Company Website

Marketing website for **TSO Freight & Logistics Ltd**, a freight and logistics company in Apapa, Lagos, Nigeria (sea, air and road freight, import/export, customs clearing support, haulage and warehousing).

**Live:** https://tsologistic.com.ng

## Client project

Designed and built by **Timilehin Shobande** for a client, from brand to deployment:

- Brand identity: logo (globe route + speed lanes mark), colour system (navy `#0B2545`, orange `#F26B1D`) and letterhead
- Responsive one-page website (desktop and mobile)
- Quote request form that opens a pre-filled WhatsApp message to the sales line (no backend required)
- Custom domain, business email and DNS setup (MX, SPF, DKIM, DMARC), with DNS managed on Cloudflare
- Hosted on Vercel with automatic deploys from `main`

## Tech

- Hand-written semantic HTML5 and CSS (flexbox and grid, no framework)
- Vanilla JavaScript for the quote form
- Inline SVG icons and illustration, so there are no image requests
- Accessibility: real form labels, visible focus states, AA colour contrast, 44px+ touch targets
- SEO basics: title, meta description, semantic headings

## Run locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Deploy

Deployed on Vercel. Every push to `main` publishes to production at tsologistic.com.ng (DNS on Cloudflare points the domain to Vercel).

---

© TSO Freight & Logistics Ltd. Content and brand belong to the client.

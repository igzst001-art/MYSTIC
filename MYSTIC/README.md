# MYSTIC — Cloudflare Pages starter

## Included
- Responsive Korean-first MYSTIC landing page
- Free one-card tarot draw (sample interpretations)
- Language selector for 12 languages (Korean, English, Japanese, Simplified Chinese, Vietnamese, Thai, Spanish, French, German, Indonesian, Portuguese, Russian)
- Premium Love Tarot product presentation (₩9,900) with payment intentionally disabled until a real payment provider is integrated

## Deploy to Cloudflare Pages
1. Unzip this project.
2. Create a GitHub repository and upload `index.html`, `styles.css`, and `app.js` to its root.
3. In Cloudflare Dashboard, open **Workers & Pages → Create → Pages → Connect to Git**.
4. Select the repository.
5. Framework preset: **None**. Build command: leave blank. Build output directory: `/` (or `.` if prompted).
6. Deploy. Cloudflare will provide a `*.pages.dev` preview URL.

## Important before launch
- The non-Korean translations currently fall back to English except Korean, English, Japanese, and Simplified Chinese copy. Complete professional translation review before marketing globally.
- Tarot content is illustrative, not a prediction.
- Payment is not live. Before accepting money, integrate a supported payment provider, verify payment server-side, handle refunds/webhooks, and protect paid reports behind verified entitlements.
- For Saju, use a tested calendar/solar-term calculation library for birth chart calculation; use AI only for interpretation.
- Add privacy policy, terms, refund policy, contact details, analytics consent as required, and review cross-border privacy/tax obligations.
- Do not put API keys or payment secrets in frontend files. Store secrets in Cloudflare environment variables.

# NINA – The Beauty Boutique (website)

Static site, no build step. Upload this folder to any HTTPS static host (Netlify, Vercel, GitHub Pages, cPanel).

- Replace https://YOUR-DOMAIN.com with the real domain (see SEO-GUIDE.md).
- Content to edit: top of the <script> in index.html (CFG, SV, REVIEWS, GL). The static copy of services/reviews/gallery/hours in the HTML is for search engines: edit both places when content changes.
- Booking form does not send anywhere: it shows a summary and asks the client to call. WhatsApp is off (CFG.whatsapp is empty).
- No admin panel or database.

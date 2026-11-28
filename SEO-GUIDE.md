# NINA – SEO / AEO / GEO guide (Lahore, Pakistan)

## 1. Go-live checklist (do these first)
1. Replace the placeholder domain everywhere: `grep -rl YOUR-DOMAIN.com . | xargs sed -i 's#https://YOUR-DOMAIN.com#https://your-real-domain#g'`
2. Upload the site over HTTPS. Confirm `/robots.txt`, `/sitemap.xml`, `/llms.txt` open in a browser.
3. Add the site in Google Search Console and Bing Webmaster Tools, submit `sitemap.xml`.
4. Test schema: Google Rich Results Test and validator.schema.org (BeautySalon + FAQPage are in index.html).
5. Link preview card: `assets/og-image.jpg` (1200x630, brand name + photo) is generated. Replace it with a salon-approved image if you like. After going live, test the card with Facebook Sharing Debugger (developers.facebook.com/tools/debug) and share the link in WhatsApp. WhatsApp caches previews: add `?v=2` to the link if you change the image later.

## 2. Ubersuggest research (location: Lahore, Punjab, Pakistan, id 1011082)
| Keyword | Monthly searches | SEO difficulty |
|---|---|---|
| salons in lahore | 1,600 | 19 |
| parlour lahore | 1,600 | 24 |
| beauty salon lahore | 720 | 19 |
| beauty parlor in lahore | 720 | 11 |
| salon in bahria town lahore | 480 | 13 |
| salon bahria town lahore | 140 | 13 |
| bridal makeup lahore | 40 | 15 |

Other relevant phrases seen in autocomplete (no volume shown): best salon in bahria town lahore, hair salon in bahria town lahore, parlour in bahria town lahore, ladies salon in bahria town lahore, party makeup price in lahore, makeup artist lahore, nina g salon bahria town lahore (brand search).
Difficulty is low (all under 25), so a well-optimised local page can compete. Figures are from Ubersuggest at the time of research and are estimates.

## 3. Where keywords are used on the page
- Title / meta description / H1 area: beauty salon, Bahria Town, Lahore.
- About + Services intro: "beauty salon and parlour in Sector C Commercial Area, Bahria Town, Lahore".
- FAQ (also in FAQPage schema): location, hours, services, makeup, booking, prices, rating. This targets AEO (answer engines, Google AI Overviews, voice).
- Image alt text: service + NINA + Bahria Town Lahore.
- Do NOT target competitor brand names.

## 4. Local SEO (biggest lever for Lahore)
- Claim and complete the Google Business Profile: same name, address, phone as the site (NAP must match exactly), hours (Tuesday closed), categories (Beauty salon + Hair salon, Nail salon, Makeup artist), services, real photos, website link.
- Ask happy clients for Google reviews; reply to every review. Keep the review link: https://maps.app.goo.gl/7mrquJZ4fYhmugC47
- Post updates/offers on the profile weekly; answer Q&A.
- List on Facebook, Instagram, Bing Places, Apple Business Connect and a few trusted Pakistani directories with identical NAP. Add real Instagram/Facebook URLs to the site (`CFG.social`) and to schema `sameAs`.

## 5. GEO (AI search: ChatGPT, Perplexity, Claude, Gemini)
- Services, reviews, hours and FAQ are present as static HTML, so crawlers that do not run JavaScript still read them.
- `robots.txt` allows major search and AI bots. `llms.txt` gives a plain summary of the business.
- Keep facts consistent everywhere (name, address, phone, hours). AI tools trust agreement across sources.
- Add owner-verified facts when available (founding year, team, price ranges): they make answers more specific.

## 6. Content ideas (needs owner info to be accurate)
Price guides (party makeup, hair colour), "how to prepare for bridal makeup", care guides for keratin/blowouts, each as its own page with FAQ. Add prices only if the salon confirms them.

## 7. Not done / needs the owner
- Real domain, real social URLs, real photos for facials, spa, brows, interiors, and the missing reviewer name.
- aggregateRating schema is not added because the review count is not shown on the page (Google requires schema to match visible content). Add it later with the verified count.
- Rankings cannot be guaranteed; allow weeks to months after launch and check Search Console and Ubersuggest rank tracking.

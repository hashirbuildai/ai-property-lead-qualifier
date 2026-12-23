# AI Property Lead Qualifier

Premium multi-page demo for real estate agencies in Pakistan (Lahore, Karachi, Islamabad).

- `/` agency home with featured properties and how it works
- `/properties` listings with filters; `/property/:id` individual pages (9 seeded properties)
- `/chat` full-screen button-led AI qualifier: buy/rent, type, city/area, budget, size, timeline, matching properties, site-visit booking, name and phone. Buyer confirmation shows +92 345 1811267. No scores/status are shown in chat.
- `/admin` hidden CRM (password `admin123`, no nav link): lead scores, serious badge, visit schedule, email log, filters, status changes, properties manager.

Data is a localStorage demo (labelled in admin/footer only).

## Serious-buyer EmailJS referral
When the silent score is 75+, the app emails buyer details to the demo manager inbox hashirbuildai@gmail.com via EmailJS. Set `EMAILJS.publicKey`, `serviceId` and `templateId` at the top of the script in `index.html`. Template variables: `to_email`, `buyer_name`, `phone`, `budget`, `area`, `city`, `property_type`, `intent`, `matched_property`, `visit_time`, `score`, `message`. If placeholders remain, a clearly labelled demo send is logged in `/admin` instead.

## Deploy
Static site. Cloudflare Workers & Pages: connect this repo, no build command, output directory `/`. `_redirects` provides SPA fallback.

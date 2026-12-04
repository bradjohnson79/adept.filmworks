# Adept Filmworks

Portfolio site for adeptfilmworks.com: AI-made promo images and short videos for local businesses in BC's Lower Mainland, and home of the Korri micro series.

Static site, a single `index.html` with no build step. Vercel deploys it from `main`.

## Visitor analytics

Vercel Web Analytics runs on the `adept-filmworks` project (Analytics tab in the Vercel dashboard). It is cookieless, so no consent banner is needed. The script loads at the end of `<head>` in `index.html` from `/_vercel/insights/script.js`.

The Pro plan's Web Analytics has no UTM reports unless the paid Plus add-on is on, so lead tracking uses custom events instead:

- Outreach links carry `?ref=<lead-code>&c=<industry>`, for example `https://adeptfilmworks.com/?ref=bk-0412&c=bakery#pkg-bk`. A visit with `ref` logs a `lead_visit` event with `ref` and `campaign`.
- Clicks on the email address, Copy, and the payment buttons log an `interest` event with `action` and `ref`.

`<lead-code>` is a short code per business (no names or emails), kept in the outreach log so a visit can be matched to a lead. `utm_content` and `utm_campaign` also work as fallbacks.

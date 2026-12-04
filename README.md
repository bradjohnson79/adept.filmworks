# Adept Filmworks

Portfolio site for adeptfilmworks.com: AI-made promo images and short videos for local businesses in BC's Lower Mainland, and home of the Korri micro series.

Static site, a single `index.html` with no build step. Vercel deploys it from `main`.

## Visitor analytics

Vercel Web Analytics is on for the `adept-filmworks` project (Analytics tab in the Vercel dashboard). It is cookieless, so no consent banner is needed. The script is loaded at the end of `<head>` in `index.html` from `/_vercel/insights/script.js`.

Outreach links carry UTM tags so visits from leads can be told apart:

```
https://adeptfilmworks.com/?utm_source=outreach&utm_medium=email&utm_campaign=<industry>&utm_content=<lead-code>#pkg-re
```

`<industry>` is a short slug such as `real-estate`, `bakery` or `fitness`. `<lead-code>` is a short code per business (no personal names or emails) and is kept in the outreach log so a visit can be matched to a lead.

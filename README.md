# Adept Filmworks

Portfolio site for adeptfilmworks.com: AI-made promo images and short videos for local businesses in BC's Lower Mainland, and home of the Korri micro series.

Static site, a single `index.html` with no build step. Vercel deploys it from `main`.

## Visit log

The site logs page views and "interest" clicks (email address, Copy, payment buttons) to the Adept hub with a small beacon (`https://adept-hub-anoint.vercel.app/api/visit`). Brad and Claude read them at https://adept-hub-anoint.vercel.app/visits. It is first-party and free: no cookies, and no IP addresses are stored.

Outreach links carry a lead code so visits from leads can be told apart:

```
https://adeptfilmworks.com/?ref=<lead-code>&c=<industry>#pkg-re
```

`<lead-code>` is a short code per business (no names or emails), kept in the outreach log. `<industry>` is a slug such as `real-estate`, `bakery` or `fitness`. The code is remembered for the rest of the browser session.

Open the site once with `?me=1` to stop logging your own visits on that browser (`?me=0` undoes it).

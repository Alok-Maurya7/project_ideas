# 50 Micro SaaS You Can Build Without Coding: sales site

Plain HTML, CSS and JavaScript. No build step, no dependencies.

## Project structure
```
site/
├── index.html            Sales landing page
├── thank-you/
│   └── index.html        Post-payment page (URL path: /thank-you/)
├── privacy.html          Privacy Policy (template: review before use)
├── terms.html            Terms and Conditions (template: review before use)
├── config.js             ★ THE ONLY FILE YOU EDIT (brand, price, payment URL, PDF URL, email)
├── main.js               Reads config.js, wires every button, nav, animations
├── styles.css            All styling
└── assets/               Real page images taken from your PDF (cover, contents, sample idea,
                          pricing/customers, roadmap, scorecard) + cover thumbnail
```

## Configure (config.js)
| Setting | What it controls |
|---|---|
| `BRAND_NAME` | Nav bar, footer, copyright |
| `PRODUCT_PRICE` | Number only, e.g. `"499"`. The site adds the ₹ sign everywhere |
| `PAYMENT_URL` | Your Instamojo link. **All** "Get This eBook" buttons use this |
| `EBOOK_DOWNLOAD_URL` | The PDF link. Used **only** by the button on `/thank-you/` |
| `SUPPORT_EMAIL` | Footer, legal pages and thank-you page |
| `REFUND_POLICY_URL` | Optional. Leave `""` and no Refund Policy link is shown |

While a value is still a `[PLACEHOLDER]`, the button shows a small message instead of going to a fake link.

## Run locally
```
cd site
python3 -m http.server 8000      # then open http://localhost:8000
```
(Or `npx serve`.) Opening `index.html` directly in a browser also works.

## Deploy
Any static host works: Netlify (drag the folder onto app.netlify.com/drop), Vercel, Cloudflare Pages,
GitHub Pages, or any web hosting via upload. Publish the contents of the `site/` folder as the site root.

## Instamojo redirect URL
Use: `https://YOUR-DOMAIN/thank-you/` (with the trailing slash, which works on every static host).
Enter it in the redirect / thank-you URL setting of your Instamojo payment link (the label can differ by account type).

## Security: please read
* **The thank-you page does not verify payment.** It is only a destination. Anyone who knows the URL can open it
  and see the download button.
* A public PDF link can be shared with anyone. If that matters, use one of these instead of a plain public URL:
  1. A delivery method provided by your payment platform (check what Instamojo offers for digital products).
  2. A small server-side function that receives the payment confirmation (webhook) or checks the payment ID
     with the gateway's API using your secret key, then issues an expiring signed link (S3 / Cloudflare R2 / similar).
  Never put gateway secret keys in this frontend.
* Do not store the PDF inside this site's folder if you want it protected.
* `privacy.html` and `terms.html` are templates, not legal advice. Edit them to match your business.

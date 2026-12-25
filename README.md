# RedactInfoFromDoc.com

## Architecture
| Part | Where it runs |
|---|---|
| Open, draw, flatten, export | Browser only (PDF.js, canvas, jsPDF, MuPDF.js) |
| Page hosting | GitHub Pages (static) |
| Checkout, license keys, expiry | Lemon Squeezy |
| Login check | Browser calls the Lemon Squeezy License API |
| 5 files a day | localStorage, soft limit |

- PDF export uses MuPDF.js to delete text and image pixels under the boxes; the rest stays selectable. MuPDF.js is AGPL-3.0: publish your site source under AGPL or buy a commercial license from Artifex. Images are flattened.
- A file counts against the limit on its first download, not on upload.
- Limits and Pro status are **not tamper-proof**. Anyone can edit static JavaScript. The API confirms that a key is genuine; it can't protect the code.
- Offline, a logged-in user keeps Pro until the cached expiry date. The libraries still need to load from CDNs, so this is not a fully offline app. That is why the badge says "Files stay on your device".

## 1. Lemon Squeezy
Create four **single-payment** products with license keys enabled:

| Price | License length | Activation limit |
|---|---|---|
| $5 | 1 month | 3 |
| $25 | 6 months | 3 |
| $49 | 2 years | 3 |
| $99 | Unlimited | 3 |

These don't auto-renew; the buyer purchases again. Logging out frees an activation. If someone clears browser data, deactivate the old instance in your dashboard.

Then edit `CONFIG` at the top of the script in `index.html`: store ID, four variant IDs, four checkout URLs and your donation link. **Never put your Lemon Squeezy API key in the page.**

## 2. Check CORS before launch
I haven't confirmed that the License API accepts browser requests from your domain, and some developers report CORS errors. Test a login on the live site with a test-mode key. If the console shows a CORS error, deploy this free Cloudflare Worker and set `CONFIG.api` to its URL followed by `/`:

```js
export default {
  async fetch(req) {
    const cors = {'Access-Control-Allow-Origin':'https://redactinfofromdoc.com'};
    const action = new URL(req.url).pathname.slice(1);
    if (req.method !== 'POST' || !['validate','activate','deactivate'].includes(action))
      return new Response(null, {status:404, headers:cors});
    const r = await fetch('https://api.lemonsqueezy.com/v1/licenses/' + action, {
      method:'POST', body:await req.text(),
      headers:{Accept:'application/json','Content-Type':'application/x-www-form-urlencoded'}
    });
    return new Response(r.body, {status:r.status, headers:{...cors,'Content-Type':'application/json'}});
  }
};
```

## 3. Deploy
1. Put `index.html` in a GitHub repo, then Settings → Pages → deploy from `main`.
2. Enter `redactinfofromdoc.com` as the custom domain.
3. At your DNS host, add A records for `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`. Add a CNAME for `www` to `YOURUSER.github.io`.
4. Turn on Enforce HTTPS.

## 4. Test
- [ ] Valid key and email (also with capitals and spaces in the email): Pro appears, ads hide.
- [ ] Wrong email, or a key from another product: rejected.
- [ ] Expired key (expire a test key in the dashboard): free plan and renewal message.
- [ ] Lifetime key: stays active after reload.
- [ ] Sixth file of the day: pricing window opens.
- [ ] Portrait, landscape and rotated PDF pages keep their size.
- [ ] Password-protected PDF and `.docx`: clear error.
- [ ] Drag boxes on a phone and a high-resolution screen; they land where drawn.
- [ ] Open the export in Chrome, Preview and Acrobat: uncovered text is selectable, searching for covered words finds nothing.

## Ads
Put AdSense code inside `#ad-top` and `#ad-bottom`. Ad scripts run on the same page as the user's document and could read it, which weakens your privacy promise. CSS also only hides ads from Pro users; better to load the AdSense script from JavaScript only when the user is not Pro. Add a privacy policy and consent notice first.

## Not included yet
The `/pdf.html`, `/image.html` and `/bank-statement.html` landing pages.

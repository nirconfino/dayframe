# Meta ads practice — waitlist landing page

A three-page static site built to be the destination of a real Meta (Facebook/Instagram) ad
campaign, so you can practice running ads and watch the traffic arrive.

```
index.html     hero + email capture, Meta Pixel, UTM capture, debug panel
thanks.html    post-signup page — fires CompleteRegistration (your conversion event)
privacy.html   privacy notice (Meta's reviewers like seeing one)
```

---

## 1. Fill in the config (2 minutes)

Open `index.html`, edit the block at the top:

```js
window.CONFIG = {
  pixelId:    '',   // from step 3 below — REQUIRED for tracking
  formspreeId:'',   // optional, so signups actually reach your inbox
  goatcounter:'',   // optional, a traffic counter independent of Meta
  brand:      'Dayframe'
};
```

Then put the **same `pixelId`** into `thanks.html` (its config block is near the top too).

`brand` renames the site everywhere. Rewrite the headline and the three cards in `index.html`
to whatever you want to pretend to sell — it just needs to look like a real page.

---

## 2. Create the Facebook Page  ← you cannot skip this

**A personal Facebook profile cannot run ads.** You need a Page.

1. facebook.com → menu → **Pages** → **Create new Page**
2. Name it after your `brand`, pick any category, add a profile image
3. Done. It can have zero followers; that is fine.

Then create a business portfolio at **business.facebook.com** and add:
- the Page you just made
- an **ad account** (Settings → Ad accounts → Add → Create new, set your currency & timezone —
  *these cannot be changed later*)
- a payment method (Billing → Payment settings)

---

## 3. Create the Pixel and get its ID

1. **business.facebook.com → Events Manager → Connect data sources → Web**
2. Name it, pick **Meta Pixel / install code manually**
3. Copy the **Dataset ID** — a ~15-16 digit number. That is your `pixelId`.
4. Paste it into `index.html` *and* `thanks.html`.

---

## 4. Deploy to GitHub Pages

```bash
cd ~/meta-ads-practice
gh auth login                       # browser flow, pick SSH
gh repo create dayframe --public --source=. --remote=origin --push
gh api -X POST repos/:owner/dayframe/pages -f 'source[branch]=main' -f 'source[path]=/'
```

Live about a minute later at **https://<your-username>.github.io/dayframe/**

To redeploy after an edit: `git add -A && git commit -m "update" && git push`

---

## 5. Verify the pixel actually fires

1. Install the **Meta Pixel Helper** Chrome extension
2. Open your live URL — the icon should show `PageView`
3. Submit the form — you should see `Lead`, then `CompleteRegistration` on the thanks page
4. Cross-check in **Events Manager → your dataset → Test events**

Also open `https://<your-username>.github.io/dayframe/?debug=1` — a panel appears
bottom-right showing the pixel status, every UTM parameter received, and the events fired.
This is your quickest "did the traffic arrive and was it tagged correctly" check.

---

## 6. Launch on minimum budget

**Ads Manager → Create**

| Setting | Use | Why |
|---|---|---|
| Objective | **Traffic** | Cheapest clicks. Conversion objectives need ~50 events/week to train — impossible on a small budget. |
| Conversion location | **Website** | |
| Performance goal | **Maximise link clicks** | "Landing page views" costs more and needs pixel volume. |
| Budget | **Lifetime, $10, with a start and end date** | A lifetime budget with an end date is a hard ceiling. A daily budget with no end date is how people accidentally spend $200. |
| Schedule | 5 days | ~$2/day. |
| Audience | One country, age 18-65, no interests | Narrow targeting on a tiny budget just raises your CPM. |
| Placements | **Advantage+ (automatic)** | Lets Meta buy the cheapest inventory. |
| Creative | 1 image, 3 headline variations | |

Meta's floor is roughly **$1/day** for impression-billed ad sets, so $2/day is comfortably
above it. Expect ad review to take up to 24 hours.

**Put this in the ad's URL parameters field** (Ad level → Tracking → URL parameters):

```
utm_source=facebook&utm_medium=paid&utm_campaign={{campaign.name}}&utm_content={{ad.name}}&utm_term={{adset.name}}
```

Meta fills those `{{...}}` placeholders in automatically. The debug panel will show you
exactly which ad sent each visitor.

---

## 7. Where to actually read the traffic

| Source | Shows you | Lag |
|---|---|---|
| **Ads Manager** | spend, impressions, CPM, link clicks, CPC | ~15 min |
| **Events Manager → your dataset** | PageView / ViewContent / Lead / CompleteRegistration | ~5 min |
| **`?debug=1` on your page** | UTMs + pixel state for *your own* visit | instant |
| **GoatCounter** (if configured) | raw pageviews, unfiltered by Meta | ~1 min |
| **localStorage `lastSignup`** | the most recent signup payload in your own browser | instant |

Numbers will not match across these. Ad blockers and iOS App Tracking Transparency cost the
pixel roughly 15-30% of events, so GoatCounter will almost always report more visits than Meta
reports landing page views. That gap is normal and worth seeing for yourself — it is one of the
more useful things this exercise teaches.

---

## Things that will trip you up

- **Ad rejected.** Usually thin landing pages or a mismatch between ad copy and page. This page
  has real content and a privacy policy, which helps.
- **"Pixel inactive."** It only activates after it receives real traffic. Visit your own page first.
- **Spending limits.** New ad accounts have a low billing threshold (~$25). You are charged when
  you hit it, not at the end of the campaign.
- **Currency and timezone are permanent** on an ad account. Get them right at creation.
- **Learning phase** will say "limited" on a small budget. Expected. Ignore it.

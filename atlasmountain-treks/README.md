# AtlasMountain Treks — Premium Website (80)

Roman Urdu guide: ye Imlil, Morocco (High Atlas / Toubkal area) ki premium
trekking website hai. Browser mein `index.html` kholo — pehle pinned
scroll-zoom hero aayega (scroll karne par tasveer zoom aur headline fade
hota hai), phir marquee strip, phir asal interactive **Trek Builder**.

## Kya kya hai

- **Trek Builder (interactive core):** 6 routes chunno (Imlil Day Hike,
  Toubkal Summit, Azzaden Valley, Berber Villages Trail, Imlil Waterfalls
  Walk, High Atlas Passes), days stepper (1–7), persons stepper (1–12),
  add-ons toggle (mule support, private guide upgrade, packed lunch,
  riad night), start date picker aur naam. Total live banta hai:
  `route rate (MAD/person/day) x days x persons + add-ons`.
  Difficulty, total distance aur high point summary card mein live badalte
  hain; helper text days/persons/route ke hisaab se badalta hai (maslan
  Toubkal 1 din par warning).
- **Routes rail:** baray cards asal tasveeron ke saath, drag/swipe + arrows,
  difficulty filter chips (Easy / Moderate / Challenging), har card par
  Select button jo builder mein wahi route laga deta hai.
- **Drawer:** "My Trek" button se slide-over summary khulta hai — selected
  trek, add-ons, days/persons steppers aur total; badge live update hota
  hai, har action par toast aata hai.
- **Booking:** WhatsApp button 923012481127 par poori trek detail bhejta
  hai. Saaf note hai ke booking operator confirm karega; saari prices
  **demo prices (MAD)** label ke saath hain.
- **Design:** bold earthy dark base, cream text, sirf ek accent rang
  (rust orange), heavy display + italic serif mixed typography,
  letterspaced eyebrows, sticky nav scroll par shrink/blur, bara
  typographic footer (email aibcsuleman2105@gmail.com), scroll reveal,
  mobile responsive, reduced-motion support. Emoji bilkul nahi.

## Tasveerein

8 asal tasveerein `assets/` mein hain: `hero.jpg` (1600px), aur cards ke
liye 900px par compress (JPEG quality ~75): `imlil.jpg`, `toubkal.jpg`
(summit sunrise), `azzaden.jpg` (green valley), `villages.jpg` (Aroumd),
`waterfall.jpg` (Imlil waterfalls), `passes.jpg` (Tizi n'Toubkal),
`village.jpg` (Imlil village, story section).

Note: banate waqt `/opt/hatch/bin/image-search` CLI baar baar khaali
exit 1 de raha tha, is liye tasveerein Wikimedia Commons se li gayi hain
(High Atlas / Imlil / Toubkal ki asal Creative Commons photos), har URL
ko cross-origin referer ke saath `curl -I` preflight (200, image/jpeg)
karke download kiya gaya. Publish se pehle har photo ka Commons credit
page par author/license check kar lena.

## Files

- `index.html` — page structure
- `styles.css` — design system
- `app.js` — routes/add-ons data, builder logic, rail, drawer, WhatsApp
- `assets/` — 8 tasveerein
- Rates ya routes badalne hon to `app.js` ke `ROUTES` aur `ADDONS` edit karo.

## Sachai wali baat

Ye demo storefront hai: real booking, payment, guide availability aur
orders database ke liye backend/hosting chahiye. Abhi booking sirf
WhatsApp message banti hai, operator confirm karega. Publish nahi ki gayi.

# LotusSpa Retreat — Spa & Wellness, Chiang Mai (Premium)

Roman Urdu guide: ye premium website hai — vibrant lekin calm design (gehra sabz + cream,
ek lotus-pink accent), English UI, prices THB mein aur har jagah **demo prices** ka label.

Browser mein `index.html` kholo.

## Khaas baatein
- Upar **pinned hero** hai: full-screen asal spa tasveer, scroll karne par camera zoom hota
  hai aur headline fade ho jata hai. Mixed typography: heavy display + italic serif.
- **Treatments rail**: 8 treatments asal tasveeron ke saath (Thai massage, aromatherapy,
  deep back & shoulder, hot stone, foot reflexology, couples suite, facial, body scrub).
  Drag ya arrows se scroll karo; filters hain — All / Massage / Rituals / Skin & Glow.
  Card par hover zoom hota hai, "Build with this" seedha builder mein select kar deta hai.
- **Spa Package Builder (interactive core)**: treatment chunno, duration 60/90/120 min
  (90 = 1.4×, 120 = 1.8× price, round 10), extras add karo (warm herbal compress ฿350,
  herbal foot soak ฿250, express lotus facial ฿690 — per guest), guests 1–6, date aur
  time slot chunno. Side par **live booking summary card** hai: tasveer, lines, per-guest
  aur total THB live badalta hai, helper text halat ke hisab se badalta hai, progress bar
  bharta hai. Treatment + date + time hon tab hi "Add package" button chalta hai.
- **Booking bag drawer**: right side se slide hota hai, quantity steppers, remove, live
  total, nav badge aur toast. Booking **WhatsApp 923012481127** par jati hai; saaf note hai
  ke confirm spa reply karke karega, page par koi charge nahi.
- Marquee strip, story + gallery (asal tasveerein), bara typographic footer, footer mein
  email **aibcsuleman2105@gmail.com**.
- Sticky nav scroll par shrink + blur, mobile responsive, reduced-motion support,
  below-fold tasveerein lazy load, sab assets compress (max 1200px, har file 250KB se kam).
- Emoji bilkul nahi. Prices badalni hon to `app.js` ke `TREATMENTS` / `EXTRAS` mein edit karo
  (purani `data.js` hata di gayi hai).

## Ehtiyat / note
- Ye demo storefront hai: real booking, payment aur availability ke liye backend/hosting
  chahiye. Prices demo hain, asal spa ki prices nahi.
- Tasveerein Pexels se li gayi asal photos hain (image-search CLI is waqt jawab nahi de
  raha tha, is liye preflight check karke download ki gayin), `assets/` mein local hain.
- Kisi real brand ka naam/logo/design copy nahi kiya gaya.

## Files
- `index.html` — page structure
- `styles.css` — poora premium design
- `app.js` — builder, rail, filters, booking bag, hero zoom (sab data isi mein hai)
- `assets/*.jpg` — 13 asal tasveerein

## Chalana
Koi build step nahi. Folder mein `python3 -m http.server` chalao ya `index.html` browser mein kholo.

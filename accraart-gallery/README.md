# AccraArt Gallery — Premium Website (Accra, Ghana)

Roman Urdu guide: ye Accra ki ek art gallery ki premium demo website hai. Prices GHS
(Ghana cedi) mein hain aur saaf taur par demo prices likha hai. Design bold aur earthy
hai — gehra brown base, cream text, sirf ek terracotta accent rang. Emoji bilkul nahi,
saari tasveerein asal photos hain jo `assets/` folder mein local rakhi hain.

## Kya kya hai is website mein

- **Pinned scroll-zoom hero** — full-screen gallery photo, scroll karne par camera zoom
  hota hai aur headline fade ho jati hai.
- **Art Gift Builder (interactive core)** — 9 artworks mein se 4 tak choose karo, frame
  (no frame / natural wood / black gallery / brass edge, per piece price), wrap
  (kraft / cloth / gift box) aur haath se likha jane wala card message (120 characters).
  Live count, helper text jo halat ke hisab se badalta hai, progress bar aur live total
  GHS mein. "Add gift to basket" se poora gift basket drawer mein chala jata hai.
- **Works rail** — paintings, sculpture aur textiles ke filters, drag + arrow buttons,
  baray cards asal tasveer ke saath; "+" dabane se single piece basket mein add hota hai.
- **Basket drawer** — quantity stepper (+ / −), remove, live total, badge par count,
  toast message har action par. Order WhatsApp **923012481127** par jata hai.
- **Private viewing form** — naam, date, time, guests; live summary card aur WhatsApp
  par request. Saaf note hai ke confirm gallery karegi.
- Marquee strip, sticky nav jo scroll par shrink/blur hoti hai, scroll reveal,
  bara typographic footer, footer mein email **aibcsuleman2105@gmail.com**.
- Mobile-first responsive, `prefers-reduced-motion` support, below-fold tasveerein
  lazy load hoti hain.

## Files

- `index.html` — page ka structure
- `styles.css` — saara design (mobile-first)
- `app.js` — artworks ka data, gift builder, rail, basket, WhatsApp order
- `assets/` — compressed asal photos (hero, studio, room + har artwork ki apni tasveer)

## Data badalna ho to

`app.js` ke shuru mein `WORKS` list hai — naam, artist, category (`painting` /
`sculpture` / `textile`), description, price (GHS) aur tasveer ka path wahan se badlo.
Frame aur wrap ki prices `FRAMES` aur `WRAPS` mein hain. Nayi tasveer `assets/` mein
rakh kar usi naam ka path likh do.

## Limits / sachai

- Ye demo storefront hai: real online payment, login ya orders database nahi hai —
  us ke liye backend/hosting chahiye. Order WhatsApp par jata hai aur gallery confirm
  karti hai.
- Prices demo hain, asal gallery ki prices nahi. Artist ke naam bhi demo hain.
- Basket sirf isi page session mein rehta hai; page refresh karne par khali ho jata hai.
- Tasveerein web se li gayi asal photos hain; asal business ke liye apni photos lagana
  behtar hoga taake har artwork bilkul waisa hi dikhe jaisa becha ja raha hai.

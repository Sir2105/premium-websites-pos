# CapeTown Coffee — premium website (63)

Roman Urdu guide: ye Cape Town (South Africa) ki coffee roastery website hai, prices ZAR (Rand) mein hain
aur demo prices ka label saaf laga hai. Browser mein `index.html` kholo.

## Kya kya hai
- Full-screen hero tasveer jo scroll par zoom hoti hai (pinned scroll-zoom), headline fade hoti hai.
- Marquee strip, sticky nav jo scroll par choti/blur ho jati hai, bag badge ke saath.
- 8 coffee blends ki horizontal rail — drag, swipe ya arrows se chalti hai, har blend ki asal tasveer,
  roast level, taste notes aur 250g price ke saath. "Add bag" se cart mein jata hai.
- Subscription builder: blend, bag size (250g / 500g / 1kg), frequency (weekly / monthly) aur grind
  (whole bean / espresso / filter / plunger) chuno — per delivery aur per month total ZAR mein live
  badalta hai, helper text aur per-cup cost bhi halat ke hisab se badalte hain. Subscriber ko 10% off.
- Cart drawer quantity steppers aur total ke saath, toast messages, order form live summary ke saath.
- Order WhatsApp 923012481127 par jata hai; footer mein email aibcsuleman2105@gmail.com hai.
- Mobile responsive hai, reduced-motion setting ka ehtaram karta hai, emoji istemal nahi hue.

## Data badalna ho to
`app.js` ke shuru mein `BLENDS` list hai — naam, notes, roast, description, price (ZAR, 250g) aur
tasveer wahan se badlo. Tasveerein `assets/` folder mein hain (hero.jpg, blend1–8.jpg, story.jpg,
gallery1–3.jpg, cafe.jpg).

## Note
Ye demo storefront hai — real login, payment ya orders database nahi hai; order WhatsApp par jata hai
aur final total business confirm karta hai. Kisi real brand ka naam/logo copy nahi kiya gaya.

# BangkokBazaar — Thai Street-Food Market (Premium Rebuild)

Roman Urdu guide: ye 42 number website hai, Bangkok ki Thai street-food market,
prices Thai baht (THB) mein hain aur saari prices **demo prices** hain (site par
label bhi laga hai). UI English mein hai, headings mein Thai lafz (jaise
ตลาดกลางคืน = night market) touch ke tor par hain.

## Kholna kaise hai
Browser mein `index.html` kholo — koi server ya install nahi chahiye.
Files: `index.html`, `styles.css`, `app.js`, `assets/` (14 asal tasveerein).

## Khaas features
- **Pinned scroll-zoom hero:** full-screen night-market tasveer, scroll par
  camera zoom hota hai aur headline fade ho jati hai.
- **Hamper Builder (interactive core):** 12 dishes, 4 categories (Noodles &
  Rice, Grill & Skewers, Curries & Soups, Sweets & Drinks) ke filters ke saath.
  Item add/remove karo to woven hamper ki tasveerein bharti jati hain, live
  counter (0/10), helper text halat ke hisab se badalta hai, total THB mein
  live update hota hai. Hamper ki capacity 10 items hai.
- **Stall rail:** baray cards asal tasveeron ke saath, drag + arrows, category
  chips se filter.
- **Cart drawer:** side se slide hota hai, quantity steppers, total, khaali
  karne ka button. Nav par badge count dikhata hai, har add par toast aata hai.
- **Order:** WhatsApp 923012481127 par poori hamper list + total jata hai.
  Pickup form (naam, time, notes) live summary card ke saath wahi WhatsApp
  message banata hai. Footer email: aibcsuleman2105@gmail.com.
- Sticky nav scroll par shrink/blur, marquee strip, mobile responsive,
  reduced-motion support.

## Limits
- Ye front-end demo hai: koi backend nahi, order sirf WhatsApp message hai,
  payment pickup par market khud confirm karega.
- Prices demo hain; asal market se confirm karna hoga.
- Tasveerein web se li gayi asal food/market photos hain (compress ki hui,
  har file 300KB se kam); publish se pehle rights confirm kar lena behtar hai.

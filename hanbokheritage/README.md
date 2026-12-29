# HanbokHeritage — Premium Website (50)

Seoul mein traditional Korean hanbok rental ki premium website. English UI, qeematein KRW (₩) mein, vibrant elegant design (gehra plum base, cream text, ek crimson accent).

## Kya kya hai
- Full-screen pinned hero: asal hanbok tasveer, scroll par camera zoom, headline fade.
- Collection rail: drag + arrows, filters (Women / Men / Premium), 10 hanbok styles asal tasveeron ke saath. Style par click karne se woh rental builder mein load ho jata hai.
- **Rental Builder (interactive core):** style, size (S/M/L/XL), duration (2 hours / 4 hours ×1.6 / full day ×2.4), date, persons stepper, extras (hair styling ₩15,000/person, photo session ₩80,000/booking, accessories ₩8,000/person). Live total KRW mein, helper text halat ke hisab se badalta hai, summary card saath saath update hota hai.
- Booking drawer: poora summary, naam ka field, WhatsApp par confirm (923012481127). Badge persons ki tadaad dikhata hai, har action par toast aata hai.
- Marquee strip, sticky nav (scroll par shrink/blur), bara typographic footer, email aibcsuleman2105@gmail.com.
- Demo prices har jagah saaf label ke saath — asal booking shop confirm karegi, online payment nahi.
- Mobile responsive, reduced-motion support, neeche wali tasveerein lazy load.

## Tasveerein
Asal tasveerein Wikimedia Commons se li gayin (image-search CLI is waqt jawab nahi de raha tha), download se pehle cross-origin referer preflight check kiya gaya. Sab `assets/` mein compress hain (max 1200px, quality ~75, har ek 250KB se kam). Emoji bilkul nahi.

## Chalana
`index.html` browser mein kholo, ya folder mein `python3 -m http.server` chala kar localhost par dekho. Koi build step nahi.

## Tests
- `node --check app.js` pass.
- HTTP 200: index, CSS, JS aur tamam 13 assets.
- Rental builder click flow (jsdom): style + duration + persons + extras badal kar total verify kiya gaya.

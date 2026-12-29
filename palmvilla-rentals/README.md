# 36 — PalmVilla Rentals (Dubai Luxury Villa Rentals)

Premium dobara banayi gayi website. Dubai ki luxury villas, AED demo prices,
English UI aur headings mein halka Arabic decorative touch (أهلاً وسهلاً، فيلا فاخرة).

## Khaas features
- Pinned scroll-zoom hero: full-screen asal Palm Jumeirah pool villa tasveer,
  scroll par zoom + headline fade.
- Mixed typography: heavy display (Archivo) + italic serif (Playfair) + Inter,
  luxury dark palette, sirf ek gold accent rang.
- Marquee strip, sticky nav jo scroll par shrink/blur hoti hai, scroll reveal,
  bara typographic footer, mobile responsive, reduced-motion support.
- Asal tasveerein (13) `assets/` mein, compress ki hui (hero 1600px, cards 900px,
  webp quality ~75). Har villa card ki tasveer alag, emoji bilkul nahi.

## Interactive core — Villa Booking Builder
- Villa select (list ya rail card se), check-in/check-out date, guests stepper
  (har villa ki max capacity tak).
- Extras toggle: Private chef (AED 1,800/night), Yacht hour (AED 2,500),
  Airport transfer (AED 450).
- Live total: nights × rate + extras; 7+ nights par 10% weekly saving khud lagti hai.
- Helper text halat se badalta hai (ghalat date, weekly saving tak kitni nights,
  extras suggestion), summary card aur booking drawer dono live update.
- Villa rail drag + arrows, 8 cards Select button ke saath, nav badge, toast.
- Reserve button WhatsApp 923012481127 par poori booking message bhejta hai.
  Footer email: aibcsuleman2105@gmail.com. Prices demo label ke saath hain.

## Files
- `index.html`, `styles.css`, `app.js`, `assets/*.webp` (13 tasveerein)

## Chalana
Folder mein `python3 -m http.server` chala kar browser mein kholein,
ya `index.html` seedha khol lein. Koi backend nahi — booking WhatsApp se jaati hai,
confirm business khud karega.

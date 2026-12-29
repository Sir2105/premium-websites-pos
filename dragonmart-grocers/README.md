# DragonMart Grocers — Asian Supermarket, Karachi

Premium rebuild (28 Dec 2026) PREMIUM-STANDARD ke mutabiq.

## Kya hai
- Full-screen pinned scroll-zoom hero asal grocery/market tasveer ke saath.
- **Basket Builder (weight ke hisab se):** har item 250g / 500g / 1kg / 5kg options, per-kg rate se price live calculate hoti hai (maslan Basmati Rs. 420/kg → 250g Rs. 105, 5kg Rs. 2,100).
- Basket mein add karne par kul weight aur total PKR live update, Rs. 2,000 par free delivery progress bar aur helper text badalta hai.
- Product rail drag + arrows, category filters (Rice & Grains, Spices, Noodles & Sauces, Tea & Snacks) — 16 items, har item ki asal tasveer usi item jaisi.
- Cart drawer quantity steppers, total weight + total ke saath; toast aur basket badge.
- Marquee strip, sticky nav (scroll par shrink/blur), bara typographic footer.
- Order WhatsApp 923012481127 par jata hai (basket, weight, delivery, grand total ke saath); email aibcsuleman2105@gmail.com footer mein.
- Sab prices par **demo prices** label hai. English UI, PKR prices, ek accent rang (chilli red), mixed typography (heavy Archivo + italic Playfair).
- Mobile responsive, reduced-motion support, below-fold tasveerein lazy load.

## Files
- `index.html`, `styles.css`, `app.js`, `assets/` (compressed tasveerein, max ~1200px).

## Chalana
Folder mein `python3 -m http.server` chala kar browser mein kholen, ya `index.html` direct kholen.

## Tasveerein
Asal tasveerein Wikimedia Commons se li gayin (image-search CLI is waqt jawab nahi de raha tha), download se pehle cross-origin referer preflight (`curl -fsSLI`) check kiya gaya. Sab `assets/` mein compress hain (max 1200px, quality ~75, har ek 250KB se kam). Emoji bilkul nahi.

## Note
Ye demo website hai — asal order store WhatsApp par confirm karega. Publish nahi kiya gaya.

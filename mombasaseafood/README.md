# MombasaSeafood — Premium Website (Mombasa, Kenya)

Roman Urdu guide: ye Mombasa ke seafood restaurant ki premium demo website hai, prices
KES (Kenyan Shilling) mein hain aur saaf taur par demo prices likha hai.

## Kya kya hai
- **Pinned scroll-zoom hero:** scroll karne par hero photo zoom hoti hai, headline fade hota hai.
- **Platter Builder (interactive core):** lobster, prawns, crab, snapper, tuna, octopus,
  calamari aur oysters ko 0.25 kg ke steps mein chunein. Plate visual, total weight,
  helper text (kitne logon ke liye kaafi hai) aur live price KES mein badalta rehta hai.
  Kam az kam 0.5 kg, zyada se zyada 4 kg per platter. Cooking style bhi chuna ja sakta hai
  (Charcoal & lime, Garlic butter, Coconut curry, Tamarind chilli).
- **Menu rail:** drag ya arrows se scroll, filters (All / Charcoal grill / Coconut & curry /
  Starters), har dish order drawer mein add hoti hai.
- **Order drawer:** quantity steppers, live total, order WhatsApp 923012481127 par jata hai.
- **Reservation form:** naam, date, time, guests ke sath live summary card, request
  WhatsApp par jati hai; confirm restaurant karega.
- Marquee strip, sticky nav (scroll par shrink/blur), scroll reveal, toast + badge,
  mobile responsive, reduced-motion support, lazy images.
- Footer email: aibcsuleman2105@gmail.com

## Files
- `index.html` — page structure
- `styles.css` — bold earthy design (garam kaala base, cream text, ek ember-orange accent)
- `app.js` — platter builder, menu, drawer, reservation, hero zoom ka saara logic
- `assets/` — asal tasveerein (image-search se, compress karke local)

## Prices / data badalna
`app.js` mein `CATCHES` (per-kg prices) aur `DISHES` (menu prices) edit karein.
Ye demo prices hain; asal order par restaurant final price confirm karega.

## Limits
- Ye front-end demo hai: real login, payment aur orders database ke liye backend/hosting chahiye.
- Order aur reservation WhatsApp message ke zariye jate hain, koi online payment nahi hoti.
- Kisi real brand ka naam, logo ya design copy nahi kiya gaya.

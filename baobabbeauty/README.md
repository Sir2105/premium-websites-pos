# BaobabBeauty — Premium Website (Dakar)

Dakar, Senegal ki natural cosmetics ki premium demo website. Design bold earthy hai:
gehra bark-brown base, cream text, sirf ek terracotta accent, heavy serif headings
(Fraunces 900) italic serif emotional word ke saath, body Inter. Mobile-first banayi gayi hai.

## Khaas baatein
- Pinned scroll-zoom hero asal tasveer ke saath, headline scroll par fade
- Marquee strip (baobab oil, shea, bissap, moringa, black soap)
- **Routine Builder (interactive core):** 4 steps — Cleanse, Tone, Treat, Nourish —
  har step mein 2 products, ek chunno to agla step khud khul jata hai; live ring counter
  (0/4), progress bar, halat se badalta helper text, live total XOF mein, chuni hui
  routine ki list; kam az kam 2 steps par "Add routine to bag" active hota hai
- Shop rail: drag + arrows, filters (All / Face / Body / Hair), 9 products asal
  tasveeron ke saath, har card par XOF demo price saaf label
- Cart drawer: quantity steppers, remove, live total, toast, nav badge bump
- Order form live summary card ke saath (bag items + total + naam/area/method live),
  order WhatsApp 923012481127 par jati hai, saaf note ke order tab confirm hoga
  jab shop reply kare
- Story section (baobab tree + atelier tasveerein), bara typographic footer,
  footer mein email aibcsuleman2105@gmail.com
- Sticky nav scroll par shrink + blur, scroll reveal, mobile responsive,
  reduced-motion support, below-fold tasveerein lazy

## Files
- `index.html` — page ka structure
- `styles.css` — poora design (mobile-first)
- `app.js` — products data, routine builder, rail, drawer, order logic
- `assets/` — 12 asal tasveerein (hero sacred baobab Senegal, shea, black soap,
  lalo powder, hibiscus, aloe, oil, moringa, coconut copra, coffee, cooperative),
  har ek dekh kar product se match ki gayi, compress ki hui (hero ~360KB, baqi <235KB).
  Note: rebuild ke waqt image-search CLI is session mein baar baar fail hua (exit 1,
  khaali output), is liye tasveerein Wikimedia Commons (free license) se
  download-safe preflight (HEAD + referer + content-type + file magic check) karke
  li gayi hain. CLI wapas chale to tasveerein usi se refresh ki ja sakti hain.

## Chalana / badalna
- Browser mein `index.html` kholo, ya folder mein `python3 -m http.server` chalao.
- Product, price (XOF) ya description badalna ho to `app.js` ke `PRODUCTS` mein edit karo.
  `step` routine builder ke liye hai (cleanse/tone/treat/nourish ya null), `cat` filter
  ke liye (face/body/hair).
- WhatsApp number `app.js` ki pehli line `WA` mein hai; footer email `index.html` mein.

## Hadain (limits)
- Ye demo storefront hai: real login, payment, orders database aur stock ke liye
  backend/hosting chahiye. Bag sirf isi page session mein rehta hai (refresh par khaali).
- Prices demo hain (XOF label ke saath saaf likha hai); asal shop se pehle asal
  prices, delivery charges aur ingredient claims confirm karna.
- Tasveerein Wikimedia Commons se hain (upar note dekho); commercial istemal se
  pehle har tasveer ka license/attribution Commons par check kar lena.
- Kisi real brand ka naam/logo copy nahi kiya gaya.

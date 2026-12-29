# DesertBloom Spa — Marrakech, Morocco (Premium Rebuild)

Roman Urdu guide: ye 80 websites wali series ki website number 76 hai, premium
standard par dobara bani hui. English UI, prices MAD (Moroccan dirham) mein,
bold earthy mobile-first design — gehra clay-brown base, cream text, sirf ek
terracotta accent rang.

## Khaas features
- Pinned scroll-zoom hero: scroll par hammam ki tasveer zoom hoti hai,
  headline fade ho jata hai.
- Mixed typography: heavy Archivo display + italic Playfair serif,
  letterspaced eyebrows, marquee strip, bara typographic footer.
- Sticky slim nav jo scroll par shrink aur blur hota hai, live badge ke saath.
- **Spa Package Builder (interactive core):** 8 treatments (hammam, ghassoul
  clay wrap, argan massage, hot stone, rose facial, argan ritual, mint tea
  ceremony, courtyard foot ritual) add/remove karo; duration minutes aur
  total MAD live badalta hai. Helper text halat se badalta hai — 2 ghante se
  kam par suggestion, 4 ghante (half-day) par 10% discount khud lag jata hai.
- Treatments horizontal rail: drag + arrows, baray cards asal tasveer ke
  saath, hover zoom, Add button builder se sync.
- Cart/tray drawer slide-over: quantity (guests) steppers, duration, discount,
  total, toast notifications.
- Booking form date/time/guests ke saath live summary card; booking WhatsApp
  923012481127 par jati hai, saaf note ke confirm spa karega.
- Scroll reveal, reduced-motion support, mobile responsive.

## Files
- `index.html`, `styles.css`, `app.js`
- `assets/` — 10 asal tasveerein (hero, hammam, scrub, massage, stones,
  facial, argan, tea, riad, courtyard), compress ki hui (hero 1600px,
  cards ~900px, quality ~75). Note: banane ke waqt image-search CLI jawab
  nahi de raha tha, is liye tasveerein Wikimedia Commons ki free-license
  tasveeron se preflight (cross-origin referer) karke li gayin aur visually
  check ki gayin.

## Prices
Sab prices demo hain, MAD mein, site par saaf label laga hai. Asal booking
spa WhatsApp par confirm karega. Footer email: aibcsuleman2105@gmail.com.

## Chalana
Browser mein `index.html` kholo, ya folder mein `python3 -m http.server`
chala kar localhost par dekho. Koi build step nahi hai.

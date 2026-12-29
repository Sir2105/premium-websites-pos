# ChaiAdda — Lahore Tea House (Premium)

Roman Urdu guide: ye ChaiAdda ki premium website hai. Lahore ka tea house,
prices PKR (Rs.) mein, English UI ke saath Roman Urdu touch
("Karak chai, dil se").

## Khaas cheezen
- Pinned scroll-zoom hero asal chai tasveer ke saath, mixed typography
  (heavy display + italic serif), letterspaced eyebrows, marquee strip.
- **Chai Builder**: base chai (Doodh Patti / Kashmiri Pink / Adrak / Gur Wali),
  size (Cup / Kulhad / Ketli), priced extras (elaichi, adrak, malai, gur,
  pista, biscuit, cake rusk) aur quantity. Cup visual ka rang aur size badalta
  hai, extras tray par chips ban kar judte hain, live total Rs. mein,
  helper text halat ke hisab se badalta hai. "Add to Tray" drawer mein bhejta hai.
- Menu rail: 8 items asal tasveeron ke saath, drag + arrows, + se seedha tray.
- Tray slide-over drawer: quantity steppers, line total, grand total,
  WhatsApp order (923012481127). Nav badge live, toast har action par.
- Table booking form live summary ke saath, WhatsApp par jata hai.
- Sticky nav scroll par shrink/blur, bara typographic footer,
  mobile responsive, reduced-motion support.
- Footer email: aibcsuleman2105@gmail.com. Tamam prices **demo** hain,
  website par saaf label laga hai.

## Files
- `index.html`, `styles.css`, `app.js`, `assets/` (13 compressed tasveerein).
- Tasveerein Wikimedia Commons (free license) se li gayi hain kyunke
  image-search CLI is waqt fail ho raha tha; har download se pehle
  cross-origin referer preflight check hua, phir local compress
  (max width 1200, quality ~75) karke `assets/` mein rakhi gayi.

## Chalana
Folder mein `python3 -m http.server` chalao aur browser mein kholo,
ya `index.html` seedha khol lo. Koi build step nahi, koi backend nahi —
order aur booking WhatsApp par jate hain, confirm business karega.

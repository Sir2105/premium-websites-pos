# AyurVeda Living — Ayurveda Clinic, Kochi (Premium)

Roman Urdu guide: ye Kochi, India ki ayurveda wellness clinic ki premium website hai.
Prices INR (₹) mein hain aur har jagah saaf **demo prices** label laga hai.
Browser mein `index.html` kholo.

## Khaas features
- **Pinned scroll-zoom hero** — asal ayurveda/spa tasveer, scroll par zoom aur headline fade.
- **Consultation Package Builder** (interactive core):
  1. Concern chuno — Stress & Calm, Sleep & Rest, Digestion & Lightness, Joints & Mobility
     (har ek ki per-session price alag).
  2. Sessions ki tadaad stepper se badlo (1–12); 5 ya zyada sessions par consultations
     par 10% package saving khud lag jati hai.
  3. Add-on therapies priced pills mein — Abhyanga, Shirodhara, Yoga & Breathwork,
     Personalised Diet Plan (package mein ek dafa add hoti hain).
  4. Naam, preferred date aur time chuno.
  - Package summary card, total (₹) aur helper text har tabdeeli par live update hote hain.
  - Booking WhatsApp **923012481127** par jati hai, poori package detail ke saath.
    Kuch bhi book nahi hota jab tak clinic WhatsApp par confirm na kare.
- **Treatments rail** — 8 treatments asal tasveeron ke saath, drag + arrows;
  card se seedha package mein add / package shuru kar sakte ho.
- Booking drawer (nav "Package" button, live badge), toast notifications,
  marquee strip, sticky nav jo scroll par shrink/blur hota hai,
  bara typographic footer, mobile responsive, reduced-motion support.
- Footer email: aibcsuleman2105@gmail.com
- Koi medical cure ka dawa nahi — sirf wellness language, aur saaf note ke ye
  medical care ka badal nahi hai.

## Files
- `index.html` — page structure
- `styles.css` — design (calm earthy palette, ek marigold accent)
- `app.js` — builder logic, rail, drawer, WhatsApp booking.
  Prices/concerns/add-ons/treatments badalne hon to file ke upar wale
  `CONCERNS`, `ADDONS`, `TREATMENTS` arrays edit karo.
- `assets/` — 15 asal tasveerein, local aur compress ki hui (max 1200px,
  quality ~75, har file 250KB se kam), emoji bilkul nahi. Note: banatay waqt
  image-search CLI band tha (exit 1, khaali jawab), is liye tasveerein Pexels
  aur Wikimedia Commons (CC licences: shirodhara aur herbs wali) se
  download-safe preflight (cross-origin referer, content-type check) karke
  li gayin aur contact sheet par dekh kar subject match verify kiya gaya —
  har treatment ki tasveer usi treatment jaisi hai.

## Limits
- Ye demo website hai: prices demo hain, asal clinic ki prices nahi.
- Koi backend nahi — booking sirf WhatsApp message hai, online payment ya
  asal appointment system nahi hai. Confirm clinic khud karega.
- Kisi real brand ka naam/logo copy nahi kiya gaya.

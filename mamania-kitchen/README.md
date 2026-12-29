# MamaNia Kitchen — Accra, Ghana (Premium)

Roman Urdu guide: ye 69 number website ka premium version hai — African restaurant,
Osu, Accra (Ghana), prices GHS mein, English UI, bold earthy design, mobile-first.

## Kaise chalao
Browser mein `index.html` kholo. Koi build step nahi, sirf 3 files + `assets/` folder:
`index.html`, `styles.css`, `app.js`.

## Khaas features
- Pinned scroll-zoom hero: asal tasveer scroll par zoom hoti hai, headline fade hota hai.
- Mixed typography: Anton heavy display + Fraunces italic serif lafz, letterspaced eyebrows.
- Ek hi accent rang (burnt orange), gehra cocoa base, cream text.
- Tray builder (interactive core): dish add karo, lakdi ki tray ke 8 khane tasveeron se
  bharte jate hain, live total GHS mein, helper text halat ke hisab se badalta hai,
  pepper level (Mild / Medium / Accra Hot) aur extras (shito, egg, chicken, water).
- Menu rail: baray cards, drag + arrows, category filters (Mains / Grill & Fish /
  Sides & Sweet / Sips), har card se "Add to tray".
- Tray drawer: quantity steppers, extras + pepper summary, total.
- Toast, nav par live tray badge, marquee strip, sticky nav scroll par shrink + blur,
  scroll reveal, bara typographic footer, table booking form live summary ke saath.
- Order aur booking WhatsApp 923012481127 par jate hain (message pehle se likha hua).
  Footer mein email aibcsuleman2105@gmail.com hai.
- Prices demo hain, site par saaf label laga hai. Reduced-motion support bhi hai.

## Tasveerein
16 asal tasveerein `assets/` mein hain (har dish ki tasveer usi dish ki, sab 300KB se kam,
max 1200px wide, JPEG quality ~75). Note: is dafa `/opt/hatch/bin/image-search` CLI bar bar
fail hua (exit 1, koi output nahi, 7 koshishein), is liye tasveerein Wikimedia Commons se
li gayin — har ek ko curl preflight (cross-origin referer) se check karke download kiya gaya,
aur contact sheet par aankh se verify kiya gaya ke tasveer dish se milti hai. Ghalat nikli
hui 6 tasveerein badli gayin. Source files (Wikimedia Commons, aksar CC BY-SA — publish se
pehle har file page par license/credit confirm kar lena):

- hero.jpg — Jollof rice (Ghanaian delicacy).jpg
- jollof.jpg — Ghana Jollof Rice with Chicken.jpg
- waakye.jpg — Waakye with kelewele, spaghetti, salad, stew and shito.jpg
- banku.jpg — Grilled tilapia with banku.jpg
- fufu.jpg — Fufu and light soup in asanka.jpg
- redred.jpg — Beans, gari, red oil and ripe plantain.jpg
- groundnut.jpg — Banku and groundnut soup 01.jpg
- chichinga.jpg — Suya.jpg (crop ki hui)
- kenkey.jpg — Kenkey, fried fish, sardines, shitor.jpg
- kelewele.jpg — "Kelewele" in Ghana.jpg
- bofrot.jpg — Bofloat.jpg
- sobolo.jpg — A glass of hibiscus tea 01.jpg
- pineapple.jpg — Pineapple juice in glass.jpg
- chef.jpg — Ghanaian women cooking jollof.jpg
- interior.jpg — Deep seek Gourmet, University of Ghana (94536).jpg
- spices.jpg — Tomatoes 0012.jpg

## Limits
- Ye front-end demo hai: koi backend nahi, order asal mein WhatsApp message se jata hai,
  confirm restaurant khud karega. Tray refresh par reset ho jati hai.
- Prices, timings aur address demo hain — asal business ke hisab se badalne honge.

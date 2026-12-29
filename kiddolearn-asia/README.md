# KiddoLearn Asia — Kids Learning Centre, Dhaka (Premium Rebuild)

Roman Urdu guide: ye Dhaka ke bachon ke learning centre ki premium website hai
(English UI, qeematein BDT / ৳ mein, demo prices par saaf label laga hai).

## Kaise chalain
Browser mein `index.html` kholo — koi build step nahi, sirf
`index.html`, `styles.css`, `app.js` aur `assets/` ki asal tasveerein hain.

## Kya kya hai
- **Pinned scroll-zoom hero**: full-screen asal tasveer, scroll par camera zoom,
  headline fade, phir page aagay. Ek hi message, ek primary CTA.
- **Mixed typography**: Archivo heavy display + Fraunces italic emotional word +
  Inter body. Ek hi accent rang (coral) CTA/badge/glow ke liye, cream base.
- **Interactive class booking**: pehle bache ki age group (4–6 / 7–9 / 10–12),
  phir subjects (zyada se zyada 4, age ke hisab se filter), phir din aur time.
  Monthly fee BDT mein live update hoti hai, 3 subjects par 10% aur 4 par 15%
  bundle saving, helper text halat ke hisab se badalta hai, summary card saath
  saath chalta hai. "Send booking on WhatsApp" se tafseel 923012481127 par
  jati hai; saaf note hai ke seat centre confirm karega, kuch bhi auto-book
  nahi hota.
- **Classes rail**: horizontal drag + arrows, age filter tabs, baray cards asal
  tasveeron ke saath, hover zoom/lift, "Add" se class plan mein jati hai.
- **My Plan drawer**: slide-over, badge counter, remove buttons, monthly total,
  booking section tak le jata hai. Toast har action par.
- Marquee strip, sticky nav jo scroll par shrink/blur hota hai, scroll reveal,
  bara typographic footer (WhatsApp 0301-2481127,
  email aibcsuleman2105@gmail.com).
- Mobile responsive, `prefers-reduced-motion` support, tasveerein compress aur
  below-fold lazy load. Emoji bilkul nahi — har jagah asal tasveer.

## Tasveerein
`assets/` mein 11 asal tasveerein hain (hero, reading, maths, science, coding,
art, speaking, music, blocks, story, teacher), har ek compress ki hui
(~55–280KB). Note: rebuild ke waqt image-search CLI is session mein baar baar
fail hua, is liye tasveerein Pexels (free license) aur Wikimedia Commons se
download-safe preflight (HEAD + referer check) karke li gayi hain aur har
tasveer dekh kar subject se match ki gayi hai. CLI wapas chale to hero/class
tasveerein usi se refresh ki ja sakti hain.

## Note
Ye demo website hai: address, subjects aur fees sample content hain. Asal centre
ke liye naam, address aur fees badal kar WhatsApp number confirm karna hoga.
Admin/backend nahi hai; booking WhatsApp message ki surat mein jati hai aur
confirm centre khud karta hai.

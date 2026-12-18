# Zee Video Downloader — Asaan Urdu Guide (Beginner ke liye)

Ye ek **free** web app (PWA) hai. Is mein:

- Aap apni video **upload** kar sakte hain, ya
- Kisi **direct video link** (jo `.mp4` / `.webm` par khatam ho) ko paste kar sakte hain — sirf wohi link jis ki aap ko ijazat ho.
- Video **MP4 ya WebM** mein convert hoti hai.
- Conversion aap ke **apne phone/browser ke andar** hoti hai (FFmpeg WebAssembly). Video kisi server par upload nahi hoti. Is liye ye bilkul free hai — koi paid API, koi database, koi server kharcha nahi.

> ⚠️ **Zaroori baat:** YouTube, TikTok, Instagram, Facebook ke video page wale link is app mein **nahi chalenge**. Ye app DRM, login, paywall ya kisi website ki pabandi ko bypass nahi karti. Sirf apni video ya ijazat wali direct file use karein.

---

## Step 1: App ko internet par free lagana (Hosting)

App ko phone par install karne ke liye pehle isay kisi free hosting par lagana hoga. Do asaan tareeqay hain. **Ek** choose karein.

### Tareeqa A: Netlify Drop (sab se asaan, 2 minute)

1. Computer par is folder ko zip se nikaal lein (unzip karein). Folder ke andar `index.html` hona chahiye.
2. Browser mein ye website kholein: **https://app.netlify.com/drop**
3. Netlify par free account banayein (email ya Google se sign up karein). Paisay nahi lagte.
4. Apne computer se poora folder **drag karke** Netlify wali screen par chor dein (drop karein).
5. Thodi dair mein Netlify aap ko ek link dega, masalan: `https://random-name-123.netlify.app`
6. Yehi aap ki app ka link hai. Isay copy kar lein.
7. (Optional) Netlify ki settings mein ja kar site ka naam badal sakte hain, masalan `zee-video-downloader.netlify.app` — agar naam pehle se kisi ne na liya ho.

> Note: Drag karte waqt poora folder dein, sirf ek file nahi. Folder ke andar `index.html`, `app.js`, `styles.css`, `manifest.webmanifest`, `sw.js` aur `icons` folder hona chahiye.

### Tareeqa B: GitHub Pages (free, thoda lamba)

1. **https://github.com** par free account banayein.
2. Upar right side par **+** button dabayein → **New repository** choose karein.
3. Repository ka naam likhein, masalan `zee-video-downloader`. **Public** select karein. Phir **Create repository** dabayein.
4. Nayi repository ki screen par **uploading an existing file** wale link par click karein.
5. Is app ki **saari files aur icons folder** drag karke upload karein. Phir neeche **Commit changes** dabayein.
6. Repository ke upar **Settings** tab par click karein.
7. Left side menu mein **Pages** par click karein.
8. "Build and deployment" ke neeche **Branch** mein `main` select karein aur folder `/ (root)` rakhein. **Save** dabayein.
9. 1–2 minute intezaar karein. Usi Pages screen par aap ko link milega, masalan:
   `https://aapka-username.github.io/zee-video-downloader/`
10. Yehi aap ki app ka link hai.

> Dono hosting bilkul free hain aur HTTPS (secure link) khud de deti hain. PWA install ke liye HTTPS zaroori hota hai, is liye ye perfect hain.

---

## Step 2: Android phone par app install karna

1. Phone par **Chrome** browser kholein.
2. Upar wala app ka link (Netlify ya GitHub Pages wala) Chrome mein kholein.
3. Page poora load honay dein.
4. Chrome ke upar right corner par **⋮ (teen dots)** dabayein.
5. Menu mein **Install app** ya **Add to Home screen** par tap karein.
6. **Install** dabayein.
7. Ab app ka icon aap ki home screen par aa jayega. Us par tap karne se app full screen khulegi, bilkul aam app ki tarah.

> Agar "Install app" ka option na aaye to page ko refresh karein, thodi dair ruk kar phir ⋮ menu dekhein. Link lazmi `https://` se shuru hona chahiye.

---

## Step 3: App use karna aur test karna

### Apni video convert karna

1. App kholein. **📁 Upload video** tab select rakhein.
2. Bare box par tap karke apni video choose karein.
3. App video ka size aur resolution (masalan 1280×720) dikhayegi.
4. **Convert to** mein MP4 ya WebM choose karein.
5. **Quality** choose karein. Sirf wohi quality milegi jo aap ki video mein asal mein hai — masalan 720p video par 1080p nahi milega, kyunke app jhooti quality nahi banati.
6. Neeche wale box par tick karein (ye meri apni video hai / mujhe ijazat hai).
7. **Convert video** dabayein.
8. **Pehli dafa** conversion engine (FFmpeg, taqreeban 31 MB) internet se download hoga. Is mein thoda waqt lagega. Us ke baad browser usay cache kar lega, agli dafa tez khulega.
9. Progress bar asal progress dikhayega. Tab band na karein.
10. Khatam honay par **⬇ Download converted video** ka button aayega. Usay dabayein, file phone mein save ho jayegi.
11. Neeche **History** mein aap ki conversions ki list save hoti hai (sirf isi phone par). **Clear all** se saari history mita sakte hain.

### Direct link se video lena

1. **🔗 Video link** tab par tap karein.
2. Direct video file ka link paste karein — link `.mp4`, `.webm` ya `.mov` par khatam hona chahiye.
3. **Get video** dabayein. Video download hogi, phir upar wale steps se convert karein.

### Test karne ke liye sample

Pehle ek chhoti si video (masalan 10–30 second ki, 720p) upload karke MP4 se WebM convert karke dekhein. Phir usi WebM ko dobara upload karke MP4 banayein. Dono dafa download button aana chahiye aur file phone ki gallery/player mein chalni chahiye.

---

## Limits aur masail (pehle se jaan lein)

| Masla | Wajah aur hal |
|---|---|
| **YouTube/TikTok/Instagram/Facebook link nahi chalta** | Ye watch page hain, direct file nahi. App pabandi bypass nahi karti. Apni video hai to wahan se khud download karke Upload tab use karein. |
| **Link par "CORS" wala error** | Kuch websites doosri websites ko apni file download karne se rokti hain. Ye un ki hifazat hai, app isay bypass nahi kar sakti. File khud download karke Upload karein. |
| **Pehli dafa slow hai** | Pehli conversion par FFmpeg engine (~31 MB) download hota hai. Wi-Fi par pehli dafa chalayein. Us ke baad cache ho jata hai. |
| **Bari file fail ho jati hai / phone slow** | Conversion phone ki memory mein hoti hai. **100 MB se chhoti** file sab se best hai. App ki hard limit 500 MB hai, lekin kamzor phone par 100–200 MB bhi mushkil ho sakti hai. Doosre tabs band karke try karein, quality kam rakhein. |
| **Internet ke baghair** | Pehli dafa internet lazmi hai (engine download ke liye). Us ke baad app aur engine cache se khul sakte hain, lekin link wali video ke liye internet phir bhi chahiye hoga. |
| **1080p option nahi mil raha** | Aap ki asal video 1080p se chhoti hai. App quality barha kar jhooti nahi banati — sirf asal ya us se kam quality milti hai. |
| **WebM banana slow hai** | WebM (VP8) encoding phone par waqt leti hai. Chhoti video aur kam quality tez hogi. |
| **Install ka option nahi aa raha** | Link HTTPS hona chahiye aur Chrome browser use karein. Page refresh karke ⋮ menu dobara dekhein. |

---

## Files ki pehchan (source code)

| File | Kaam |
|---|---|
| `index.html` | App ka main page |
| `styles.css` | Design, mobile layout, dark mode |
| `app.js` | Saari logic: upload, link, conversion, history |
| `manifest.webmanifest` | PWA ki pehchan (naam, icon, theme) |
| `sw.js` | Service worker — offline shell aur engine cache |
| `icons/` | App icons (192, 512, maskable) |
| `README-URDU.md` | Ye guide |
| `README.md` | English short guide |

Conversion engine (@ffmpeg/ffmpeg 0.12.15 aur @ffmpeg/core 0.12.10, single-thread) free CDN (jsDelivr) se load hota hai. Single-thread honay ki wajah se free static hosting (GitHub Pages / Netlify) par koi khaas server setting (COOP/COEP headers) nahi chahiye.

**Budget: zero.** Koi paid API nahi, koi database nahi, koi server nahi.

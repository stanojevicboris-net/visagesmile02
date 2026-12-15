# Visage Smile – sajt za GitHub Pages

Statički sajt stomatološke ordinacije i estetske medicine Visage Smile (Šabac).
Svi fajlovi su u jednom folderu (bez podfoldera), pa se lako otpremaju i preko GitHub sajta.

## Šta je unutra
| Fajl | Namena |
|---|---|
| `index.html` | početna stranica |
| `karijesabez21.html` | stranica programa #KarijesaBez21 |
| `404.html` | stranica za nepostojeće adrese |
| `support.js` | pokreće stranice (isti runtime kao u Claude Preview-u) |
| `react.production.min.js`, `react-dom.production.min.js`, `babel.min.js` | biblioteke koje runtime koristi (lokalne kopije, bez CDN-a) |
| `lottie_light.min.js` | animacija zuba |
| `fonts.css` + `.woff2` fajlovi | fontovi Plus Jakarta Sans i Figtree (lokalno, sa srpskim slovima) |
| `.webp`, `.jpg`, `.png` | slike, logo i favikone |
| `robots.txt`, `sitemap.xml` | za pretraživače |
| `.nojekyll` | GitHub Pages servira fajlove bez obrade |

Sajt ne zavisi od spoljnih servisa, osim sadržaja koji je spoljni po prirodi:
virtuelna tura (virtualno360), Google mapa (učitava se na klik), linkovi ka Instagramu, Facebooku, WhatsAppu i Viberu.

## Objavljivanje
1. Napravite repozitorijum na GitHubu (može biti javni).
2. Raspakujte zip, označite SVE fajlove i prevucite ih u **Add file → Upload files**, pa **Commit changes**.
   `.nojekyll` počinje tačkom i sistem ga može sakriti; ako se ne otpremi, sajt i dalje radi.
3. **Settings → Pages** → Source: *Deploy from a branch* → grana `main`, folder `/ (root)` → **Save**.
4. Za minut-dva sajt je na `https://<korisnik>.github.io/<repo>/`.

Sve putanje su relativne, pa sajt radi i na `github.io/<repo>/` i na sopstvenom domenu bez ikakvih izmena.

## Sopstveni domen (visagesmile.rs)
1. **Settings → Pages → Custom domain**: `visagesmile.rs` (GitHub sam pravi fajl `CNAME`).
2. DNS kod registra domena:
   - A zapisi za `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - CNAME za `www`: `<korisnik>.github.io`
3. Kada DNS proradi, uključite **Enforce HTTPS**.

## Napomena
Stranice se otvaraju preko servera (GitHub Pages ili `python3 -m http.server`).
Dvoklik na `index.html` sa diska ne radi, jer pregledač tada blokira učitavanje skripti.

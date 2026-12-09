# Meros — muzey uchun virtual ko‘rgazma platformasi

**“Web dizayn” fani · Mustaqil ish №1 · 22-variant**
Bajardi: **Sayfiyeva Nafisa Saydullo qizi**

Tayyor mahsulot: **eksponatlar katalogi va virtual ko‘rgazma interfeysi**.

## Sahifalar

| Fayl | Vazifasi |
|---|---|
| `index.html` | Bosh sahifa: hero, statistika, 4 ta zal, tanlangan eksponatlar |
| `katalog.html` | Eksponatlar katalogi: qidiruv, zal/davr filtri, saralash, panjara/ro‘yxat ko‘rinishi, sevimlilar |
| `korgazma.html` | Virtual ko‘rgazma: 3D zal, ramkalar, audiogid, avtomatik ekskursiya, kattalashtirish, zal xaritasi |
| `eksponat.html?id=…` | Eksponat haqida batafsil: rasmni zoom qilish, ma’lumotlar, litsenziya, o‘xshash eksponatlar |
| `loyiha.html` | Loyiha taqdimoti: konsepsiya, persona, wireframe, dizayn tizimi, responsive, accessibility |

## Texnologiyalar
Sof HTML5, CSS3 va JavaScript — hech qanday kutubxona yoki build talab qilinmaydi.
Rasmlar Wikimedia Commons’dan (jamoat mulki va ochiq litsenziyalar) havola orqali olinadi.

## GitHub’ga yuklash va GitHub Pages’da ochish

### 1-usul: brauzer orqali (eng oson)
1. github.com da hisobga kiring → **New repository** → nomi: `meros-muzey` → **Public** → **Create repository**.
2. **uploading an existing file** havolasini bosing.
3. Arxivdan chiqarilgan papkadagi **barcha fayl va papkalarni** (`index.html`, `assets/` va h.k.) sudrab tashlang → **Commit changes**.
4. **Settings → Pages** → *Source*: **Deploy from a branch** → Branch: **main**, papka: **/ (root)** → **Save**.
5. 1–2 daqiqadan so‘ng sayt manzili paydo bo‘ladi:
   `https://<foydalanuvchi-nomi>.github.io/meros-muzey/`

### 2-usul: Git buyruqlari orqali
```bash
cd meros-muzey
git init
git add .
git commit -m "Meros virtual muzey — 22-variant"
git branch -M main
git remote add origin https://github.com/<foydalanuvchi-nomi>/meros-muzey.git
git push -u origin main
```
So‘ng 1-usulning 4-qadamidagidek GitHub Pages’ni yoqing.

## Kompyuterda ochish
`index.html` faylini ikki marta bosing — sayt brauzerda ochiladi (rasmlar uchun internet kerak).

## Rasm manbalari
Barcha rasmlar [Wikimedia Commons](https://commons.wikimedia.org) dan; har bir eksponat sahifasida litsenziya va manba havolasi ko‘rsatilgan.
“Meros” muzeyi nomi o‘quv loyihasi uchun o‘ylab topilgan.

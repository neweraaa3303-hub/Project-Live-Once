# LIVE ONCE — GitHub Pages package

A bilingual (English / ไทย) romance visual novel. This folder is a ready-to-host, installable web app (PWA):
it works offline after the first visit and can be installed on desktop, Android and iOS.

## Files
| File | What it is |
|---|---|
| `index.html` | The whole game (art, video, fonts and story are embedded in this one file) |
| `manifest.webmanifest` | Makes the game installable (name, colors, icons) |
| `sw.js` | Offline cache. **Change `VERSION` inside it every time you upload a new `index.html`** |
| `icons/` | App icons (192, 512, maskable, Apple touch icon) |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Put it online (GitHub Pages)
1. Sign in at github.com and click **New repository**. Name it e.g. `live-once`, set it to **Public**, click **Create repository**.
2. Click **uploading an existing file**, then drag in **everything from this folder** (`index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll`, `README.md` and the `icons` folder). `index.html` must sit at the top level, not inside another folder. Click **Commit changes**.
   - `.nojekyll` starts with a dot and may be hidden on your computer. If you can't see it, you can skip it, but including it is safer.
3. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. Wait 1–2 minutes. Your game will be at `https://YOUR-USERNAME.github.io/live-once/` (the Pages screen shows the exact link).

## Install it
- **Desktop Chrome / Edge:** open the game and click the install icon in the address bar, or open **GAME SETTING → Install game**.
- **Android Chrome:** menu ⋮ → **Install app** (or **GAME SETTING → Install game**).
- **iPhone / iPad (Safari):** tap **Share → Add to Home Screen**.

## Updating the game
Replace `index.html` in the repository, and change `VERSION="live-once-v1"` in `sw.js` to a new value (e.g. `live-once-v2`) so the offline cache refreshes.

## Good to know
- Save data is stored in each player's own browser (localStorage), per device and per web address. Clearing site data erases it.
- Phones show a "rotate to landscape" screen in portrait. The game never forces rotation or fullscreen.
- To test on your own computer, run `python3 -m http.server` in this folder and open `http://localhost:8000`. Opening `index.html` by double-click also plays the game, but offline install features need `http://` or `https://`.
- **Fonts:** Stream of Lethe and Royal Institute of Siam New are embedded unmodified inside `index.html`. Check each font's license before making the repository public, because the Stream of Lethe license does not allow publishing the font files for download. If in doubt, keep the repository private (GitHub Pages from a private repo needs a paid GitHub plan) or ask the font's author.

---

# LIVE ONCE — วิธีนำขึ้น GitHub Pages (ภาษาไทย)

โฟลเดอร์นี้พร้อมโฮสต์และติดตั้งเป็นแอปได้ (PWA) เล่นออฟไลน์ได้หลังเปิดครั้งแรก

1. เข้า github.com แล้วกด **New repository** ตั้งชื่อ เช่น `live-once` เลือก **Public** แล้วกด **Create repository**
2. กด **uploading an existing file** แล้วลาก **ไฟล์ทั้งหมดในโฟลเดอร์นี้** ไปวาง (`index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll`, `README.md` และโฟลเดอร์ `icons`) โดย `index.html` ต้องอยู่ชั้นนอกสุด จากนั้นกด **Commit changes**
3. ไปที่ **Settings → Pages** เลือก **Deploy from a branch** เลือก branch **main** โฟลเดอร์ **/ (root)** แล้วกด **Save**
4. รอ 1–2 นาที เกมจะอยู่ที่ `https://ชื่อผู้ใช้.github.io/live-once/`

**การติดตั้ง:** คอมพิวเตอร์ (Chrome/Edge) กดไอคอนติดตั้งที่แถบที่อยู่ หรือเมนู **GAME SETTING → ติดตั้งเกม** / Android (Chrome) เมนู ⋮ → ติดตั้งแอป / iPhone และ iPad (Safari) กด **แชร์ → เพิ่มลงในหน้าจอโฮม**

**การอัปเดตเกม:** เปลี่ยนไฟล์ `index.html` ใน repository แล้วแก้ `VERSION="live-once-v1"` ในไฟล์ `sw.js` เป็นค่าใหม่ เช่น `live-once-v2`

**หมายเหตุ:** ไฟล์เซฟเก็บในเบราว์เซอร์ของผู้เล่นแต่ละเครื่อง / ฟอนต์ Stream of Lethe และ Royal Institute of Siam New ถูกฝังไว้ในไฟล์ `index.html` โดยไม่ดัดแปลง โปรดตรวจสอบเงื่อนไขลิขสิทธิ์ของฟอนต์ก่อนตั้ง repository เป็น Public เพราะใบอนุญาตของ Stream of Lethe ไม่อนุญาตให้เผยแพร่ไฟล์ฟอนต์เพื่อดาวน์โหลด

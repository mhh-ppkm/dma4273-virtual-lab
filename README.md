# DMA 4273 Virtual Lab · Makmal Maya Pengimbasan & Pencetakan 3D

Fundamental of Additive Manufacturing (DMA 4273), Kolej Vokasional, Teknologi Pemesinan Industri.
Ir. Ts. Dr. Muhammad Hafiz HASSAN · School of Mechanical Engineering, Universiti Sains Malaysia.

The lab has chapter notes, chapter quizzes, a walk-in 3D lab room, the Kirin Scan Combo and FlashForge Guider II simulators, four assessments with rubrics, teacher and student accounts, a gradebook and group marks. It is in English and Bahasa Malaysia, works on phones, and can be installed as an app.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole lab (one page) |
| `sim/guider2.html` | FlashForge Guider II print simulator |
| `vendor/three.min.js` | 3D engine (three.js r128, MIT licence in `vendor/LICENSE-three.txt`) |
| `manifest.webmanifest`, `sw.js`, `icons/` | Install as an app and offline use |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Publish on GitHub Pages

1. Create a new public repository, for example `dma4273-virtual-lab`, under `mhh-ppkm`.
2. Upload **all** files and folders in this package, keeping the folders (`icons`, `sim`, `vendor`). On a computer you can drag the whole folder into **Add file → Upload files**, then **Commit changes**.
3. Go to **Settings → Pages → Build and deployment → Deploy from a branch**, choose `main` and `/ (root)`, then **Save**.
4. After 1 to 2 minutes the lab is live at `https://mhh-ppkm.github.io/dma4273-virtual-lab/`.

The 3D scanning card opens the Kirin Scan Combo page that is already live at `https://mhh-ppkm.github.io/usm-kirin-scan-lab/`. Keep that repository published.

## Install on a phone

- **Android (Chrome):** open the link. Tap **Install** on the bar at the bottom, or the ⋮ menu → **Install app** / **Add to Home screen**.
- **iPhone (Safari):** open the link, tap **Share** → **Add to Home Screen**.

After the first visit, the notes, quizzes, 3D room and the Guider II simulator also open without internet. The Kirin Scan page and the Google fonts need internet.

## Accounts on the GitHub version

The GitHub version runs in **device mode**: accounts, submissions and marks are saved in the browser of each phone or computer. This means:

- A student registers on their own phone and is approved automatically on that phone, then can study, take quizzes, submit work and see the rubric.
- The teacher dashboard, gradebook and group marks only show the records saved on the same device. A teacher cannot see students' work from other phones in this version.
- Clearing the browser data removes the saved records.

To have one shared class record (students on their own phones, the teacher marking everyone from one dashboard, approvals and group marks), use the Claude-hosted version of the lab, which has a shared database, or connect this package to a backend such as Firebase.

## Updating

Edit and upload the changed files, then open `sw.js` and change `VERSION` (for example `dma4273-v2`). Phones that installed the app will load the new version the next time they open it.

---

## Ringkasan (Bahasa Malaysia)

**Terbitkan:** muat naik semua fail dan folder ke repositori GitHub baharu, kemudian **Settings → Pages → Deploy from a branch → main / (root) → Save**. Pautan: `https://mhh-ppkm.github.io/dma4273-virtual-lab/`.

**Pasang di telefon:** Android: tekan **Pasang** atau menu ⋮ → **Install app**. iPhone: **Share → Add to Home Screen**. Selepas lawatan pertama, nota, kuiz, bilik 3D dan simulator Guider II boleh dibuka tanpa internet.

**Akaun:** versi GitHub menyimpan akaun, hantaran dan markah pada peranti masing-masing. Guru tidak dapat melihat kerja pelajar dari telefon lain dalam versi ini. Untuk satu rekod kelas yang dikongsi, gunakan versi lab di Claude yang mempunyai pangkalan data dikongsi.

**Kemas kini:** selepas menukar fail, ubah `VERSION` dalam `sw.js` supaya telefon memuat turun versi baharu.

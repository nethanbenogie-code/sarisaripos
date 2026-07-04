# Sari-Sari POS (PWA)

POS para sa sari-sari store — **scan sa barcode/QR gamit ang camera sa cellphone**, litrato sa matag produkto, imbentaryo nga adunay stock tracking, sukli calculator, report, ug backup. Mogana sa cellphone, tablet, ug desktop, ug pwede i-install isip app nga mogana bisan walay internet.

## Mga file

| File | Para sa unsa |
|---|---|
| `index.html` | Ang tibuok app — apil na ang QR scanner library ug mga icon |
| `sw.js` | Service worker aron mogana offline |

## Unsaon pag-upload sa GitHub Pages (libre)

1. Paghimo og bag-ong repository sa GitHub (pananglitan `sarisari-pos`).
2. I-upload ang `index.html` ug `sw.js` sa root sa repo.
3. **Settings → Pages** → Source: **Deploy from a branch** → branch `main`, folder `/ (root)` → **Save**.
4. Maabli ang app sa: `https://IMONG-USERNAME.github.io/sarisari-pos/`

**Importante:** ang camera (scanner ug litrato) mogana lang sa **HTTPS** — libre na kini sa GitHub Pages. Sa unang gamit, mangayo ang browser og permiso sa camera — pindota ang **Allow**.

## Pag-install sa cellphone

**Android (Chrome):** Ablihi ang link → menu (⋮) → **Install app** / **Add to Home screen**.
**iPhone (Safari):** Share button → **Add to Home Screen**.

## Mga tab

- **Tinda** — ang checkout. Pindota ang produkto o pindota ang **📷 I-scan** ug itutok ang camera sa barcode — awtomatik nga madugang sa palitunon. Padayon ang scanner alang sa daghang item. Human, **Bayad**: i-type ang kwarta nga gihatag ug makita dayon ang **sukli**.
- **Produkto** — ang imbentaryo. Idugang ang produkto: **litratoha gamit ang camera**, i-scan ang barcode, ibutang ang presyo, puhunan (cost), ug stock. Awtomatik nga maminusan ang stock kada halin; pula ang timaan kung ubos na.
- **Rekord** — tanang halin matag adlaw; pwede i-print pag-usab ang resibo.
- **Report** — karon / 7 adlaw / bulan / tanan: halin, puhunan, **ginansya**, ug top products; pwede i-print.
- **Setting** — ngalan sa tindahan, auto-print, **backup ug restore**.

## Bahin sa scanner

- **Android Chrome** — kompleto: EAN-13/EAN-8/UPC (ang naandan nga barcode sa mga produkto), Code 128/39, ug QR code. Gigamit niini ang built-in nga BarcodeDetector sa Chrome — walay internet nga gikinahanglan.
- **iPhone Safari** — QR code ra ang ma-scan sa camera (naka-embed nga jsQR library); ang ordinaryong barcode pwede i-type sa manual entry box sa ubos sa scanner.
- Adunay **manual entry** kanunay — kung dili mabasa ang barcode, i-type lang.

## Database ug Backup

- Ang data (apil ang mga litrato) naka-save sa **IndexedDB** sa mismong device — mas dako kaysa localStorage, kaya niini ang gatusan ka produkto nga adunay litrato.
- **Backup (JSON + litrato)** sa Setting tab — kompleto nga kopya sa tanan. I-download kini kada semana ug i-save sa Google Drive o email.
- **I-restore ang backup** — ibalik ang tanan gikan sa backup file; mao kini ang paagi sa pagbalhin sa bag-ong cellphone.
- **CSV — halin** ug **CSV — produkto** — pwede ablihan sa Excel.

## Pahinumdom

- Usa ka device = usa ka database. Kung gusto og sync tali sa duha ka cellphone, kinahanglan og server (bulag nga proyekto).
- Ayaw i-clear ang browser data — mapapas ang tanan. Kanunay adunay backup.

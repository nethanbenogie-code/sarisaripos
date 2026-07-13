# Sari-sari POS — PWA icon patch

Ilagay ang 3 files nga kauban niini (icon-192.png, icon-512.png,
manifest.webmanifest) sa SAMA nga folder sa index.html ug sw.js.

## 1. index.html — sa <head>
Papasa ang daan nga `<link rel="icon" href="data:image/png;base64,...">`
ug `<link rel="apple-touch-icon" href="data:image/png;base64,...">`,
ilisan og:

    <link rel="manifest" href="manifest.webmanifest">
    <link rel="icon" type="image/png" sizes="192x192" href="icon-192.png">
    <link rel="apple-touch-icon" href="icon-192.png">

## 2. index.html — sa ubos nga <script>
Pangitaa ang `const manifest = {` hangtod sa
`document.head.appendChild(link);` ug papasa kining tibuok block
(ang blob manifest). AYAW hilabti ang serviceWorker.register nga
nagsunod niini.

## 3. sw.js
Ilisan ang ASSETS:

    const ASSETS = ["./", "./index.html", "./manifest.webmanifest", "./icon-192.png", "./icon-512.png"];

ug i-bump ang CACHE version (pananglitan v4 -> v5) aron ma-update
ang mga naka-install nga cellphone.

## O kaha: i-upload lang ang zip sa app ngadto kang Claude
ug siya na ang mo-patch ug mo-test — sama sa gibuhat sa
junkshop ug hardware.

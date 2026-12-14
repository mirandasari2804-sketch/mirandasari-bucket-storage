# Bucket Storage (UAS Cloud Computing)

Nama: Miranda Sari
Aplikasi simulasi Bucket Storage berbasis web (HTML, CSS, JavaScript, IndexedDB).

## Struktur
- index.html  : aplikasi (frontend)
- vercel.json : konfigurasi Vercel (static site)

## Deploy ke Vercel
Opsi 1 - Dashboard (tanpa install apa pun)
1. Upload folder ini ke repository GitHub.
2. Buka vercel.com > Add New > Project > Import repository.
3. Framework Preset: Other. Build Command dan Output Directory dikosongkan.
4. Klik Deploy, lalu salin URL publik (https://nama-project.vercel.app).

Opsi 2 - Vercel CLI
    npm i -g vercel
    vercel login
    vercel --prod

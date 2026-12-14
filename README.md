# UMKM’Z Studi Kasus UI/UX

Halaman portofolio statis (HTML, CSS, JavaScript tanpa framework) untuk studi kasus UMKM’Z.

## Isi repository
- `index.html` : seluruh halaman (CSS dan JS ada di dalamnya)
- `favicon.svg`, `og-image.png` : ikon tab dan gambar preview link
- `img/screens/` : 37 gambar layar prototype (export dari Figma)
- `img/test-lathifah.jpg` : foto sesi usability testing

## Deploy ke Vercel
1. Push seluruh isi folder ini ke repository GitHub (struktur folder `img` harus tetap sama).
2. Di vercel.com pilih Add New > Project, lalu import repository.
3. Framework Preset: Other. Kosongkan Build Command dan Output Directory. Klik Deploy.

## Mengisi link Figma
Buka `index.html`, cari `const CONFIG`, lalu tempel link Figma pada `boards`:
`empathize, persona, journey, define, kompetitor, prioritas, crazy8, lowfi, flow, ia, kit`.
Di Figma: pilih papan atau frame, tekan Ctrl+L (Copy link to selection).
Papan yang linknya kosong otomatis disembunyikan. Atur file Figma ke Anyone with the link can view.

## Setelah deploy
Ubah `og:image` di `index.html` menjadi alamat lengkap, misalnya `https://nama-proyek.vercel.app/og-image.png`.

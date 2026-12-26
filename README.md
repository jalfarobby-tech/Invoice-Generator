# Invoice Generator

Pembuat invoice satu file (`index.html`), tanpa build dan tanpa server.

## Fitur
- 4 template: Klasik, Modern, Minimal, Nota (struk ringkas untuk jastip/live commerce)
- 8 warna preset + warna bebas, logo, QRIS
- Item dengan tombol +/−, diskon, pajak (PPN 11% satu ketukan), DP (persen/rupiah), stempel LUNAS
- Terbilang otomatis, jatuh tempo cepat (+7/+14/+30 hari)
- Riwayat invoice (tersimpan otomatis), urungkan hapus item
- Unduh PDF (di HP langsung ke menu bagikan), cetak A4, pesan WhatsApp
- Mode gelap otomatis, mobile first
- Data tersimpan di browser (localStorage), tidak dikirim ke mana pun

## Pakai di GitHub Pages
1. Buat repo baru, upload `index.html` dan `README.md`
2. Settings > Pages > Source: `Deploy from a branch`, Branch: `main` / `(root)`
3. Buka `https://USERNAME.github.io/NAMA-REPO/`

## Catatan
- PDF dari tombol "Unduh PDF" berupa gambar (library html2canvas + jsPDF dari CDN, butuh internet). Untuk PDF dengan teks yang bisa diseleksi, pakai "Cetak" di laptop lalu Save as PDF.
- Riwayat dan data hanya ada di browser perangkat yang dipakai.

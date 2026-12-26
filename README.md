# temp-email.eu.cc — Email Sementara Multi Domain (terima saja)

Situs statis siap deploy (GitHub Pages). Domain **temp-email.eu.cc** terdaftar di GNAME
27 Dec 2026, kedaluwarsa 2027-12-27, total $0 (voucher). Belum live — DNS belum diarahkan.

## Fitur multi domain
- Domain aktif diambil langsung dari **dua penyedia**: mail.tm + mail.gw
  (`GET /domains` keduanya, digabung & dedupe). Jumlah domain tampil di hero
  ("N domain aktif") — mengikuti penyedia, bisa berubah sewaktu-waktu.
- Pilih domain lewat dropdown atau chip domain, nama sendiri atau acak,
  tombol 🎲 Acak untuk domain acak. Nama sudah dipakai (422) → otomatis
  dicoba lagi dengan suffix acak.
- **Banyak alamat tersimpan** di localStorage (`tm_accounts`): daftar
  "Alamat Saya", buka/salin/hapus per alamat, inbox terpisah per alamat.
  Migrasi otomatis dari format lama (`tm_addr`).
- Inbox auto-refresh 10 detik, baca email (dirender teks, aman dari script
  pengirim), deteksi kode OTP 4–8 digit + salin sekali klik, hapus email.
- Terima saja, tanpa kirim (sengaja, anti-spam/abuse, gratis tanpa API key).

## Catatan jujur
- Domain email yang bisa dipakai menerima adalah domain penyedia
  (mail.tm/mail.gw), **bukan** temp-email.eu.cc itu sendiri — domain sendiri
  baru bisa menerima email bila ada server MX/mailbox di belakangnya
  (berbayar/kelola sendiri), dan alamat @temp-email.eu.cc tidak dibuat di sini.
- Sebagian situs memblokir domain temp mail; solusinya ganti domain lain
  dari daftar — itu gunanya multi domain.
- Traffic tinggi tidak dijanjikan: butuh deploy + indexing + SEO + promo.

## Deploy (langkah parent/user)
1. Buat repo GitHub Pages, upload isi folder ini (file `CNAME` sudah berisi
   `temp-email.eu.cc`).
2. Di GNAME DNS temp-email.eu.cc: A `@` → 185.199.108.153, 185.199.109.153,
   185.199.110.153, 185.199.111.153; CNAME `www` → `<user>.github.io`.
   Jangan ganggu DNS cekresi.eu.cc (situs + email info@ terpisah).
3. GitHub Pages: custom domain temp-email.eu.cc, Enforce HTTPS.
4. Canonical/OG/sitemap/robots sudah mengarah ke https://temp-email.eu.cc/.
   Daftarkan Search Console + GA4 setelah live.
5. Iklan: Monetag + Adsterra banner/native DI BAWAH konten saja (ruang
   ditandai komentar di index.html), tanpa popup/push.

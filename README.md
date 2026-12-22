# Kasir Konter

Aplikasi web pencatatan top up dan kirim uang untuk konter (BCA, BRI, DANA, OVO).

## Fitur
- Dashboard total dan per jenis rekening, dengan menu samping berkelompok (BCA, DANA, dan lain-lain)
- Banyak rekening (tambah, arsipkan, pulihkan) dengan ringkasan total
- Catatan transaksi harian: jam, user ID, nama pengirim, nominal in, nominal out, biaya
- Total dan saldo berjalan otomatis; saldo akhir lanjut ke hari berikutnya
- Detail akun dengan sandi transfer terenkripsi (PBKDF2 + AES-GCM)
- Cari, hapus/batalkan, tempel dari Google Sheets, unduh CSV
- Tampilan laptop dan HP

## Menjalankan
Buka `index.html` di browser.

## Penyimpanan
Di luar claude.ai, data hanya tersimpan di browser yang dipakai (localStorage):
tidak tersinkron antar perangkat dan hilang kalau data browser dihapus.

## Rencana
- [x] Banyak rekening, masing-masing dengan saldo sendiri
- [ ] Database bersama dan login

Jangan commit data pelanggan, nomor rekening, sandi, atau kunci akses ke repo ini.

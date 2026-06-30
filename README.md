# ArusKas — Cash Flow Pribadi v2 Fixed

Versi ini dibuat sebagai revisi stabil. CSS dan JavaScript sudah disatukan langsung di `index.html`, sehingga menu Transaksi dan Laporan tidak bergantung pada file eksternal atau cache service worker lama.

## Cara pakai paling mudah

1. Ekstrak ZIP.
2. Masuk ke folder `cashflow-pribadi-app-v2-fixed`.
3. Klik dua kali `index.html`.

Tidak wajib menjalankan server lokal.

## Fitur utama

- Input natural: `kopi 7,5`, `api 50`, `gaji 5jt`, `jurnal 250`.
- Shortcut: kode pribadi untuk transaksi berulang.
- Transaksi: list transaksi, klik item untuk melihat detail, edit, duplikat, atau hapus.
- Laporan: Daily, Weekly, Monthly, Yearly, dan Rentang Tanggal.
- Diagram: Donut, Bar, dan Tren.
- Klik kategori pada diagram/rincian untuk membuka halaman Transaksi dengan filter kategori dan periode yang sama.
- Ekspor JSON dan CSV.
- Data tersimpan lokal di browser.

## Catatan perbaikan

Versi ini memakai key localStorage baru agar tidak konflik dengan data uji dari versi sebelumnya. Jika ingin memindahkan data lama, ekspor dari versi lama lalu impor manual dapat ditambahkan pada versi berikutnya.

# komunitasfilmkupang.github.io — situs event Komunitas Film Kupang

| Link | Isi |
|---|---|
| `/` | Daftar event yang sedang buka |
| `/bakatumu/` | Daftar BAKATUMU 2026 (dapat tiket QR) |
| `/bakatumu/scan.html` | Scanner petugas (butuh PIN) |
| `/bakatumu/kartu.html` · `poster.html` · `slip.html` | Bahan cetak |

**Kode sumber & catatan teknis** ada di repo [`ceritaryans/tiket`](https://github.com/ceritaryans/tiket) — itu juga **link uji** permanen (`ceritaryans.github.io/tiket`, data selalu dicatat sebagai UJI).
Folder event di sini disalin dari repo itu dengan `./terbitkan.sh <event>` — jangan edit langsung di sini.

**Event baru:** salin Sheet event lama (File → Make a copy, ikut script-nya) → Deploy web app baru → `./terbitkan.sh <event-baru>` → ganti URL di `<event-baru>/js/config.js` dan logo di `<event-baru>/img/` → tambah kartu event di `index.html`.

Tidak ada PIN, ID Sheet, atau data peserta di repo ini.

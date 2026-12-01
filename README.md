# Undangan Pernikahan Online

Halaman undangan satu file (`index.html`), tema maroon–krem: sampul dengan nama tamu, hitung mundur, ayat, profil mempelai, love story, akad & resepsi, live streaming, galeri, wedding gift (rekening + alamat, tombol salin), ucapan & konfirmasi kehadiran, dan penutup.

## Cara mengubah isi
Buka `index.html`, cari objek `CONFIG` di bagian `<script>`, lalu ubah nama, tanggal, lokasi, rekening, cerita, dan foto.

- **Foto**: taruh file di folder `img/`, lalu isi path-nya, mis. `photos: { cover: "img/cover.jpg", ... }`, `groom.photo`, `bride.photo`, `events[i].photo`, `gallery: [...]`. Foto yang kosong tampil sebagai placeholder.
- **Musik**: isi `music: "audio/lagu.mp3"`. Musik mulai saat tamu menekan "Buka Undangan".
- **Nama tamu / kirim undangan**: buka `/kirim` (mis. `https://sifayoga.web.id/kirim`), tempel daftar tamu (satu per baris, nomor WA opsional setelah koma), lalu tekan **Kirim WA** per tamu. Link berbentuk `/?to=Nama+Tamu`; nama tampil di sampul dan otomatis terisi di form ucapan.
- **Ucapan untuk semua tamu**: tanpa backend, ucapan hanya tersimpan di browser tamu itu sendiri. Pasang `apps-script.gs` di Google Sheets (langkah ada di bagian atas file itu), lalu isi `rsvpEndpoint` dengan Web app URL-nya. Ucapan bisa dihapus dengan menghapus barisnya di Sheet.

## Integrasi Buku Tamu Lembar Kabar

Dengan blok `guestbook` di `CONFIG` (dalam `index.html`), ucapan dan RSVP tersimpan di buku tamu acara (Supabase), sehingga semua tamu melihat daftar yang sama, mempelai bisa memoderasi dan mengekspornya, dan tamu yang datang bisa check-in di kiosk dengan QR. Blok ini menggantikan `rsvpEndpoint`; bila dikosongkan, perilaku lama (Google Apps Script atau penyimpanan di perangkat) tidak berubah.

```js
guestbook: { url: "https://PROYEK.supabase.co", anonKey: "ANON_KEY", slug: "sifa-yoga", appUrl: "https://bukutamu.lembarkabar.web.id" },
```

Salin nilainya dari dasbor buku tamu, **Pengaturan > Integrasi undangan**. `slug` wajib diisi. Acara perlu fitur `embed` (dan `rsvp` untuk konfirmasi kehadiran). `anonKey` adalah kunci publik Supabase yang memang boleh tampil di halaman. Isi `appUrl` agar QR memuat tautan `/<slug>/u/<kode>`.

- **Tautan personal**: bila `?to=` berbentuk kode tamu (6 atau 8 karakter; tab *QR undangan* di dasbor), sampul menyapa tamu dengan namanya, nama terisi otomatis, pilihan jumlah tamu dibatasi jatahnya, ucapan ditautkan ke kodenya, dan muncul kartu **check-in** berisi QR (hanya bila paket acara menyertakan QR). Kode tak dikenal dan nama biasa disapa seperti biasa.
- Di mode ini ucapan wajib diisi, tidak ada pilihan "ragu" (buku tamu hanya mengenal hadir atau tidak hadir), dan daftar menampilkan 200 ucapan terbaru yang menyegarkan diri tiap 60 detik. Bila acara belum mulai, sudah selesai, diarsipkan, atau fiturnya mati, formulir diganti kalimat singkat.
- Halaman harus dibuka lewat `http(s)` (bukan `file://`). Folder `vendor/` (`guestbook-client.js`, `qrcode.mjs`) harus ikut di-deploy; isinya salinan tanpa perubahan, jangan diedit.

## Hosting
Aktifkan GitHub Pages (Settings → Pages → Deploy from branch) atau upload ke Netlify/Vercel. Tidak perlu proses build.

## Daftar tamu dari Excel
`tools/buat_link_tamu.py` membuat template Excel daftar tamu dan memprosesnya menjadi daftar link per tamu
dengan tombol "Kirim WA":

```
python tools/buat_link_tamu.py template "Template Daftar Tamu.xlsx"
python tools/buat_link_tamu.py proses "Daftar Tamu (terisi).xlsx" "Link Tamu.xlsx"
```
Domain undangan diatur di `DOMAIN` di dalam skrip. File Excel berisi data tamu sebaiknya tidak di-commit.

## Layar Ucapan Bertema (`C:/Program Files/Git/layar/`)

Layar proyektor untuk hari acara, bertema Merah Delima (hitam dengan bulan merah, Bodoni dan tulisan tangan krem). Mesinnya dipakai bersama dari buku tamu Lembar Kabar (`vendor/guestbook-layar.js`); tampilannya ada di `layar/`.

- Alamat: `C:/Program Files/Git/layar/`. Membaca blok `guestbook` di blok `CONFIG` di `index.html` yang sama dengan undangan. Acara perlu fitur **Layar ucapan** (`layar`) menyala.
- Dua tampilan: `spotlight` (satu ucapan besar, bawaan) dan `wall` (dinding 3x3 ucapan terbaru). Pilih lewat `?mode=wall` atau `?wall`. Papan ketik: `F` layar penuh, `M` ganti tampilan, `Spasi` ucapan berikutnya.
- Pratinjau tanpa server: `C:/Program Files/Git/layar/?demo` memutar umpan contoh. Tanpa blok `guestbook`, layar juga masuk mode demo. Alamat menerima `?poll=` dan `?dwell=` (milidetik).
- Pasang di dasbor buku tamu: **Pengaturan > Alamat layar ucapan bertema** isi `https://DOMAIN-UNDANGANC:/Program Files/Git/layar/`. Tombol "Layar ucapan" di tab Ringkasan lalu membuka layar ini.
- `vendor/guestbook-layar.js` (dan `.d.ts`) adalah salinan byte-identik dari `public/embed/` repo `lembar-digital-guestbook` (commit `f42b24a`); jangan diedit, timpa bila mesin diperbarui.
- Layar membaca konfigurasinya langsung dari blok `const CONFIG = { ... };` di `index.html` (lewat `fetch`), jadi blok `guestbook` cukup diisi sekali dan nama, urutan mempelai, serta tanggal ikut undangan. Jangan menghapus penanda `const CONFIG = {` dan penutup `};` di barisnya sendiri.

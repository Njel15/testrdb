# Panduan GitHub Pages — Redo Daeng Badji

Website ini memiliki enam halaman terpisah dengan navigasi lokal: Home, Workshop, Gallery, Ciptaan Lagu, YouTube, dan Contact. Tidak ada menu Jadwal pelayanan atau kalender.

- Home: banner, Instagram, YouTube, profil, dan nominasi AMI.
- Workshop: materi Restore, Develop, Build, target peserta, pilihan nama program, dan WhatsApp.
- Gallery: halaman album foto dan dokumentasi.
- Ciptaan Lagu: 70 judul/versi; LEGA dan Hidup Bebas di urutan pertama.
- YouTube: LEGA, video pilihan, dan player unggahan terbaru otomatis.
- Contact: form Nama, Email, No. HP, dan Pesan dengan tombol **Kirim E-mail** (membuka draf Gmail ke rdbministry@gmail.com) dan **Kirim WA** (membuka WhatsApp ke 0812 1633 9990). Isi form disiapkan sebagai draf; pengunjung menekan Kirim di Gmail atau WhatsApp.

## Upload ke GitHub Pages

1. Ekstrak `redo-github-pages.zip`.
2. Upload **semua isi** hasil ekstrak ke root repository: enam file HTML, folder `assets`, `.nojekyll`, dan README.
3. Di GitHub buka **Settings → Pages**. Pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Buka alamat Pages setelah proses publikasi selesai. Jangan upload `index.html` saja karena gambar, stylesheet, JavaScript, dan halaman lain berada di file terpisah.

## Video baru dan fitur dinamis

Player YouTube pertama memakai playlist upload publik channel. Saat video baru dipublikasikan di channel resmi, video terbaru akan muncul di player itu otomatis. Daftar kartu setelahnya adalah snapshot saat paket diekspor.

GitHub Pages hanya melayani file statis dan tidak menjalankan API/database. Pengelolaan album/foto Gallery dan pengaturan admin membutuhkan aplikasi dengan server. Source Next.js tersedia di `redo-website-source.zip`; file rahasia `.env` tidak disertakan.

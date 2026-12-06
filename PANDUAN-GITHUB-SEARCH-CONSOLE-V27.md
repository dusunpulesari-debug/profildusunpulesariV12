# Paket Upload GitHub Pages + Google Search Console — V27

## Isi paket
- Seluruh halaman website V26 dan aset yang menyertainya.
- Struktur aset tetap dipertahankan di folder `assets/`.
- `sitemap.xml` berisi seluruh halaman utama website.
- `robots.txt` mengizinkan perayapan dan menunjuk sitemap.
- Canonical URL ditambahkan ke setiap halaman utama.

## Upload ke GitHub Pages
1. Ekstrak ZIP ini di komputer.
2. Buka folder hasil ekstrak. Pastikan `index.html`, `assets/`, `sitemap.xml`, dan `robots.txt` terlihat pada tingkat teratas.
3. Di repository `profildusunpulesariV9`, unggah **isi folder hasil ekstrak**, bukan folder pembungkusnya.
4. Jika GitHub menanyakan penggantian file, pilih replace/overwrite untuk file website yang sama.
5. Commit ke branch `main`.
6. Buka Settings → Pages dan pastikan sumber publikasi `main` dan folder `/(root)`.
7. Tunggu deployment selesai, lalu uji: `/`, `/assets/hero/hero-beranda.webp`, `/sitemap.xml`, dan `/robots.txt`.

## Google Search Console
1. Buka Google Search Console: https://search.google.com/search-console
2. Tambahkan properti **URL prefix**: `https://dusunpulesari-debug.github.io/profildusunpulesariV12/`
3. Pilih metode verifikasi HTML tag atau HTML file. Selesaikan verifikasi sesuai token/file unik yang diberikan Google. Token verifikasi bersifat khusus untuk akun/properti sehingga tidak dapat dibuat sebelumnya di paket ini.
4. Setelah properti terverifikasi, buka menu **Sitemaps**.
5. Masukkan `sitemap.xml`, lalu kirim.
6. Gunakan **URL Inspection** untuk memeriksa URL beranda dan halaman penting, lalu pilih Request Indexing bila tersedia.

## Catatan
- Sitemap membantu Google menemukan halaman, tetapi tidak menjamin halaman langsung terindeks atau mendapat peringkat tertentu.
- Jangan mengubah nama folder `assets` atau memindahkan isinya.
- Semua URL di sitemap menggunakan alamat GitHub Pages di atas. Jika alamat publik berubah, canonical, sitemap, dan robots.txt perlu diperbarui.

# Website Jurusan TKJ – SMK Muhammadiyah 1 Yogyakarta

Website statis yang sudah direvisi berdasarkan desain website pertama dan materi konten dari website kedua.

## Isi
- `index.html` — halaman utama
- `css/style.css` — tampilan dan tata letak responsif
- `js/script.js` — konten card, galeri, dan interaksi
- `images/` — logo grafis TKJ dan foto cuplikan Instagram dan video dokumentasi lokal

## Upload ke GitHub Pages
1. Ekstrak ZIP ini.
2. Upload seluruh isi folder hasil ekstrak ke root repository GitHub (file `index.html` harus berada langsung di root).
3. Buka **Settings → Pages**.
4. Pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu simpan.
5. Tunggu proses deploy selesai.

Website memakai Google Fonts dari CDN. Jika CDN tidak tersedia, font akan menggunakan font sistem sebagai cadangan.


Navigasi desktop dibuat ringkas dalam satu baris; pada layar lebih kecil, menu berubah menjadi tombol menu. Bagian video dokumentasi sekolah umum dihilangkan agar fokus website tetap pada jurusan TKJ.

## Fitur tambahan
- Video pembelajaran yang berfokus pada materi TKJ (referensi eksternal).
- Peta Google Maps tertanam berdasarkan koordinat lokasi sekolah.
- Tombol telepon dan email pada bagian kontak.
- Tautan media sosial resmi sekolah yang dapat diverifikasi.
- Portofolio praktik/karya dengan filter kategori Jaringan, Server, dan IoT.
- Variasi latar antarseksi agar tampilan tidak monoton.

Catatan: bagian portofolio menggunakan dokumentasi praktik yang tersedia. Ganti/tambah foto dan deskripsi dengan hasil karya final siswa yang sudah dikonfirmasi. Tautan media sosial dokumentasi mengarah ke Instagram @muhiyonetworker.


## Media Instagram
- Foto thumbnail di `images/instagram-*.jpg` diambil dari cuplikan video Instagram yang disediakan.
- Video di `videos/instagram-*.mp4` diputar secara lokal, sehingga tidak memunculkan error konfigurasi embed YouTube.
- Pastikan izin publikasi ulang dari pemilik akun/konten sebelum situs dipublikasikan.

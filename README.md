# The Bakery Shop

Website ini adalah company profile untuk toko kue dan roti fiktif bernama **The Bakery Shop** yang ada di Pontianak. Web ini dibuat cuma pakai HTML5 dan CSS eksternal (tanpa JavaScript) buat nampilin menu roti harian, kue ulang tahun, kue kering, daftar harga paket, info bahan serta alergen, sampai form pemesanan kue custom.

---

## Lembar Konsep Usaha

* **Jenis Usaha & Ciri Khas:** Toko kue dan roti (*Bakery Shop*). Ciri khas toko kami itu semua roti dan kuenya dipanggang fresh tiap pagi jam 05.00 WIB pakai mentega asli tanpa pengawet, terus di webnya juga dikasih info bahan dan alergen yang jelas buat tiap produk.
* **Lokasi & Tahun Berdiri:** Jl. Sungai Raya Dalam No. 28, Pontianak (berdiri sejak 2022).
* **Pendiri:** Clara Wijaya (tokoh fiktif).
* **Target Pelanggan:** Keluarga di Pontianak yang cari roti buat sarapan, orang yang mau pesan kue ulang tahun custom, sama pembeli kue kering toples buat acara atau hari raya.
* **3 Warna Utama & Alasannya:**
  1. **Cokelat Tua (`#5c3a21`):** Mirip warna cokelat panggang dan kulit roti yang baru matang, dipakai buat header, footer, dan teks judul biar kelihatan jelas dan hangat.
  2. **Karamel Emas (`#d97706`):** Mirip warna keemasan permukaan croissant yang baru keluar dari oven, dipakai buat warna tombol dan tanda menu yang lagi dibuka.
  3. **Krem Vanilla (`#fdf8f5`):** Mirip warna krim vanilla dan adonan susu, dipakai buat background utama biar nyaman di mata dan nggak silau pas dibaca.

---

## Anggota Kelompok dan Pembagian Halaman

Kelompok 4 — Kelas X TKJ (SMK Kristen Immanuel Pontianak):

1. **Kenzie (Anggota 1):** Bikin kerangka awal folder (`styles/global.css`, `README.md`), halaman Beranda (`index.html`), dan halaman Kontak (`pages/contact.html`).
2. **Ajust (Anggota 2):** Ngerjain halaman Tentang Kami (`pages/about.html`) dan halaman Galeri (`pages/gallery.html`).
3. **William (Anggota 3):** Ngerjain halaman Produk (`pages/products.html`) dan halaman Harga & Paket (`pages/pricing.html`).
4. **Stevanie (Anggota 4 - Halaman Khusus Toko Kue):** Ngerjain halaman Pesan Custom (`pages/custom-order.html`) dan halaman Bahan & Alergen (`pages/ingredients.html`).

---

## Cara Menjalankan Website

1. Buka link repository GitHub ini, lalu klik tombol **Code** -> **Download ZIP** (atau clone pakai terminal: `git clone https://github.com/kenzie012-glitch/SAS_PWD_KELOMPOK4_XTKJ1.git`).
2. Ekstrak folder ZIP-nya kalau download lewat browser.
3. Buka foldernya, terus klik dua kali file **`index.html`** buat langsung dibuka di browser (Chrome/Edge), atau buka pakai Live Server di VS Code.

---

## Struktur Folder

```text
SAS_PWD_KELOMPOK4_XTKJ1/
├── index.html
├── README.md
├── assets/
│   └── images/
│       ├── logo/
│       ├── hero/
│       ├── about/
│       ├── products/
│       └── gallery/
├── pages/
│   ├── about.html
│   ├── products.html
│   ├── pricing.html
│   ├── gallery.html
│   ├── custom-order.html
│   ├── ingredients.html
│   └── contact.html
└── styles/
    ├── global.css
    ├── index.css
    ├── about.css
    ├── products.css
    ├── pricing.css
    ├── gallery.css
    ├── custom-order.css
    ├── ingredients.css
    └── contact.css
# LUMOS — Audit Performa Beranda

## 1. Project Information

| Informasi | Keterangan |
| --- | --- |
| Proyek | LUMOS, website belajar bahasa Inggris |
| Tugas | Day 40 · Web Performance in Front End |
| Teknologi | React, Vite, Tailwind CSS dan DummyJSON |
| Repository | `https://github.com/Ahsan-code43/Deployment-Project-Lumos/tree/day-40-performance` |
| Link Deployment |https://deployment-project-lumos.vercel.app/

## 2. Baseline Audit
| Bukti Lighthouse | Performance / 100 | LCP (detik) | CLS | TBT (ms) |
| --- | ---: | ---: | ---: | ---: |
| [Before 1](performance/before1.html) | 72 | 36,5 | 0,000 | 0 |
| [Before 2](performance/before2.html) | 63 | 36,5 | 0,201 | 0 |
| [Before 3](performance/before3.html) | 63 | 36,4 | 0,201 | 0 |

Ketiga audit mencatat Accessibility 100, Best Practices 92 dan SEO 83. Angka pada tabel mengikuti pembulatan yang ditampilkan Lighthouse.

## 3. Analisis permasalahan
Konten pertama muncul setelah sekitar 2,3 detik, tetapi foto utama baru terlihat setelah **36,4–36,5 detik**. Bagian **LCP breakdown** menunjukkan bahwa foto merupakan elemen terbesar di layar.`Hero.jsx`memuat foto `hero.png` sebesar 2,46 MB, ukuran terlalu besar sehingga perlu diperkecil lagi ukrannya.

## 4. Optimasi pertama: memperkecil gambar

| File atau folder | Perubahan |
| --- | --- |
| `public/assets/` | Tujuh gambar diubah ke WebP. Ukuran total turun dari 10,24 MB menjadi 333 KB. |
| `src/components/Hero.jsx` | Foto utama diprioritaskan. Ukurannya turun dari 2,46 MB menjadi 124,4 KB. |
| `src/components/Navbar.jsx` | Logo memakai WebP dan diberi ukuran. |
| `src/data/lumosData.js` | Lokasi tiga foto program diperbarui ke file WebP. |
| `src/components/ProgramSection.jsx` | Foto program diload saat mendekati layar dengan `loading="lazy"`. |

## 5. Bukti Lighthouse optimasi pertama

[Optimisasi Pertama](performance/after1.html)

| Performance | Accessibility | Best Practices | SEO | LCP | CLS | TBT |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 82 | 100 | 92 | 83 | 3,5 detik | 0,150 | 30 ms |

### 5.1 Analisis hasil optimasi pertama

Foto utama tampil sekitar **33 detik lebih cepat** dibandingkan tiga pengujian awal. Namun, browser masih harus menungu react berjalan sebelum mencapai foto tersebut.

Halaman juga masih bergeser. Lighthouse menandai ukuran logo dan  font sebagai kemungkinan penyebabnya. Pemeriksaan SEO menunjukkan bahwa beranda belum memiliki deskripsi.

## 6. Optimasi kedua: mempercepat tampilan awal

| File | Perubahan |
| --- | --- |
| `public/assets/hero-mobile.webp` | Menambahkan foto berukuran 37,6 KB untuk layar kecil. |
| `src/components/Hero.jsx` | Browser dapat memilih ukuran foto sesuai layar. |
| `index.html` | Memuat gambar dan font lebih awal, serta menambahkan deskripsi dan ikon halaman. |
| `src/components/Navbar.jsx` | Menetapkan ruang untuk logo dan mengatur lebar menu agar tidak mudah bergeser. |
| `public/fonts/plus-jakarta-sans.woff2` dan `src/style.css` | Memuat font langsung dari proyek. |

## 7. Bukti Lighthouse optimasi kedua

[Optimisasi Kedua](performance/after2.html)

| Hasil | Optimasi 1 | Optimasi 2 |
| --- | ---: | ---: |
| Performance | 82 | **96** |
| Accessibility | 100 | **100** |
| Best Practices | 92 | **96** |
| SEO | 83 | **92** |
| LCP | 3,5 detik | 2,6 detik |
| CLS | 0,150 | 0,000 |
| TBT | 30 ms | 120 ms |

**Skor Performance naik dari 82 ke 96.** Keempat kategori sudah hijau.

### Pemeriksaan fitur, aksesibilitas dan SEO

- **Fitur:** dalam pengujian dengan data simulasi, nama mentor pada kartu pertama di halaman kedua sesuai dengan nama di halaman detail.
- **Aksesibilitas:** Foto utama memiliki keterangan “Belajar bahasa Inggris bersama LUMOS”.
- **SEO:** pemeriksaan judul dan deskripsi halaman lolos pada optimasi kedua.



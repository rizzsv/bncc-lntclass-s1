# Savoré — Modern Indonesian Kitchen

Halaman menu restoran statis untuk tugas **BNCC BINUS — Learning Session 2**. Dibangun hanya dengan HTML5 dan CSS3 (tanpa JavaScript, framework, atau build tool).

## Deskripsi

Savoré adalah restoran Indonesia modern fiktif. Halaman ini menampilkan identitas restoran, tiga kategori menu (hidangan utama, minuman, penutup) dalam bentuk tabel, dan formulir pemesanan/reservasi demonstrasi.

## Fitur

- Hero editorial dengan identitas merek, logo SVG, dan fotografi makanan.
- Tiga tabel menu dengan kolom **No / Nama Menu / Harga**, baris selang-seling, dan efek hover.
- Seksi "Dari Meja Kami" (blok hijau tua) berisi tiga hidangan unggulan dengan foto.
- Formulir pesanan: nama (teks), email, catatan (textarea), tombol kirim. Validasi bawaan HTML (`required`, `type="email"`).
- Tata letak responsif: 1 kolom di mobile, 2 kolom di tablet, 3 kolom di desktop. Tidak ada overflow horizontal sampai lebar 320px.
- Aksesibilitas: heading berurutan, landmark semantik, `scope` pada header tabel, label form terhubung, focus indicator terlihat, skip link.

## Teknologi

- HTML5 semantik (`header`, `nav`, `main`, `section`, `footer`, `table`, `form`).
- CSS3: custom properties (design token), Grid, Flexbox, `clamp()`, media query.
- Google Fonts: Playfair Display (heading) dan DM Sans (body).

## Struktur Folder

```
restaurant-menu/
├── index.html
├── css/
│   └── style.css
├── assets/
│   ├── logo.svg
│   └── images/
│       ├── hero-mangrove.jpg
│       ├── dish-nasi-goreng.jpg
│       ├── dish-nasi-ayam-bakar.jpg
│       ├── dish-beef-rendang.jpg
│       ├── dish-iga-bakar-madu.jpg
│       ├── drink-kopi-susu-aren.jpg
│       ├── drink-es-jeruk-nipis.jpg
│       └── dessert-klepon.jpg
└── README.md
```

## Cara Menjalankan

1. Buka `index.html` langsung di browser, atau
2. Jalankan server lokal dari folder proyek:

```bash
python3 -m http.server 8099
```

lalu buka `http://localhost:8099`.

## Perilaku Formulir

Formulir ini **demonstrasi** dan tidak mengirim pesanan ke sistem mana pun. `action="#"` dengan `method="get"` berarti menekan tombol kirim hanya memuat ulang halaman setelah validasi browser. Tidak ada klaim bahwa pesanan diterima; catatan tersebut juga ditulis di halaman.

## Atribusi Aset

Foto dari [Unsplash](https://unsplash.com) dan [Pexels](https://www.pexels.com), lisensi bebas pakai (Unsplash License / Pexels License):

| File | Sumber |
| --- | --- |
| `hero-mangrove.jpg` | Unsplash — `images.unsplash.com/photo-1544025162-d76694265947` |
| `dish-nasi-goreng.jpg` | Unsplash — `images.unsplash.com/photo-1512058564366-18510be2db19` |
| `dish-iga-bakar-madu.jpg` | Unsplash — `images.unsplash.com/photo-1603133872878-684f208fb84b` |
| `dish-nasi-ayam-bakar.jpg` | Pexels — `pexels.com/photos/37179941` |
| `dish-beef-rendang.jpg` | Pexels — `pexels.com/photos/37081040` |
| `drink-kopi-susu-aren.jpg` | Pexels — `pexels.com/photos/312418` |
| `drink-es-jeruk-nipis.jpg` | Pexels — `pexels.com/photos/96974` |
| `dessert-klepon.jpg` | Pexels — `pexels.com/photos/35685622` |

`assets/logo.svg` dibuat sendiri (monogram vektor).

## Catatan

- Restoran, alamat, nomor telepon, dan harga bersifat fiktif untuk keperluan tugas.
- Nama menu mengikuti daftar yang ditentukan tugas, jadi beberapa foto bersifat representatif terhadap masakan Indonesia dan tidak selalu identik satu-satu dengan nama menunya.

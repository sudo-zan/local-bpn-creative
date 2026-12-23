# 11. Pencarian Lokal dan Data Terstruktur: Balikpapan, id, dan en

## Definisi

Local Search and Structured Data adalah cara mesin pencari memahami bisnis sebagai entitas nyata di tempat tertentu. Data terstruktur, ditulis sebagai JSON-LD dengan vocabular schema.org, menyatakan fakta bisnis dalam format yang bisa dibaca mesin, bukan ditebak dari teks halaman.

## Fakta yang harus konsisten

Dari company profile di `local-bpn-creative.pdf`:

- Nama: Local BPN Creative
- Tagline: Be Creative & Infinity Idea
- Alamat: Jl. Bukti Cinta Damai VI, Kel. Damai, Kec. Balikpapan Kota, Balikpapan, Kalimantan Timur
- Telepon dan WhatsApp: 0813-5084-1828 (dalam data terstruktur gunakan format internasional: +62 813-5084-1828)
- Email: localbpncreative@gmail.com
- Instagram: @localbpncreative
- Bidang: corporate merchandise, souvenir, apparel custom, percetakan custom
- Berdiri sejak 2024

Nama, alamat, telepon, dan jam buka harus sama persis di halaman yang terlihat, di Google Business Profile, dan di data terstruktur. Jika satu sumber berbeda, mesin pencari akan menandai data itu sebagai tidak dapat diandalkan. Jangan menandai data yang tidak tampil di halaman.

## Aturan data terstruktur

1. Pakai tipe `LocalBusiness` jika tidak ada subtip yang benar-benar cocok. Jangan memaksa subtip yang salah hanya karena terdengar lebih spesifik.
2. Gunakan JSON-LD, bukan microdata atau RDFa. JSON-LD hidup dalam satu blok skrip terpisah dan lebih mudah dijaga.
3. Field wajib: `name` dan `address` sebagai objek `PostalAddress` dengan `streetAddress`, `addressLocality`, `addressRegion`, `postalCode`, dan `addressCountry` sejauh tersedia.
4. Field yang disarankan: `telephone` dengan kode negara, `url`, `openingHoursSpecification` dengan `dayOfWeek`, `opens`, dan `closes`, `geo` dengan presisi minimal lima tempat desimal, `image` berupa foto nyata, `areaServed` untuk Balikpapan dan Kalimantan Timur, `sameAs` untuk Instagram dan profil resmi, serta `inLanguage` untuk `id` dan `en`.
5. Koordinat harus diambil dari pencarian alamat nyata di peta, bukan dari ingatan atau pin tetangga. Titik yang meleset satu blok dapat membuat mesin meragukan data lain.
6. Jangan memakai `aggregateRating` untuk ulasan tentang bisnis sendiri. Google hanya merekomendasikannya untuk situs yang mengumpulkan ulasan tentang bisnis lokal lain. Tampilkan ulasan nyata di halaman tanpa markup jika membantu pengunjung memutuskan.
7. Jangan mempublikasikan alamat jalan yang disembunyikan di Google Business Profile. Berikan bagian alamat yang ditampilkan, seperti kota, kode pos, dan negara, dan gunakan `areaServed` untuk wilayah yang dilayani.
8. Validasi di dua tempat: Schema Markup Validator untuk validitas schema.org, dan Rich Results Test untuk persyaratan Google. Setelah live, periksa lagi lewat URL Inspection di Search Console.

## Bahasa id dan en

1. Buat halaman khusus untuk setiap bahasa, misalnya struktur `/id/` dan `/en/`, bukan mengandalkan terjemahan otomatis browser.
2. Hubungkan halaman yang setara dengan `hreflang`, termasuk versi `x-default` yang menunjuk ke Bahasa Indonesia sebagai default.
3. Terjemahkan detail yang terlihat secara akurat di setiap versi: nama, alamat, jam, dan deskripsi layanan harus cocok dengan markup di halaman itu.
4. Gunakan `lang="id"` pada halaman Indonesia dan `lang="en"` pada halaman Inggris.
5. URL kanonikal harus menunjuk ke versi bahasa yang benar, bukan ke halaman lain.

## Judul dan meta yang spesifik

Hindari judul generik seperti "Website Local BPN Creative". Judul yang baik menyebut bidang, tempat, dan pembeda yang bisa diperiksa, misalnya "Merchandise Custom dan Percetakan di Balikpapan | Local BPN Creative". Gunakan kata kunci lokal yang natural, seperti merchandise custom Balikpapan, souvenir perusahaan, apparel custom, dan percetakan Balikpapan, tanpa pengisian kata kunci. Meta deskripsi harus menyebutkan layanan, wilayah, dan satu bukti, bukan kata sifat kosong.

## Daftar periksa sebelum live

- [ ] Apakah nama, alamat, telepon, dan jam sama di halaman, Google Business Profile, dan JSON-LD?
- [ ] Apakah koordinat diambil dari peta dan diperiksa?
- [ ] Apakah `openingHoursSpecification` mencerminkan jam yang benar-benar ditampilkan?
- [ ] Apakah ada `aggregateRating` untuk ulasan sendiri? Harus tidak ada.
- [ ] Apakah `hreflang` dan URL kanonikal menghubungkan versi id dan en dengan benar?
- [ ] Apakah data terstruktur lulus Schema Markup Validator dan Rich Results Test?
- [ ] Apakah gambar di markup dapat diakses dan mewakili isi yang ditandai?
- [ ] Apakah judul dan meta spesifik, bukan generik?

## Sumber

- Google Search Central, "Local Business (LocalBusiness) Structured Data", https://developers.google.com/search/docs/appearance/structured-data/local-business
- SEO Elite Agency, "Local Business Schema Guide", https://seoeliteagency.com/ultimate-guide-to-local-business-schema/
- Juiced Digital, "Local Business Schema Setup Guide for Agencies", https://juiceddigital.com/local-business-schema/
- FOXVISITS, "LocalBusiness Schema Markup Step-by-Step Guide", https://www.foxvisits.com/en/insights/local-business-schema-markup
- Bschool, "How to Create and Implement Local Business Schema on a Website", https://codestratzbschool.com/blog/seo/how-to-create-and-implement-local-business-schema/

# 22. Preferensi Responsif: 300 sampai 1200+ Piksel

## Keputusan yang dipilih

Situs dibangun mobile-first, dari 300 piksel ke atas, dengan breakpoint yang ditentukan oleh isi, bukan oleh perangkat. Tidak ada breakpoint yang disalin dari daftar perangkat. Breakpoint ditambahkan saat isi mulai terlihat sesak, baris teks terlalu panjang, atau baris menjadi terlalu sempit saat jendela diperlebar perlahan.

## Sistem breakpoint yang dipilih

| Jangkauan | Nama | Peran |
|---|---|---|
| 300 sampai 479px | Kompak | Ponsel kecil. Satu kolom, tombol lebar penuh, target sentuh besar |
| 480 sampai 767px | Ponsel | Ponsel modern portrait. Satu kolom, grid katalog auto-fit |
| 768 sampai 1023px | Tablet | Dua kolom di tempat isi mendukungnya, sidebar muncul |
| 1024 sampai 1279px | Laptop | Grid penuh, navigasi primer terlihat |
| 1200px ke atas | Desktop | Kanvas utama. Container maksimum, grid 12 kolom dari `13-editorial-grid-system.md` |

Aturan yang mengunci sistem:

- Gaya dasar adalah gaya ponsel, tanpa media query. Media query `min-width` menambah kompleksitas saat layar membesar.
- Breakpoint dinyatakan dalam `rem` atau `em`, bukan piksel, agar mengikuti preferensi ukuran font pengguna dan zoom browser. Jangan mencampur piksel dan rem dalam satu basis kode tanpa alasan yang disengaja.
- Tiga sampai lima breakpoint utama cukup. Tambahkan breakpoint hanya saat isi menuntutnya.
- Jangan hanya menguji pada lebar preset. Geser jendela perlahan dari sempit ke lebar, karena masalah tata letak sering bersembunyi di antara preset.
- Wajib ada meta viewport `width=device-width, initial-scale=1`. Jangan pakai `user-scalable=no` atau `maximum-scale` rendah, karena itu mencegah pembaca dengan gangguan penglihatan memperbesar halaman.

## Teknik yang dipilih

1. Grid fluida dengan `repeat(auto-fit, minmax(min(280px, 100%), 1fr))`. Pelindung `min(..., 100%)` mencegah overflow pada viewport yang sangat sempit. Grid katalog portofolio memakai pola ini, bukan media query untuk setiap jumlah kolom.
2. Tipografi fluida dengan `clamp()`, selalu dengan lantai `rem` dan maksimum setidaknya dua kali minimum agar teks masih dapat membesar ke 200% menurut WCAG 1.4.4. Contoh: `font-size: clamp(2rem, 1rem + 4vw, 4rem)`.
3. Jarak fluida: `padding: clamp(1rem, 4vw, 3rem)`. Ketat di ponsel, lapang di layar besar.
4. Panjang baris dibatasi dengan `max-width: 65ch` pada teks isi, agar paragraf tidak membentang selebar monitor besar.
5. Container query untuk komponen yang dapat diletakkan di konteks berbeda. Kartu yang lebar penuh di feed blog tetapi sempit di sidebar 300px harus memutuskan sendiri, berdasarkan lebar wadahnya, bukan viewport. Gunakan media query untuk struktur halaman, container query untuk komponen yang dapat dipakai ulang.
6. Gambar fluida: `max-width: 100%; height: auto;`, atribut `width` dan `height` eksplisit, dan `srcset` dengan `sizes` yang jujur. Browser memilih file yang dibutuhkan, termasuk kepadatan piksel retina.
7. Jangan memakai navigasi hanya hover di ponsel. Ganti menu hover kompleks dengan menu yang dapat dibuka dan ditutup, dengan tombol penutup yang jelas.

## Penerapan ke LBC

- Hero asimetris 8/4 di desktop runtuh menjadi satu kolom di ponsel, tetapi mempertahankan satu asimetri: headline di-indent atau gambar full-bleed, agar kepribadian tidak hilang.
- Mosaik portofolio feature, tall, wide, standard diatur ulang menjadi tumpukan dua kolom di layar kecil, seperti di `13-editorial-grid-system.md`.
- Grid katalog memakai `auto-fit` dengan minimum 280px, sehingga ponsel mendapat satu kolom dan desktop mendapat beberapa kolom tanpa media query khusus.
- Formulir konsultasi memakai label rata atas dan target sentuh setidaknya 44px, lihat `09-ai-forms-and-conversion.md`.
- Header selalu menunjukkan telepon dan WhatsApp, termasuk di ponsel. Jangan sembunyikan jalur kontak di balik menu.

## Daftar periksa penerimaan

- [ ] Tidak ada scroll horizontal pada 300px, termasuk saat zoom 400%
- [ ] Diuji dengan menyeret jendela dari 300 ke 1600px, bukan hanya preset perangkat
- [ ] Breakpoint dinyatakan dalam rem atau em, dan diberi nama menurut tingkatan isi, bukan perangkat
- [ ] Tipografi memakai `clamp()` dengan lantai rem dan maksimum setidaknya dua kali minimum
- [ ] Grid katalog memakai `auto-fit` dengan pelindung `min(..., 100%)`
- [ ] Kartu memakai container query, bukan hanya media query
- [ ] Semua gambar punya `width`, `height`, dan `srcset` dengan `sizes` yang benar
- [ ] Diuji pada iPhone Safari, Android Chrome, tablet, dan ponsel kelas menengah yang lebih lambat

## Sumber

- WebHelp Agency, "Responsive Breakpoints: The Only Guide You Need in 2026", https://webhelpagency.com/blog/responsive-breakpoints/
- GopherTrunk, "Responsive design", https://gophertrunk.org/learn/web-dev/responsive-design/
- eDesignify, "Modern Responsive Web Layouts: HTML and CSS Guide", https://edesignify.com/blogs/responsive-web-layout-tutorial-for-modern-designs-step-by-step
- Tiberius Digital, "Responsive Web Design in 2026: Building Sites That Work on Every Screen", https://www.tiberius.co.nz/wiki/responsive-web-design-mobile-first-2026/
- UI/UX Atlas, "Mobile-First Strategy and Its Modern Refinements", https://www.uiuxatlas.com/lessons/responsive/mobile-first-strategy-and-its-modern-refinements/
- MDN, "Responsive web design", https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design
- iExperto, "8 Best Practices for Responsive Web Design in 2027", https://iexperto.io/blog/responsive-web-design-best-practices/
- Medium, "The Complete Guide to Responsive Design: Fluid Layout Design from Theory to Practice", https://medium.com/@welegent/the-complete-guide-to-responsive-design-fluid-layout-design-from-theory-to-practice-7334927da156

# 27. Preferensi Performa Mobile: Anggaran Dulu, Kecepatan Kemudian

## Keputusan yang dipilih

Performa adalah syarat, bukan fitur tambahan. Anggaran ditetapkan sebelum kode ditulis, lalu diuji di perangkat nyata dengan throttle 4G dan CPU lebih lambat. Target mengikuti `14-performance-core-web-vitals.md`: LCP di bawah 2,5 detik, INP di bawah 200ms, CLS di bawah 0,1, di persentil ke-75.

Mobile-first bukan berarti desktop dipangkas. Ponsel adalah titik awal karena sebagian besar lalu lintas lokal Balikpapan datang dari ponsel, dan sebagian besar budget latency hidup di jaringan seluler, bukan di perangkat.

## Anggaran yang dipilih

- JavaScript awal di bawah 50 KB gzip, dengan nol JavaScript pada halaman statis yang tidak butuh interaktivitas. Lihat `21-stack-and-deployment-decision.md`.
- CSS awal di bawah 20 KB gzip. CSS kritis di inline, sisanya dimuat tanpa render-blocking.
- Font: satu font display dan satu font isi, variable, subset Latin, preload hanya font yang dipakai di atas lipatan, `font-display: swap` dengan metric matching, lihat `12-variable-typography-and-font-decision.md`.
- Hero memakai `fetchpriority="high"`, eager, dan `srcset` yang menyajikan ukuran sesuai perangkat, lihat `14-performance-core-web-vitals.md`.
- Gambar di bawah lipatan memakai lazy loading, `decoding="async"`, dan dimensi yang dicadangkan.
- Tidak ada JavaScript third-party pada halaman yang mengandalkan SEO. Font, video, dan widget pihak ketiga dimuat setelah interaksi atau setelah halaman idle, jika sama sekali.

## Pola yang dipilih

1. Prioritas resource. Browser menentukan prioritasnya sendiri berdasarkan jenis resource dan posisi DOM, tetapi `fetchpriority` dapat mengoreksi kesalahan paling berdampak: gambar hero harus `high`, script non-kritis `low`.
2. Lazy loading untuk gambar dan iframe di bawah lipatan. Jangan lazy-load elemen di viewport awal. Browser dapat memuat beberapa resource secara bersamaan, tetapi halaman masih lambat jika semua resource dimulai pada saat yang sama.
3. Perangkat kecil, gambar kecil. Jangan sajikan gambar 1920px pada layar 375px. Pakai `srcset` dan `sizes` agar browser memilih file yang sesuai.
4. Cache dan kompresi. Aktifkan cache browser untuk asset statis, kompresi server seperti gzip atau brotli, dan simpan konten dalam cache CDN edge. Gunakan `immutable` untuk asset ber-hash.
5. Prefetch. Prefetch resource yang mungkin dibutuhkan, tetapi tidak membebani bandwidth. Jangan panggil `prefetch()` untuk resource yang tidak digunakan.
6. Batching dan debounce. Gabungkan operasi DOM dalam satu frame dengan `requestAnimationFrame`, dan debounce event seperti scroll agar handler tidak dipanggil setiap milidetik.
7. Event delegation. Satu listener untuk seluruh grid atau list, bukan satu listener per item. Diperlukan jika terjadi kebocoran event listener.

## Yang ditolak

- Mengirim gambar yang terlalu besar. Sumber utama perlambatan mobile. Gambar harus diperkecil hingga dimensi layar, dikompresi, dan diberi format yang sesuai.
- Animasi yang memicu paint dan layout setiap frame. Hanya `transform` dan `opacity`. Hindari properti layout seperti width, height, top, dan margin.
- Library animasi yang ditarik untuk semua halaman. Satu library untuk semua halaman adalah overhead yang tidak dibayar. Gunakan transisi CSS native untuk mikro-interaksi yang sederhana.
- `will-change` yang disebar ke banyak elemen. `will-change` memberitahu browser untuk menyiapkan layer, dan layer itu sendiri memakan memori. Lihat `28-preferensi-alokasi-memori.md`.
- Menguji hanya di localhost desktop. Skor lab adalah lantai, bukan putusan. Uji di perangkat nyata dengan jaringan throttled.
- Mengandalkan skor Lighthouse tanpa field data. Field data adalah putusan, lab hanya lantai. Lihat `14-performance-core-web-vitals.md`.

## Uji yang dipilih

- Uji di perangkat nyata dengan jaringan throttled 4G dan CPU 4x slower.
- Cek di Chrome DevTools dengan CPU throttling dan network throttling.
- Uji pada ponsel kelas menengah yang lebih lambat, bukan hanya flagships.
- Uji dengan `prefers-reduced-motion` aktif.
- Pantau Web Vitals di field, bukan hanya lab.

## Penerapan ke LBC

- Halaman katalog dan portofolio: gambar produk dengan setup yang dikunci, `srcset` AVIF/WebP, dan lazy loading di bawah lipatan. Lihat `18-photography-shoot-plan.md`.
- Hero: satu gambar utama, eager, `fetchpriority="high"`.
- Navigasi mobile: menu yang identik dengan desktop, dibatalkan saat layar resize. Lihat `17-information-architecture-and-sitemap.md`.
- Formulir: validasi saat blur, bukan saat setiap ketukan, agar tidak memblokir thread utama.
- WhatsApp sebagai jalur alternatif: tidak memerlukan JavaScript untuk menampilkan nomor.

## Daftar periksa penerimaan

- [ ] JavaScript awal di bawah 50 KB gzip, atau nol pada halaman statis
- [ ] Hero memakai `fetchpriority="high"` dan `srcset` yang benar
- [ ] Gambar di bawah lipatan lazy-load dengan `decoding="async"`
- [ ] Hanya `transform` dan `opacity` yang dianimasikan
- [ ] Diuji di perangkat nyata dengan throttle 4G dan CPU lebih lambat
- [ ] Field data dipantau, bukan hanya skor Lighthouse

## Sumber

- web.dev, "Mobile performance", https://web.dev/articles/mobile-performance
- web.dev, "Priority Hints", https://web.dev/articles/priority-hints
- web.dev, "Optimize images", https://web.dev/articles/optimize-images
- web.dev, "JavaScript performance", https://web.dev/articles/javascript-performance
- web.dev, "Animate with care", https://web.dev/articles/animate-with-care
- web.dev, "Make your site fast", https://web.dev/articles/make-site-fast
- web.dev, "Reduce JavaScript payloads", https://web.dev/articles/reduce-javascript-payloads
- web.dev, "Reduce cumulative layout shift", https://web.dev/articles/cls
- web.dev, "Optimize fonts", https://web.dev/articles/optimize-webfonts
- web.dev, "First paint", https://web.dev/articles/first-paint

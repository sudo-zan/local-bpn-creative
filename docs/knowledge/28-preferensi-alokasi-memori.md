# 28. Preferensi Alokasi Memori: Gambar Adalah Biayanya

## Keputusan yang dipilih

Memori adalah anggaran yang sama ketatnya dengan bandwidth. Setiap gambar yang disajikan menghasilkan biaya memori terdekode, setiap layer compositing memakan memori, dan setiap listener yang tertinggal adalah kebocoran. Situs LBC harus mengalokasikan memori dengan sengaja, bukan membiarkannya tumbuh mengikuti kebiasaan.

## Biaya yang harus diketahui

Memori terdekode gambar dihitung dari lebar kali tinggi kali 4 byte. Gambar 1920 kali 1080 piksel menelan sekitar 8,3 MB memori terdekode, dan 4K menelan sekitar 33 MB. Gambar 1024 kali 512 piksel menelan sekitar 2,1 MB. Browser memuat data mentah ke memori saat decoding, dan memori itu tetap tertahan selama gambar masih ada di DOM.

Layer compositing memakan sekitar 4 kali memori daripada permukaan biasa. Satu layer full-screen pada layar 1920 kali 1080 menelan sekitar 8 MB. Karena itu promosi layer harus jarang. `will-change: transform` yang disebar ke banyak elemen adalah sumber utama pemborosan memori pada perangkat mobile.

Guidance lama Microsoft untuk perangkat Edge menyarankan total active assets di bawah 80 MB untuk memori yang stabil. Pedoman itu tidak dapat diterapkan secara harfiah pada semua perangkat, tetapi sebagai pagar pembatas ia berguna: jika active assets mendekati itu, ada sesuatu yang salah.

## Aturan yang dipilih

1. Sajikan gambar pada ukuran tampilan. Browser tidak pernah membutuhkan file 1920px untuk tampilan 375px. Pakai `srcset` dan `sizes` agar browser memilih file yang dibutuhkan, dan simpan versi besar hanya untuk layar besar.
2. Bebaskan memori native secara eksplisit. Saat `Canvas` atau `ImageBitmap` tidak lagi dibutuhkan, panggil `bitmap.close()` dan batalkan object URL dengan `URL.revokeObjectURL()`. Jika object URL tidak dibatalkan, browser tetap menyimpan gambar di memori.
3. Dekode secara berurutan, bukan paralel. Dekode semua gambar sekaligus hanya menumpuk beban memori. Dekode satu demi satu untuk menjaga beban puncak tetap rendah.
4. Promosi layer secukupnya. Hanya elemen yang akan bergerak dan benar-benar membutuhkan layer sendiri. `will-change: transform` ditambahkan saat gerakan dimulai dan dihapus setelah gerakan berakhir.
5. Pakai pool untuk hot path saja. Mengalokasikan objek berulang-ulang pada loop panas menyebabkan churn GC. Pool hanya untuk hot path, bukan untuk seluruh aplikasi. Pada situs statis LBC, hot path adalah filter katalog dan scroll.
6. Bebaskan sumber daya berat saat tab tidak aktif. Event `visibilitychange` adalah kesempatan untuk menghentikan animasi, membatalkan request, dan menonaktifkan listener. Saat tab kembali aktif, sumber daya dipulihkan.
7. Batas cache dengan eviction. Cache gambar, data, dan hasil komputasi harus punya batas dan kebijakan eviction, bukan tumbuh tanpa batas.
8. Virtualisasi list panjang. Jika list portofolio tumbuh melewati beberapa puluh item, virtualisasi mengurangi jumlah elemen DOM yang aktif.
9. Lazy-load gambar di bawah lipatan, dengan `decoding="async"` dan dimensi yang dicadangkan. Lihat `27-preferensi-performa-mobile.md`.
10. Hindari listener yang tertinggal. Satu listener untuk seluruh grid, bukan satu per item. Bersihkan listener saat komponen tidak lagi dibutuhkan.

## Yang ditolak

- Menyajikan file foto ukuran penuh pada ponsel. Satu gambar 1920 kali 1080 menelan 8,3 MB memori terdekode, dan delapan gambar seperti itu menghabiskan lebih dari 65 MB.
- `will-change` di semua elemen. Layer compositing memakan 4 kali memori, dan setiap layer adalah overhead yang permanen selama ada di DOM.
- Dekode semua gambar sekaligus. Dekode berurutan menjaga beban puncak tetap rendah.
- Menumpuk cache tanpa batas. Cache tanpa batas adalah kebocoran yang lambat.
- Menganggap JavaScript ringkas berarti memori ringkas. Memori dihitung dari gambar, layer, listener, dan cache, bukan hanya dari ukuran file JS.

## Penerapan ke LBC

- Katalog dan portofolio: `srcset` AVIF/WebP, lazy loading di bawah lipatan, dimensi dicadangkan. Gambar hero satu, ukuran sesuai perangkat.
- Filter katalog: satu listener untuk grid, bukan satu per kartu. State filter disimpan dalam satu objek yang dapat dibatalkan.
- Animasi: hanya `transform` dan `opacity`, dan `will-change` hanya saat gerakan berlangsung.
- Saat tab tidak aktif, animasi dihentikan dan listener dibatalkan. Saat kembali aktif, sumber daya dipulihkan.
- Jika portofolio tumbuh melewati 50 item, virtualisasi dipertimbangkan, lihat `14-performance-core-web-vitals.md`.

## Daftar periksa penerimaan

- [ ] Gambar disajikan pada ukuran tampilan dengan `srcset`
- [ ] `bitmap.close()` dan `URL.revokeObjectURL()` dipanggil saat sumber daya selesai dipakai
- [ ] Dekode gambar berurutan, bukan paralel
- [ ] `will-change` hanya untuk elemen yang bergerak, dan dihapus setelah berhenti
- [ ] Listener dibersihkan saat komponen tidak dibutuhkan
- [ ] Cache punya batas dan eviction
- [ ] Sumber daya dibebaskan saat `visibilitychange` ke hidden

## Sumber

- Microsoft Learn, "Memory problems", https://learn.microsoft.com/en-us/microsoft-edge/devtools/memory-problems/
- Samsung Developers, "Web App Memory Optimization Guide", https://developer.samsung.com/smarttv/develop/guides/web-app-memory-optimization-guide.html
- PerfPlanet, "Mobile UI Performance Considerations", https://calendar.perfplanet.com/2011/mobile-ui-performance-considerations/
- web.dev, "JavaScript memory", https://web.dev/articles/javascript-memory
- web.dev, "Optimize images", https://web.dev/articles/optimize-images
- web.dev, "Animate with care", https://web.dev/articles/animate-with-care
- MDN, "ImageBitmap", https://developer.mozilla.org/en-US/docs/Web/API/ImageBitmap
- MDN, "URL.revokeObjectURL", https://developer.mozilla.org/en-US/docs/Web/API/URL/revokeObjectURL

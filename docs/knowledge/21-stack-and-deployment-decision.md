# 21. Keputusan Tumpukan Teknologi dan Penerapan: Detail untuk Website LBC

## Situasinya

Local BPN Creative membutuhkan situs pemasaran dan portofolio bilingual: konten statis, fotografi produk nyata, formulir konsultasi, dan jalur WhatsApp. Tidak ada akun pengguna, tidak ada portal klien, tidak ada katalog dinamis, dan tidak ada pembuatan gambar on-demand. Set kontennya stabil dan tinggal di repository. Ini situs konten, bukan aplikasi.

## Keputusannya

Gunakan Astro, output statis, dengan island hanya di tempat interaktivitas benar-benar dibutuhkan.

| Kriteria | Astro | Next.js | Hugo |
|---|---|---|---|
| JavaScript awal pada halaman konten | 0,2 sampai 3,7 KB tanpa island, sekitar 70 KB dengan React | 131 sampai 136 KB dalam uji berdampingan, median 763 KB pada halaman nyata dalam satu laporan | Hampir 0 KB |
| Lighthouse Performance pada situs konten | 98 sampai 100 dalam build produksi dengan gambar yang dioptimalkan | 88 sampai 96 tanpa optimasi berat | 98 sampai 100 |
| Waktu build | 10 sampai 30 detik | 40 sampai 90 detik | 2 sampai 5 detik |
| Optimasi gambar | Build time, melalui `astro:assets`. `Image` selalu menetapkan width dan height, dan `Picture` menyajikan AVIF dengan fallback WebP | Request time melalui `next/image`. Gratis dan tak terlihat di Vercel, dikelola sendiri di tempat lain | Manual atau melalui plugin |
| Hosting | Berkas statis, host atau CDN apa pun | Terbaik di Vercel, tempat ISR, edge middleware, dan optimasi gambar semua bekerja | Host statis apa pun |
| Kapan memilihnya | Situs portofolio dan studio desain, situs konten, situs pemasaran bilingual | Portal klien, akun pengguna, data dinamis, rendering hibrid | Jumlah halaman sangat besar tempat waktu build mendominasi |

Jarak yang terukur nyata tetapi sederhana pada mesin cepat. Pada CPU 10x lebih lambat, perbedaannya terlihat jelas: halaman Next.js melewati batas total blocking time 200ms sementara versi Astro tetap mendekati nol, dan tombol menu Astro bekerja segera setelah terlihat sementara Next.js menunggu hidrasi. Untuk situs yang dikunjungi di ponsel di Balikpapan, perbedaan itu penting.

## Aturan gambar Astro, diterapkan

1. Foto sumber, ilustrasi, dan diagram tinggal di `src/assets/`, tempat optimizer berjalan. `public/` disalin verbatim dan melewati optimasi. Cadangkan `public/` hanya untuk aset yang sudah disiapkan: favicon, OG image yang sudah berukuran 1200 kali 630, dan aset yang dirujuk URL eksternal.
2. Gunakan `Picture` dengan AVIF dan WebP untuk gambar hero, tempat keunggulan ukuran AVIF sekitar 20% di atas WebP penting. Gunakan `Image` untuk semua yang di bawah lipatan. Pengkodean AVIF membutuhkan waktu 5 sampai 10 kali lebih lama daripada WebP, jadi jangan gunakan di seluruh 200 gambar tanpa mengukur waktu build.
3. Selalu berikan `widths` dan `sizes` bersama-sama. Tanpa `sizes`, browser mengasumsikan gambar selebar 100vw.
4. Gambar LCP mendapat `loading="eager"` dan `fetchpriority="high"`. Semua gambar di bawah lipatan secara bawaan menggunakan `loading="lazy"`.
5. Gambar remote membutuhkan daftar izin domain eksplisit dalam konfigurasi. Jangan biarkan build mengunduh URL sembarang.
6. Saat menambahkan island React, island tidak dapat memakai komponen `Image` Astro secara langsung. Siapkan URL gambar di halaman dan teruskan ke island.

## Model konten

Gunakan Astro Content Collections dengan validasi Zod. Konten tinggal di repository sebagai Markdown atau JSON terstruktur, dengan satu koleksi per tipe konten:

- Layanan: empat entri dengan metode, substrat, minimum, dan persyaratan berkas dari `19-print-production-guide.md`
- Produk: kategori dengan material, ukuran, teknik, dan foto
- Portofolio: proyek dengan klien, jumlah unit, teknik, dan status izin
- Halaman: beranda, layanan, produk, portofolio, proses, kontak, privasi

Content Collections memberi konten yang tervalidasi dan type-safe yang terasa seperti headless CMS tetapi tinggal di repo. Tidak perlu database pada skala ini.

## i18n

Gunakan rute bahasa khusus, `/id/` dan `/en/`, dengan Bahasa Indonesia sebagai bawaan. Hubungkan yang setara dengan `hreflang` dan `x-default`, lihat `11-local-search-and-structured-data.md`. Jangan andalkan terjemahan otomatis browser.

## Backend formulir

Situs statis tidak punya server. Opsi, dari yang paling sederhana:

1. Tautan WhatsApp polos yang dibangun dari nilai formulir, dengan formulir berperan sebagai penyusun terstruktur. Tidak ada data pribadi yang disimpan di server.
2. Endpoint formulir serverless yang mengirim enquiry ke email bisnis, dengan rate limiting dan perlindungan spam.
3. Layanan formulir pihak ketiga, hanya jika syarat pemrosesan datanya cocok dengan pemberitahuan privasi di `20-privacy-uu-pdp-and-forms.md`.

Bagaimanapun opsinya, formulir harus mengikuti `09-ai-forms-and-conversion.md`: label atas yang persisten, validasi saat blur, kesalahan spesifik, satu tombol primer, dan state loading.

## Penerapan

Output statis pergi ke host atau CDN apa pun. Cache aset ber-fingerprint selama satu tahun dengan `immutable`, dan gunakan `s-maxage` dengan `stale-while-revalidate` untuk HTML yang mentolerir kekusangan singkat, lihat `14-performance-core-web-vitals.md`. Simpan cache build, termasuk `node_modules/.astro`, agar pengubahan ukuran gambar tidak berjalan ulang di setiap build.

## Kapan mempertimbangkan ulang

Pindah ke Next.js jika portal klien, akun pengguna, atau data dinamis menjadi nyata. Pindah ke image CDN jika gambar berhenti muat di repository, mulai tiba dari CMS atau unggahan pengguna, atau lalu lintas membuat transformasi menjadi baris biaya. Mulai dari opsi yang paling mudah dihapus: perbaiki markup dulu, lalu optimasi bawaan framework, lalu kompresi build time, lalu CDN hanya ketika workflow membenarkannya.

## Daftar periksa

- [ ] Astro output statis, island hanya di tempat dibutuhkan
- [ ] Semua gambar sumber di `src/assets/`, `public/` hanya untuk aset yang sudah disiapkan
- [ ] Hero memakai `Picture` dengan AVIF dan WebP, eager, `fetchpriority="high"`
- [ ] Content Collections dengan validasi Zod, tanpa database
- [ ] `/id/` dan `/en/` dengan `hreflang`
- [ ] Backend formulir dipilih dan pemberitahuan privasi diperbarui agar cocok
- [ ] Cache header ditetapkan, cache build dipertahankan

## Sumber

- Figma to Astro, "Astro vs Next.js vs Hugo: Which Static Site Generator Is Right for You?", http://figmatoastro.com/articles/astro-vs-nextjs-vs-hugo/
- UnfoldCMS, "Astro vs Next.js for Content Sites in 2026", https://unfoldcms.com/blog/astro-vs-nextjs-content-sites
- Social Animal, "Astro Image Optimization Guide, 2026", https://socialanimal.dev/blog/astro-image-optimization-2026/
- LLM Best Practices, "Astro: Image Optimization", https://llmbestpractices.com/frontend/astro-image-optimization
- SpeedVitals, "Astro vs Next.js: Same Site, Speed Tested", https://speedvitals.com/blog/astro-vs-nextjs/
- Empire UI, "Next.js vs Astro in 2026: Which Framework Fits Your Project?", https://empire-ui.com/blog/nextjs-vs-astro-2026
- PageSpeedFix, "Best Image Optimization Tools for Next.js and React Sites", https://www.pagespeedfix.com/blog/best-image-optimization-tools-nextjs-react/
- Tech Insider, "Astro vs Next.js: Astro for Content, Next.js for Apps", https://tech-insider.org/astro-vs-nextjs-2026/

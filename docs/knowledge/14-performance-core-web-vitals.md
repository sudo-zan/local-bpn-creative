# 14. Kinerja dan Core Web Vitals: Portofolio Kaya Foto Tanpa Kelembatan

## Mengapa file ini ada

Local BPN Creative adalah bisnis portofolio. Halaman-halamannya didominasi foto produk, dan gambar hero hampir selalu menjadi elemen Largest Contentful Paint. Kinerja bukan hal terpisah dari desain di sini: hero yang lambat dan tata letak yang bergeser juga kegagalan desain. File ini adalah panduan kerjanya, dengan ambang batas, tuas perbaikan, dan aturan pengukuran.

## Ambang batas, diukur di lapangan

Google mengevaluasi Core Web Vitals pada persentil ke-75 kunjungan Chrome nyata selama 28 hari terakhir, terpisah untuk ponsel dan desktop. Halaman lulus hanya jika ketiganya baik.

| Metrik | Baik | Buruk | Yang diukur |
|---|---|---|---|
| LCP, Largest Contentful Paint | 2,5 detik atau kurang | Lebih dari 4,0 detik | Waktu dari navigasi sampai gambar atau blok teks terbesar di layar pertama selesai dirender |
| INP, Interaction to Next Paint | 200 milidetik atau kurang | Lebih dari 500 milidetik | Waktu dari klik, ketukan, atau tekan tombol sampai frame berikutnya dilukis, sepanjang seluruh kunjungan |
| CLS, Cumulative Layout Shift | 0,1 atau kurang | Lebih dari 0,25 | Seberapa banyak isi yang terlihat bergerak dengan sendirinya, dijumlahkan selama jendela sesi terburuk |

TTFB, Time to First Byte, adalah lantai LCP. Jika TTFB 800ms, LCP tidak bisa lebih cepat dari 800ms. Pada ponsel, TTFB adalah subbagian LCP terbesar pada sebagian besar situs dengan gambar sebagai elemen LCP, sehingga meng-cache HTML di edge biasanya adalah kemenangan tercepat.

## LCP: panduan gambar hero

LCP punya empat subbagian: TTFB, resource load delay, resource load duration, dan element render delay. Perbaiki dengan urutan itu.

1. Letakkan hero di HTML awal sebagai elemen `img` atau `picture`. Bukan `background-image` CSS, yang tidak dapat ditemukan browser sampai CSS diparsing. Bukan disuntik JavaScript atau disembunyikan di `data-src`, yang masih dilakukan 16 sampai 17% halaman untuk menunda LCP-nya.
2. Beri hero `fetchpriority="high"` dan biarkan eager. Jangan pernah memakai `loading="lazy"` pada hero atau gambar apa pun di viewport awal. Aturan lazy global adalah cedera LCP paling umum yang ditimbulkan sendiri.
3. Preload hanya jika gambar tidak mudah ditemukan di HTML. Jika hero adalah `img` atau `picture` biasa di awal dokumen, pemindai preload sudah menemukannya, dan preload terpisah dapat bersaing dengan markup utama. Jika preload dibutuhkan, gunakan `imagesrcset` dan `imagesizes` dengan nilai yang persis sama dengan yang dipakai elemen.
4. Sajikan hero pada lebar tampilan sebenarnya. Foto 4000px yang ditampilkan pada 800px membuang sekitar 75% byte-nya. Gunakan `srcset` dan `sizes` agar ponsel mendapat gambar kecil dan desktop mendapat gambar besar.
5. Gunakan format modern. Hero 1600 kali 900 biasa terkompresi menjadi sekitar 60 sampai 80 KB dalam AVIF versus 180 sampai 250 KB dalam JPEG pada kualitas persepsual yang setara. WebP sekitar 25 sampai 35% lebih kecil dari JPEG. Sajikan AVIF dengan fallback WebP dan JPEG melalui `picture`. Jangan mengonversi elemen UI dan ikon kecil: overhead pengkodeannya tidak sebanding.
6. Minimalkan sumber daya yang memblokir render. Tunda analitik, widget chat, dan skrip pihak ketiga lainnya. Inline hanya CSS kritis yang dibutuhkan di atas lipatan.
7. Cache aset ber-fingerprint selama satu tahun dengan `immutable`, dan gunakan `s-maxage` dengan `stale-while-revalidate` untuk HTML yang mentolerir sedikit kekusangan.

## CLS: cadangkan setiap kotak

CLS adalah impact fraction kali distance fraction. Pada ponsel, penurunan kecil dapat memberi skor lebih buruk daripada penurunan besar di desktop, karena hampir seluruh layar kecil adalah teks yang bergerak.

1. Beri setiap `img`, `video`, dan `iframe` atribut `width` dan `height` eksplisit. Browser menurunkan rasio aspek dan mencadangkan kotak sebelum satu byte pun tiba. Tetap `height: auto` di CSS agar gambar tetap dapat diskalakan.
2. Beri konten terlambat `min-height` tetap, termasuk banner persetujuan dan embed, atau tumpuk tanpa menggusur isi yang ada.
3. Cocokkan metrik font cadangan dengan `size-adjust`, `ascent-override`, dan `descent-override`, lihat `12-variable-typography-and-font-decision.md`. Pergantian font saja tidak mencegah CLS.
4. Animasi hanya `transform` dan `opacity`. Menganimasi `height`, `width`, `top`, `left`, atau `margin` memaksa penghitungan ulang layout dan menyebabkan pergeseran.
5. Targetkan CLS nol. Skor di dalam rentang baik tetap menggeser baris yang sedang dibaca seseorang.

## INP: lakukan lebih sedikit pekerjaan pada momen kritis

INP mengukur input delay, processing duration, dan presentation delay untuk interaksi terburuk dalam kunjungan. Tugas panjang di atas sekitar 50ms memblokir thread utama.

1. Bagi tugas panjang menjadi potongan-potongan kecil dengan `scheduler.yield()` atau fallback timeout, agar browser dapat memproses interaksi tertunda di antara potongan. Jalankan pembaruan visual dulu, lalu yield.
2. Tunda tag pihak ketiga non-kritis sampai setelah load atau interaksi pertama. Pindahkan pekerjaan mahal ke Web Worker bila memungkinkan.
3. Jaga filter sisi klien tetap ringan. Filter portofolio yang me-render ulang grid besar kartu ikut dihitung ke INP. Jaga jumlah node DOM tetap rendah, gunakan paginasi, atau virtualisasi daftar yang sangat panjang.
4. Gunakan `decoding="async"` pada gambar agar decoding terjadi di luar thread utama.
5. Hindari handler scroll yang menyentuh DOM. Pindahkan perhitungan mahal ke `requestAnimationFrame` atau gunakan efek scroll murni CSS.

## Rangkaian gambar untuk portofolio

1. Ubah ukuran ke dimensi tampilan sebelum diunggah. Hero yang ditampilkan pada 1200px seharusnya selebar 1200px, 2400px untuk retina. Jangan mengunggah gambar 4000px untuk thumbnail 400px.
2. Di bawah lipatan, gunakan `loading="lazy"` dan `decoding="async"`, selalu dengan atribut `width` dan `height`.
3. Gunakan `sizes="auto"` hanya bersama `loading="lazy"`, tidak pernah pada hero.
4. Simpan satu berkas sumber tanpa retakan per produk, lihat `05-ai-imagery.md`. Versi web yang dioptimalkan adalah turunan, bukan pengganti.
5. Tanpa widget chat dan tanpa embed pihak ketiga berat pada paint pertama. WhatsApp adalah tautan biasa, bukan widget.

## Pengukuran: lab adalah lantai, lapangan adalah putusan

1. Tetapkan baseline lapangan dengan PageSpeed Insights atau CrUX, per template dan per kelas perangkat. Baca persentil ke-75, bukan rata-rata.
2. Identifikasi elemen LCP pada halaman utama, lalu perbaiki preload, format, dan sumber daya yang memblokir render lebih dulu.
3. Profil INP dengan Chrome DevTools selama interaksi realistis. Perbaiki pelanggar terburuk lebih dulu.
4. Aktifkan overlay CLS dan navigasi secara normal, sambil mengawasi pergeseran.
5. Instrumentasikan pemantauan pengguna nyata dengan build atribusi web-vitals open source, dengan mengirim nilai, rating, template halaman, dan objek atribusi. Atribusi memberi tahu elemen mana yang menjadi LCP, interaksi mana yang terburuk, dan elemen mana yang menyebabkan pergeseran terbesar.
6. Uji ulang di lapangan setelah perubahan menyebar. Skor Lighthouse yang sempurna tidak menjamin lulus di lapangan, karena Lighthouse memakai koneksi yang ditunda simulasi tanpa perilaku pengguna nyata.

## Daftar periksa

- [ ] Hero adalah `img` atau `picture` di HTML awal, eager, dengan `fetchpriority="high"`
- [ ] Hero disajikan pada lebar tampilan dalam AVIF dengan fallback WebP dan JPEG
- [ ] Tidak ada `loading="lazy"` di mana pun di viewport awal
- [ ] Setiap `img`, `video`, dan `iframe` punya `width` dan `height`
- [ ] Skrip pihak ketiga ditunda sampai setelah load atau interaksi pertama
- [ ] Metrik font cadangan dicocokkan, tidak ada animasi layout
- [ ] Data lapangan diperiksa pada persentil ke-75 untuk ponsel dan desktop terpisah

## Sumber

- Monotonomo, "Core Web Vitals for Portfolio Sites in 2026", https://www.monotonomo.com/journal/core-web-vitals-portfolio-sites-2026/
- IMGVO, "Optimize Images for Core Web Vitals, 2026 Guide", https://imgvo.com/how-to-optimize-images-for-core-web-vitals/
- Digital Applied, "Core Web Vitals 2026: INP, LCP and CLS Optimization", https://www.digitalapplied.com/blog/core-web-vitals-2026-inp-lcp-cls-optimization-guide
- UseToolSuite, "Core Web Vitals in 2026: The Complete INP, LCP, and CLS Optimization Playbook", https://usetoolsuite.com/blog/core-web-vitals-2026-guide/
- CoreWebVitals.io, "Optimize images for Core Web Vitals", https://www.corewebvitals.io/pagespeed/optimize-images-for-core-web-vitals
- Smol for Mac, "Image Optimization for Core Web Vitals (Measured)", https://smolmac.com/blog/image-optimization-core-web-vitals
- BlazingCDN, "Core Web Vitals Explained: LCP, INP and CLS in 2026", https://blog.blazingcdn.com/en-us/core-web-vitals-explained-lcp-inp-and-cls-in-2026

# 12. Tipografi Variabel dan Keputusan Font: Detail untuk Website LBC

## Mengapa file ini ada

`03-ai-typography.md` menjelaskan apa yang membuat tipografi terasa seperti hasil AI. File ini adalah prosedur pengambilan keputusan untuk memilih font yang sebenarnya dipakai Local BPN Creative. Detail penting karena pilihan font yang dibuat asal, dari halaman specimen, adalah cara paling mudah untuk berakhir dengan Inter untuk semua hal dan tanpa optical sizing pada ukuran apa pun.

## Sumbu yang penting

Font variabel mengekspos satu atau lebih sumbu variasi. Setiap sumbu menambah byte, jadi muat hanya sumbu yang dipakai desain.

| Sumbu | Tag | Yang diubah | Dipakai untuk LBC |
|---|---|---|---|
| Bobot | `wght` | Ketebalan, biasanya 100 sampai 900 secara kontinu | Ya. Satu berkas menggantikan empat atau lima bobot statis |
| Optical size | `opsz` | Desain huruf untuk ukuran tampilan yang dirender: hairline lebih tebal dan aperture lebih lebar pada ukuran kecil, detail lebih halus pada ukuran display | Ya, jika keluarga font memilikinya. Biarkan `font-optical-sizing: auto` sebagai bawaan |
| Lebar | `wdth` | Terkompresi sampai diperluas, biasanya 75% sampai 125% | Hanya jika headline atau label yang rapat membutuhkannya |
| Kemiringan / italic | `slnt` / `ital` | Kemiringan kontinu atau italic sejati | Hanya jika italic adalah bagian dari sistem. Jangan memakai serif italic sebagai aksen kata, lihat `03-ai-typography.md` |
| Grade | `GRAD` | Bobot visual tanpa mengubah lebar huruf | Berguna untuk penyesuaian mode gelap, jarang dibutuhkan di awal |

Dua fakta yang harus diverifikasi sebelum mendesain di atas sebuah sumbu: berkasnya benar-benar font variabel, dan rentang sumbunya mencakup ukuran yang dibutuhkan desain. Inter versi 4, misalnya, membawa sumbu `opsz` dari 14 sampai 32, sehingga nilai di luar rentang itu akan dijepit ke ujung terdekat. Fraunces membawa `opsz` dari 9 sampai 144. Jika font tidak punya sumbu `opsz`, pasangkan potongan teks dengan potongan display secara sengaja, seperti yang dilakukan keluarga font statis.

## Prinsip pasangan font

1. Kontras dengan kekerabatan. Dua font harus berbeda cukup untuk menciptakan hierarki, tetapi berbagi karakteristik: perbandingan x-height yang mirip, bobot garis yang sebanding, era yang sama, atau hubungan foundry. Serif untuk bacaan panjang dan sans untuk elemen antarmuka adalah satu kontras klasik, tetapi hanya jika serif tetap terbaca pada ukuran isi.
2. Ubah klasifikasinya, bagikan karakteristiknya. Heading sans geometris di samping isi sans geometris, pada bobot yang mirip, tidak akan membawa hierarki hanya dengan ukuran. Pasangkan lintas kerangka, lalu pastikan x-height-nya sejajar.
3. Jangan memasangkan dua keluarga dengan kerangka yang sama dan berharap ukuran saja yang bekerja. Inter di samping Roboto itu kabur. Inter di samping Fraunces itu keputusan.
4. Font ekspresif tidak boleh dipakai di bawah sekitar 28 sampai 32 piksel. Di bawah itu, keanehannya menjadi kelemahan: x-height rendah, aperture ketat, dan counter ketat menjadi tidak terbaca.
5. Tumpang tindih bobot harus diperiksa. Jika kedua keluarga punya bobot 700, pastikan bobot 700 itu tampak sebanding dalam dampak visualnya. Font variabel membantu di sini: heading pada 640 dapat disesuaikan dengan isi pada 420 tanpa memuat berkas lain.
6. Dua keluarga adalah satu sistem. Empat adalah suasana. Setiap keluarga tambahan menambah ukuran berkas dan ketidakkonsistenan kognitif.

## Biaya pemuatan: tetapkan anggaran sebelum estetika

| Butir | Anggaran |
|---|---|
| Font isi, variabel | 100 KB total |
| Font display, variabel atau statis | Maksimum 150 KB, hanya jika kritis untuk merek |
| Pasangan dua font | Satu keluarga variabel untuk isi dengan `wght` dan `opsz`, ditambah satu font display statis, atau satu keluarga variabel dengan optical size teks dan display |

Aturan yang melindungi anggaran:

- Subset ke Latin. Subset ke karakter Latin dapat memperkecil berkas variabel sebesar 60% sampai 80%.
- Buang sumbu yang tidak dipakai. Berkas dengan `wght`, `wdth`, `slnt`, `opsz`, dan `GRAD` bisa sangat besar. Berkas di bawah 45 KB dapat dicapai jika hanya sumbu yang dibutuhkan yang dikirim.
- Jika hanya dua bobot yang dipakai, dua berkas statis subset mungkin tetap lebih kecil daripada satu berkas variabel. Font variabel menang ketika tiga bobot atau lebih dipakai, atau ketika optical sizing penting.
- Sajikan `woff2` saja. Deklarasikan rentang sebenarnya di `@font-face`, misalnya `font-weight: 100 900`, atau browser tidak akan tahu sumbunya ada.
- Preload hanya font di atas lipatan, biasanya font isi pada bobot isi. Memuat kedua font pasangan sekaligus membuang antrean preload yang terbatas.
- Self-host. Ini menghilangkan koneksi pihak ketiga, menghilangkan pertanyaan privasi, dan biasanya lebih cepat daripada font CDN setelah biaya pembuatan koneksi dihitung.
- Gunakan `font-display: swap` agar teks cadangan muncul segera, dan cocokkan metrik font cadangan dengan `size-adjust`, `ascent-override`, dan `descent-override` agar pergantian tidak menggeser tata letak. Desain tumpukan cadangan seolah-olah itu font sebenarnya, karena bagi pembaca dengan koneksi lambat, memang itulah font yang dilihatnya.

## Ukuran fluida dan optical sizing

Gunakan `clamp()` untuk ukuran display, misalnya `font-size: clamp(2rem, 0.9rem + 4.5vw, 4.5rem)`. Dengan `font-optical-sizing: auto`, heading fluida yang tumbuh dari 32px sampai 56px berpindah melalui beberapa optical size secara otomatis, menjaga garis dan jarak tetap seimbang.

Hanya timpa optical size otomatis dengan `font-variation-settings` ketika ada alasan yang jelas, misalnya teks terang di atas latar gelap tempat hairline tipis hancur. Ingat bahwa `opsz` eksplisit di `font-variation-settings` menggantikan seluruh daftar, jadi sertakan sumbu kustom lain dalam deklarasi yang sama. Menetapkan `opsz` 14 pada semua elemen, termasuk heading, memaksa desain ukuran kecil ke teks besar dan membuat heading tampak tipis dan kurus.

## Protokol uji dengan copy Bahasa Indonesia nyata

Jangan pernah memutuskan dari "The quick brown fox". Render halaman nyata dengan isi nyata pada ukuran nyata, dalam Bahasa Indonesia, dengan angka nyata.

String uji:

- Hero: "Merchandise custom untuk perusahaan di Balikpapan"
- Paragraf isi: paragraf nyata dari bagian layanan, 45 sampai 75 karakter per baris
- Baris angka: 60, 200, 400, 4.000 kartu, 0813-5084-1828, 260 gsm, SUS 304
- Label: "Konsultasi kebutuhan", "Minta penawaran harga", "Tanggal barang diterima"

Pemeriksaan:

1. Render isi pada 14px, 16px, dan 18px. Jarak dan bobot garis harus tetap nyaman.
2. Render heading pada 48px dan 72px. Detail halus harus tetap tajam dan jarak tidak boleh tampak longgar.
3. Bandingkan optical sizing otomatis dengan nilai paksa dalam konteks, bukan dalam isolasi.
4. Uji kedua bobot bersama-sama: heading pada bobot rencananya di samping isi pada bobot rencananya. Pastikan hubungan visualnya sesuai yang dimaksud.
5. Uji font display pada ukuran kecil. Jika dipakai di label atau tag pada 12 sampai 14px, apakah tetap terbaca atau menjadi noda?
6. Uji di ponsel, tempat teks yang sama sering tampil lebih kecil daripada di desktop.
7. Perbesar ke 200% dan pastikan hierarki tetap terbaca.
8. Audit pemuatan dengan cache font kosong. Pastikan LCP dan CLS tetap dalam rentang, lihat `14-performance-core-web-vitals.md`.

## Evaluasi kandidat, bukan keputusan final

Kandidat di bawah ini diuji dengan protokol di atas. Verifikasi sumbu, lisensi, dan cakupan Latin di specimen atau berkasnya sendiri sebelum berkomitmen.

| Kandidat | Alasan masuk daftar | Yang harus diverifikasi |
|---|---|---|
| Plus Jakarta Sans | Dirancang Tokotype untuk branding kota Jakarta pada 2020, lisensi SIL Open Font License, tujuh bobot 200 sampai 800 plus italic, tersedia sebagai bentuk variabel | Apakah berkas variabelnya mencakup `opsz`; cakupan Latin untuk copy Bahasa Indonesia; apakah terasa berbeda setelah dipasangkan, karena sekarang menjadi pilihan yang umum |
| Fraunces | Serif variabel dengan sumbu `opsz` dari 9 sampai 144, karakter display yang kuat untuk headline editorial | Syarat lisensi untuk penggunaan web; keterbacaan ukuran kecil untuk penggunaan isi; apakah display serif cocok dengan posisi klien korporat dan industri |
| Inter versi 4 | Sumbu `opsz` dari 14 sampai 32, keterbacaan ukuran kecil yang sangat baik | Hanya sebagai font isi dengan font display yang berkepribadian. Jangan Inter untuk semua pekerjaan |
| Public Sans | Gratis, open source, masih belum terlalu umum, kuat pada bobot display sangat tipis dan sangat tebal | Rentang bobot dan perilaku optical pada ukuran display |
| Bricolage Grotesque | Kehangatan modern, karakter grotesk yang khas | Daftar sumbu dan ukuran berkas setelah subset ke Latin |

Keputusannya bukan "font mana yang terbaik". Keputusannya adalah: pasangan mana yang punya kontras dengan kekerabatan, sumbu mana yang benar-benar dibutuhkan, dan apakah bertahan terhadap copy Bahasa Indonesia nyata pada ukuran nyata di ponsel?

## Tetapkan keputusan ke token

Setelah dipilih, catat pasangan itu dalam design token menggunakan format W3C Design Token Community Group, dengan `$value` dan `$type`, bukan daftar datar `font-family-heading` dan `font-family-body`. Token harus mendefinisikan bobot, tracking, dan ukuran yang disetujui saja. Jangan hardcode string `font-family` di gaya komponen; itu melewati sistem token dan menciptakan drift.

## Daftar periksa

- [ ] Anggaran dalam byte ditetapkan sebelum estetika: isi 100 KB, display maksimum 150 KB
- [ ] Sumbu diverifikasi di berkas: `wght`, `opsz`, dan hanya yang dipakai
- [ ] Pasangan punya kontras dengan kekerabatan, diperiksa pada x-height dan kontras garis
- [ ] Font ekspresif tidak pernah dipakai di bawah 28 sampai 32px
- [ ] Subset ke Latin, `woff2` saja, self-hosted
- [ ] Hanya satu font yang di-preload
- [ ] Metrik font cadangan dicocokkan dengan `size-adjust`, `ascent-override`, `descent-override`
- [ ] Diuji dengan copy Bahasa Indonesia nyata, angka nyata, pada 14, 16, 18, 48, dan 72px
- [ ] Diuji pada perbesaran 200% dan di ponsel
- [ ] Dicatat dalam design token, bukan di-hardcode di komponen

## Sumber

- Handoff, "How to Choose and Pair Web Fonts: Loading Cost, Fallback", https://handoff.design/web-typography/choosing-pairing-fonts/
- Handoff, "Web Typography: Variable Fonts, Performance, and the Spacing", https://handoff.design/web-typography/
- UI/UX Atlas, "Font Pairing", https://www.uiuxatlas.com/lessons/typography/font-pairing/
- DeveloperUX, "Fluid Typography and Font Pairing", https://developerux.com/2026/07/05/fluid-typography-font-pairing-techniques/
- FontPreview, "Optical Sizing and Variable Fonts: Using the opsz Axis", https://fontpreview.online/optical-sizing-variable-fonts-guide
- Creatives Wall, "Best Variable Fonts for Modern Web Design (2026)", https://www.creativeswall.com/best-variable-fonts-for-web-design/
- Informeek, "Variable Fonts: 4 Axes and Why They Are Worth Using", https://informeek.com/variable-fonts-explained/
- Sajjad, "What are optical sizes in fonts?", https://sajjad.me/blog/optical-sizes-in-fonts
- Tokotype, "+Jakarta Sans Typeface", https://tokotype.github.io/plusjakarta-sans/

# 08. Ikon AI: Satu Perpustakaan, Bukan Lingkaran Tinted

## Definisi

AI Icons adalah ikon yang dipilih atau ditempatkan alat AI, biasanya dari perpustakaan default yang datang bersama kerangka kerja. Ikon sendiri jarang salah. Masalahnya adalah cara ikon dipakai: selalu dibungkus, selalu tinted, dan selalu dari beberapa perpustakaan sekaligus.

## Pola yang paling sering muncul

| Pola | Bentuknya | Kenapa terasa AI |
|---|---|---|
| Ikon di dalam lingkaran tinted | Check, fitur, atau layanan di dalam lingkaran lembut berwarna | Pola ini berasal dari satu contoh shadcn/ui Pricing, lalu dipelajari semua model. Ia menjadi tanda default |
| Emoji sebagai ikon | Emoji di navigasi, banner, atau daftar | Emoji dirender berbeda di setiap sistem operasi dan tidak bisa memakai warna merek |
| Perpustakaan yang dicampur | Satu ikon outline, satu ikon filled, bobot stroke berbeda di tampilan yang sama | Ketidaksesuaian bobot dan sudut tampak halus tetapi langsung terasa tidak konsisten |
| Ikon sebagai pengisi | Setiap kartu punya ikon, padahal tidak ada metafora yang cocok | Ikon ditempatkan untuk membuat kartu terlihat "designed", bukan untuk menyampaikan informasi |
| Ikon 3D generik | Set ikon 3D yang sama di semua situs | Ikon 3D dari perpustakaan stok tidak membawa identitas merek |
| Lucide untuk semua hal | Lucide dipakai karena datang otomatis bersama shadcn/ui, bukan karena dipilih | Pilihan yang tidak disengaja. Lucide tidak salah, tetapi tanpa keputusan ia menjadi default |

## Aturan ikon

1. Pilih satu perpustakaan dengan sengaja berdasarkan nada produk, lalu pakai untuk semua ikon di situs. Jika perpustakaan lain dibutuhkan untuk ikon khusus yang tidak ada, batasi pencampuran dan jangan biarkan bobot stroke atau sudut berbeda terlihat.
2. Jangan memakai emoji sebagai ikon di antarmuka produksi. Emoji boleh muncul di teks percakapan, bukan sebagai pengganti ikon.
3. Jangan membungkus ikon dalam lingkaran atau kotak tinted secara default. Jika ikon perlu latar, berikan alasannya. Check di daftar fitur dapat memakai tanda centang telanjang 14px berwarna teks, atau langsung dihilangkan dan mengandalkan penyelarasan.
4. Ikon harus membawa metafora yang akurat. Audit setiap ikon: apakah bentuknya benar-benar mewakili layanan, atau hanya ikon yang kebetulan tersedia?
5. Pertahankan satu bobot stroke dan satu grid optik di seluruh situs. Perpustakaan seperti Phosphor yang punya beberapa bobot dalam satu impor hanya aman jika satu bobot dipilih dan dipakai konsisten.
6. Ikon UI dan ikon fitur adalah dua hal yang berbeda. Ikon UI (tutup, kembali, pencarian, navigasi) boleh dari satu perpustakaan. Ikon fitur atau layanan sebaiknya diganti dengan foto produk, spesifikasi, atau ilustrasi merek yang dibuat untuk usaha ini.
7. Periksa lisensi perpustakaan sebelum dipakai. Banyak perpustakaan populer berlisensi terbuka, tetapi pastikan kondisi lisensinya cocok dengan penggunaan web dan self-hosting.

## Penerapan ke Local BPN Creative

- Layanan (cetak digital dan sablon, kustomisasi, prototipe, bundling event) tidak perlu empat ikon di dalam lingkaran tinted. Gunakan foto proses, spesifikasi, atau daftar editorial dengan pembatas hairline.
- Katalog produk memakai foto, bukan ikon. Ikon hanya untuk fungsi UI seperti pencarian, menu, dan panah.
- Navigasi dan tombol memakai satu set ikon garis dengan bobot yang sama. Simpan keputusan perpustakaan di file aturan yang dibaca alat bantu sebelum scaffolding, agar ia tidak diam-diam memasang `lucide-react` hanya karena shadcn/ui membawanya.
- Jika memakai Lucide, anggap itu keputusan yang perlu dicatat, bukan default yang diterima tanpa sadar.

## Daftar periksa ikon

- [ ] Apakah semua ikon berasal dari satu perpustakaan?
- [ ] Apakah ada ikon di dalam lingkaran atau kotak tinted tanpa alasan?
- [ ] Apakah ada emoji yang dipakai sebagai ikon?
- [ ] Apakah bobot stroke dan sudut sama di seluruh situs?
- [ ] Apakah setiap ikon membawa metafora yang akurat?
- [ ] Apakah ikon fitur diganti dengan foto atau spesifikasi yang lebih informatif?
- [ ] Apakah lisensi perpustakaan sudah diperiksa?

## Sumber

- Rottoways, "Why do all AI websites look the same? 8 tells and the fix", https://rottoways.com/blog/ai-generated-website-looks-generic
- Manish Tamang, "7 Icon Libraries to Make Your Vibecoded Site Feel Alive", https://manishtamang.com/blog/icons-for-vibecoded-sites
- IconSearch, "Best Icon Libraries for shadcn/ui in 2026 (Complete Guide)", https://iconsearch.info/blog/best-icons-for-shadcn-ui-2026
- GitHub PR, "Replace generic icon-library iconography with real brand artwork", https://github.com/adnansarayqum/unbusylabs/pull/3
- GitHub PR, "Replace emoji in the chat UI with one line-icon set", https://github.com/karanveersinghsaran-netizen/dusd_ai_chatbot/pull/209

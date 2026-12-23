# 03. Tipografi AI: Pola Font, Skala, dan Kesalahan yang Terlihat

## Definisi

AI Typography adalah tipografi yang dihasilkan atau dipilih alat AI: font, pasangan font, bobot, ukuran, jarak antar huruf, dan hierarki teks. Tipografi adalah cara tercepat untuk keluar dari kesan AI, tetapi juga cara tercepat untuk menandainya. Satu font netral untuk semua pekerjaan, dengan bobot dan jarak bawaan, adalah tanda paling jelas.

## Font yang paling sering muncul

Sumber riset mencatat frekuensi yang sama dari beberapa sudut pandang:

- Inter, terutama untuk headline hero terpusat. Inter adalah font yang baik untuk UI kecil, tetapi ketika dipakai untuk semua hal tanpa pasangan, ia menjadi tanda default.
- Space Grotesk, Geist, dan Instrument Serif sebagai kombinasi yang berulang. Ketiganya bukan font yang salah, tetapi penggunaannya yang sama di situs demi situs membuat mereka menjadi tanda.
- Plus Jakarta Sans, DM Sans, Manrope, Outfit, Poppins, Montserrat, dan Roboto juga sering muncul di daftar font yang terlalu umum.
- Pola yang paling khas: satu kata di headline dibuat miring dengan serif (sering Instrument Serif), sementara sisanya sans. Ini kini menjadi salah satu indikator paling kuat dari hasil yang dibuat dengan usaha rendah.

Inter bukan masalah karena jelek. Inter adalah masalah ketika ia dipakai tanpa keputusan: bobot 400, 500, dan 600 untuk semua hal, tracking default, dan tanpa kontras headline.

## Pola yang membuat tipografi terasa AI

| Pola | Bentuknya | Kenapa terasa AI |
|---|---|---|
| Satu font untuk semua | Headline, isi, tombol, dan label memakai satu keluarga | Headline hanya isi yang diperbesar. Tidak ada kontras, tidak ada kepribadian |
| Bobot yang sempit | Hanya 400, 500, 600 dipakai, meski font punya sembilan bobot | Font tidak pernah keluar dari zona nyaman model |
| Tracking negatif bawaan | Headline dikeraskan dengan nilai seperti `-0.025em` | Jarak antar huruf diperkecil secara membabi buta, bukan disesuaikan per ukuran |
| Dua baris headline dengan baris kedua gradien | Kata kedua atau baris kedua diberi gradien ungu | "Sorotan" palsu yang tidak memperkuat pesan |
| Skala yang datar | Perbedaan ukuran antar level kecil, semuanya terlalu mirip | Urutan baca tidak jelas, tidak ada yang paling penting |
| Label semua kapital | Eyebrow dan label section selalu huruf kapital dengan spasi lebar | Pola dari template dashboard yang sudah jenuh |
| Font mono untuk label | Semua label kecil memakai monospace | Trik visual yang sudah menjadi klise |
| Mode gelap dengan kontras pas-pasan | Teks abu sedang di latar gelap, tidak lulus WCAG AA | Masalah fungsional, bukan hanya estetika |
| Teks dalam gambar AI | Huruf hasil gambar, bukan teks yang diset | Tanpa tabel kerning, huruf terlihat seperti huruf tetapi tidak berperilaku seperti huruf |

## Masalah di level glyph, saat font dibuat AI

Risiko yang lebih dalam muncul ketika font itu sendiri dibuat oleh generator. Huruf bisa terlihat masuk akal satu per satu, tetapi gagal sebagai sistem:

- Kerning hilang atau tidak konsisten. Kerning adalah koreksi jarak antar pasangan huruf tertentu, misalnya antara huruf kapital dan tanda kutip, atau angka dan kurung. Tanpa kerning, kata terasa kacau.
- Sidebearing tidak rata. Huruf-huruf yang seharusnya membentuk abu-abu teks yang merata justru membentuk abu-abu yang berbintik.
- Konstruksi huruf tidak konsisten. `o` dan `c` seharusnya dibangun dari konstruksi kurva yang sama, batang huruf `n`, `m`, `h`, dan `u` seharusnya sama atau sengaja berbeda.
- Outline berantakan setelah tracing dari raster. Titik berlebih, kurva tanpa ketegangan, dan struktur titik yang tidak bisa diedit atau diinterpolasi.
- Hinting hilang. Huruf terlihat buram atau bergetar pada ukuran kecil di layar kepadatan standar.
- Metadata salah. Ukuran vertikal yang tidak konsisten antar tabel membuat font berperilaku berbeda antar platform.

Pesan Superside yang relevan: tidak ada GenAI yang mencapai deliverable akhir tanpa review manusia, terutama pada ukuran display, logotype, campuran tipografi, dan teks non-Latin.

## Perbaikan yang terbukti

### 1. Typeframing: tulis copy dulu, gambar belakangan

Tulis dan beri ukuran teks nyata sebelum membuat grafik apa pun. Wireframe low-fidelity yang isinya teks asli dan proporsinya benar memaksa setiap section membuktikan keberadaannya. Jika copy-nya kosong, tipografi apa pun tidak akan menyelamatkan halaman.

### 2. Pilih suara, bukan sekadar font

Tentukan dulu bagaimana merek harus terdengar: industri, editorial, hangat, teknis, atau berani. Baru pilih font yang membawa karakter itu. Dua font yang dipasangkan dengan sengaja, satu display dan satu isi, lebih kuat daripada tumpukan font trendi.

### 3. Bangun skala yang tegas

Buat lompatan yang jelas dari isi ke subjudul ke headline. Gunakan ukuran fluid dengan `clamp()` agar headline besar di desktop dan tetap terbaca di ponsel. Panjang baris isi dijaga agar nyaman dibaca, bukan dipenuhi sampai tepi layar.

### 4. Bobot dan tracking disesuaikan per ukuran

Jangan biarkan satu bobot mengerjakan semua. Headline besar sering cukup dengan bobot menengah karena ukuran yang bekerja, bukan ketebalan. Tracking dikencangkan pada ukuran display dan dilonggarkan pada label kecil. Uji setiap bobot pada ukuran yang benar-benar dipakai.

### 5. Potong sorotan palsu

Hapus gradien pada headline, kata serif miring sebagai aksen, dan label kapital yang hanya menambah visual. Jika sebuah kata perlu ditekankan, gunakan bobot, ukuran, atau warna yang punya alasan.

### 6. Periksa aksesibilitas sebagai bagian dari tipografi

Kontras isi minimal 4.5 banding 1 untuk teks biasa. Jangan memakai abu sedang di latar gelap sebagai teks utama. Uji juga pada ukuran kecil, karena sebagian besar kegagalan kontras muncul di sana.

## Catatan untuk Bahasa Indonesia

- Bahasa Indonesia memakai abjad Latin, jadi cakupan Latin dan Latin Extended yang memadai biasanya cukup. Tetap uji huruf yang sering muncul di copy: huruf kapital, angka, tanda baca, apostrof, dan tanda hubung.
- Plus Jakarta Sans dirancang Tokotype untuk program branding +Jakarta City of Collaboration pada 2020 dan dirilis dengan lisensi SIL Open Font License. Ia punya tujuh bobot, 200 sampai 800, plus italic, dan tersedia sebagai variable font. Ia adalah pilihan yang masuk akal untuk konteks Indonesia, tetapi karena sekarang sudah umum, menggunakannya tanpa keputusan lain akan membuat situs terasa seperti default lain.
- Jangan mengandalkan klaim subset yang tidak benar. Periksa biner font yang sebenarnya dipakai untuk memastikan karakter yang dibutuhkan benar-benar ada, termasuk aksen dan simbol yang mungkin muncul di nama klien.

## Keputusan font untuk Local BPN Creative

Belum dikunci di tahap riset ini. Rekomendasi proses:

1. Jangan pakai Inter untuk semua hal. Jika Inter dipakai sebagai font isi, headline harus memakai font lain dengan karakter yang jelas.
2. Uji pasangan berikut sebagai kandidat, bukan sebagai keputusan final: satu display berkarakter dengan bobot menengah dan satu font isi yang tenang. Plus Jakarta Sans boleh masuk daftar uji, tetapi harus dibedakan dari default melalui pasangan, skala, dan bobot yang sengaja dipilih.
3. Hindari Instrument Serif miring sebagai aksen kata di headline. Pola ini sudah menjadi tanda yang terlalu sering muncul.
4. Setujui lisensi sebelum dipakai. Font berbayar perlu lisensi web yang jelas; font gratis perlu lisensi yang memungkinkan embedding web dan self-hosting.
5. Uji pada copy nyata dalam Bahasa Indonesia, bukan lorem ipsum. Periksa ukuran display, ukuran isi, dan ukuran label sekaligus.

## Daftar periksa tipografi

- [ ] Apakah headline memakai font atau bobot yang berbeda dari isi?
- [ ] Apakah skala punya lompatan yang jelas, bukan perbedaan kecil yang samar?
- [ ] Apakah bobot di luar zona 400 sampai 600 dipakai dengan sengaja di tempat yang tepat?
- [ ] Apakah ada gradien pada headline atau kata serif miring sebagai aksen?
- [ ] Apakah tracking disesuaikan per ukuran, bukan satu nilai untuk semua?
- [ ] Apakah kontras teks sudah diuji, terutama mode gelap jika dipakai?
- [ ] Apakah font yang dipakai sudah diuji dengan karakter dan angka Bahasa Indonesia yang nyata?
- [ ] Apakah lisensi font sudah dipastikan untuk penggunaan web?

## Sumber

- Squareblack, "AI Slop Typography: Font Patterns That Kill Client Trust", https://squareblack.com/slop-typography.html
- Bruvora, "How to Avoid AI-Slop Typography (Font Fixes)", https://www.bruvora.com/blog/stop-ai-slop-typography
- Developers Digest, "AI Design Slop: 16 Patterns That Mark a Site as Vibe-Coded", https://www.developersdigest.tech/blog/ai-design-slop-and-how-to-spot-it
- 925 Studios, "AI Slop Web Design: Complete Guide to Spotting and Fixing Generic Websites (2026)", https://www.925studios.co/blog/ai-slop-web-design-guide
- Tokotype, "+Jakarta Sans Typeface", https://tokotype.github.io/plusjakarta-sans/
- Superside, "What Is Kerning? And Where AI-Generated Type Breaks", https://www.superside.com/knowledge/what-is-kerning
- Everything Fonts, "How AI Is Changing Font Design", https://everythingfonts.com/blog/how-ai-is-changing-font-design
- Font News, "How to Spot AI-Created Letterforms", https://font.news/how-to-spot-ai-created-letterforms-a-practical-forensics-guide

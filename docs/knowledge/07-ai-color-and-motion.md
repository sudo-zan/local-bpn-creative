# 07. Warna dan Gerak AI: Warna Default dan Gerak yang Berulang

## Definisi

AI Color and Motion mencakup dua keputusan yang paling mudah terlihat sebagai default: palet warna yang diambil dari alat, dan animasi yang diambil dari cuplikan paling umum di internet. Keduanya sering salah bukan karena tidak sedap dipandang, tetapi karena tidak pernah dipilih untuk merek ini.

## Pola warna yang paling sering muncul

| Pola | Bentuknya | Kenapa bermasalah |
|---|---|---|
| Palet default Tailwind | Netral slate, gray, atau zinc ditambah indigo atau violet | Ini adalah nilai yang paling sering muncul di tutorial, jadi model mengulanginya |
| Gradien ungu ke biru | Latar hero, tombol, dan teks | Dipakai karena secara statistik paling aman, bukan karena cocok dengan merek |
| Mode gelap permanen | Teks abu sedang di latar gelap | Sering gagal WCAG AA, dan warna status merah dan hijau menjadi sulit dibedakan |
| Skala HSL yang tampak rata | Lightness diubah seragam | Mata manusia tidak mempersepsikan kecerahan sama antar hue. Kuning pada lightness 80 persen terlihat jauh lebih terang daripada biru pada nilai yang sama |
| Warna aksen dipakai sebagai teks | Warna yang mencolok sebagai aksen dipakai sebagai teks isi | Saturasi yang terlihat berani sebagai aksen hampir tidak pernah cukup gelap untuk lulus sebagai teks |
| Opasitas menyembunyikan kontras | `rgba(..., 0.6)` terlihat rapi di Figma tetapi ukurannya jauh lebih rendah | Kegagalan kontras yang tersembunyi, paling umum muncul |
| Teks di atas gambar atau gradien | Rasio tergantung piksel di belakang setiap huruf | Perlu diukur pada titik terburuk, bukan pada rata-rata |
| Placeholder dan border pudar | Placeholder abu terang, border input yang hampir tak terlihat | Placeholder tetap harus memenuhi 4.5 banding 1, dan border UI harus memenuhi 3 banding 1 |
| Fokus hanya berubah warna | Cincin fokus berupa pergeseran warna satu piksel | Pengguna keyboard tidak melihatnya. Fokus harus memenuhi 3 banding 1 terhadap warna di sekitarnya |

## Aturan sistem warna

1. Tiga tingkat yang dipisahkan: hue merek yang sedikit, ramp netral untuk teks dan permukaan, dan warna semantik untuk status. Jangan membuat satu warna merek mengerjakan dua pekerjaan sekaligus.
2. Setiap pasangan depan dan belakang harus diverifikasi saat dipilih, bukan setelahnya. Jika biru merek lulus di atas putih tetapi gagal di atas kartu abu, itu dua biru yang berbeda untuk dua konteks.
3. Pakai token semantik, bukan nilai heksadesimal mentah di komponen: teks utama, teks sekunder, permukaan, border, bahaya, sukses. Setiap token terikat pada permukaan tertentu dengan rasio yang sudah diverifikasi.
4. Jangan membuat mode gelap dengan membalik lightness secara programatik. Setiap pasangan harus diperiksa ulang secara individual, karena pasangan yang lulus di mode terang tidak otomatis lulus di mode gelap.
5. Untuk latar gelap, gunakan abu gelap seperti `#1a1a1a` dengan teks putih tulang seperti `#f1f1f1`, bukan hitam murni dan putih murni. Kontras ekstrem 21 banding 1 dapat menimbulkan halasi bagi pengguna dengan gangguan penglihatan tertentu.
6. Warna tidak boleh menjadi satu-satunya pembawa makna. Status dan tautan harus dibedakan dengan teks, ikon, atau garis bawah, bukan warna saja.
7. Cek state yang jarang diuji: hover, fokus, dinonaktifkan, terpilih, dan error. Placeholder, border input, ikon, dan cincin fokus masuk daftar ini.

Ambang WCAG AA yang dipakai di sini: teks normal 4.5 banding 1, teks besar 3 banding 1, komponen UI dan grafik bermakna 3 banding 1.

## Pola gerak yang paling sering muncul

| Pola | Bentuknya | Kenapa terasa AI |
|---|---|---|
| Fade-in-up di mana-mana | `opacity 0` dan `translateY(20px)` menjadi terlihat, durasi 0.3 sampai 0.6 detik, easing `easeOut` | Ini adalah cuplikan paling aman di internet. Karena tidak bisa merusak layout, model memakainya untuk semua elemen |
| Animasi saat muat halaman | Semua elemen bergerak sekaligus, termasuk yang jauh di bawah lipatan | Pengguna melihat halaman yang sudah selesai bergerak saat menggulir |
| Stagger berindeks | `delay: i * 0.1` untuk setiap item grid | Stagger hanya bermakna untuk urutan yang benar-benar berurutan |
| Satu easing untuk semua | `easeOut` untuk masuk, keluar, dan hover | Masuk seharusnya melambat, keluar seharusnya mempercepat, dan momen playful boleh memakai overshoot yang jarang |
| Hover hanya mengubah opasitas | Tombol menjadi sedikit lebih terang tanpa memberi informasi | Hover yang baik memberi tahu apa yang akan terjadi |
| Gerak ambient di mana-mana | Gradien yang melayang, marquee, partikel, video loop | Halaman terasa ramai sebelum satu kata pun dibaca |
| Parallax di setiap section | Setiap section bergeser dengan kecepatan berbeda | Kebisingan, bukan ciri khas |

## Aturan gerak

1. Pisahkan lima lapisan gerak: masuk, state, transisi, ambient, dan scroll driven. Brief yang tidak menyebut lapisan mana pun akan mendapat default di semua lapisan. Biasanya dua lapisan diisi dengan baik, satu minimal, dan dua dibiarkan kosong. Untuk lapisan ambient, jawaban yang jujur sering kali adalah tidak ada.
2. Variasikan berdasarkan peran, bukan berdasarkan indeks. Headline utama naik dan memudar, subjudul mengikuti 80 milidetik kemudian, dan tombol ajakan sudah ada dari frame pertama agar bisa diklik segera.
3. Gerakkan hanya transform dan opasitas. Mengubah lebar, tinggi, posisi, atau bayangan memaksa layout ulang setiap frame. Gunakan IntersectionObserver agar elemen bergerak saat masuk viewport, bukan saat halaman dimuat.
4. Campur easing: masuk melambat, keluar mempercepat, overshoot seperti `cubic-bezier(0.34, 1.56, 0.64, 1)` hanya untuk satu atau dua momen.
5. Beri satu cabang `prefers-reduced-motion: reduce` yang menetapkan keadaan akhir dan mematikan pin atau gerakan scroll. Gerak tidak boleh menghalangi isi yang dibaca.
6. Hitung apa yang bergerak tanpa disentuh. Satu adalah tanda, dua adalah gaya, empat atau lebih adalah default yang tidak pernah dipilih.

## Penerapan ke Local BPN Creative

- Gerak paling aman adalah gerak yang mengikuti proses nyata. Lima langkah pemesanan boleh stagger karena urutannya benar-benar berurutan.
- Portofolio boleh memakai hover yang mengungkap spesifikasi, bukan sekadar mengubah opasitas. Gerakan itu memberi informasi.
- Katalog dan tabel spesifikasi boleh tidak bergerak saat digulir. Pengunjung datang untuk membaca, bukan menonton.
- Mode gelap tidak wajib. Jika ditambah, buat paletnya sendiri dan verifikasi pasangan secara terpisah. Jangan membalik nilai mode terang.
- Palet awal tidak boleh berasal dari default Tailwind. Mulai dari token bernama dengan nilai heksadesimal yang dipilih manusia, lalu verifikasi kontrasnya.

## Daftar periksa warna dan gerak

- [ ] Apakah semua pasangan teks dan permukaan sudah diverifikasi dengan kalkulator kontras?
- [ ] Apakah placeholder, border, ikon, dan cincin fokus sudah dicek?
- [ ] Apakah mode gelap, jika ada, punya pasangan yang diverifikasi sendiri?
- [ ] Apakah warna tidak menjadi satu-satunya pembawa makna?
- [ ] Apakah ada elemen yang memakai fade-in-up yang sama? Jika semua, ubah strukturnya.
- [ ] Apakah ada animasi yang bergerak saat halaman dimuat jauh di bawah lipatan?
- [ ] Apakah ada gerak ambient tanpa alasan? Jika ya, hapus.
- [ ] Apakah ada cabang `prefers-reduced-motion`?
- [ ] Apakah gerak hanya memakai transform dan opasitas?

## Sumber

- 137Foundry, "Build a Web Color System That Passes Contrast Checks", https://137foundry.com/articles/web-color-system-accessible-contrast
- Web Accessibility Checker, "Color Contrast WCAG Requirements: Testing and Fixing Guide 2026", https://web-accessibility-checker.com/en/blog/color-contrast-wcag-guide
- DEV Community, "Dark Mode Accessibility: Why a Theme Toggle Doesn't Satisfy WCAG Contrast", https://dev.to/giriprasad_patil_c2719c67/dark-mode-accessibility-why-a-theme-toggle-doesnt-satisfy-wcag-contrast-21ni
- AccessWiser, "Dark Mode Accessibility: What Helps, What Hurts, and How to Build It", https://www.accesswiser.com/blog/dark-mode-accessibility
- Website Accessibility Checker, "How to Fix Color Contrast Issues (With Real Code Examples)", https://websiteaccessibilitychecker.net/blog/how-to-fix-color-contrast-issues
- Sailop, "Motion Slop: How Fade-In-Up Became the text-gray-600 of Animation", https://sailop.com/blog/motion-slop-fade-in-up-scroll-animation-2026
- DEV Community, "Framer Motion + View Transitions API: 4 UI Motion Patterns That Stop Looking AI-Generated", https://dev.to/kenimo49/framer-motion-view-transitions-api-4-ui-motion-patterns-that-stop-looking-ai-generated-25gg
- Thanor, "Animated website AI, specified not prompted", https://thanor.ai/blog/animated-website-ai
- Made by Oversight, "How to Build Scroll-Based Interactive Website Sections With AI", https://www.madebyoversight.com/post/how-to-build-scroll-based-interactive-website-sections-with-ai

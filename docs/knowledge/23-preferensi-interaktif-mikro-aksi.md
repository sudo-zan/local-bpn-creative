# 23. Preferensi Interaktif: Banyak Mikro-Aksi, Tetapi Bukan Kebisingan

## Keputusan yang dipilih

Setiap elemen interaktif wajib punya umpan balik yang terlihat, tetapi semua umpan balik itu mengikuti satu sistem gerak bersama. Banyak mikro-aksi berarti banyak pasangan pemicu dan umpan balik yang disengaja, bukan banyak animasi yang berbeda untuk setiap komponen.

Kerangka yang dipakai adalah kerangka Dan Saffer: setiap mikro-interaksi punya pemicu, aturan, umpan balik, dan loop atau mode. Satu mikro-interaksi melakukan satu hal. Jika hover juga memicu tooltip, mengubah kursor, dan memutar suara, itu empat mikro-interaksi yang bertarung dalam satu.

## Token gerak yang dipilih

Tiga durasi saja, dipakai di seluruh situs:

| Token | Durasi | Dipakai untuk |
|---|---|---|
| Cepat | 100 sampai 150ms | Perubahan hover, fokus, dan tekan |
| Standar | 200 sampai 300ms | Toggle, panel, modal, transisi |
| Lambat | 300 sampai 400ms | Masuk elemen besar dan sequence hero |

Tidak ada animasi yang dipicu pengguna melebihi 500ms. Lebih dari itu terasa seperti lag, bukan gerak yang disengaja. Durasi diskalakan menurut jarak dan ukuran: elemen kecil yang bergerak 20px tidak berbagi durasi dengan panel full-bleed yang bergerak 800px. Jarak dua kali lipat menambah durasi sekitar 30 sampai 50%.

Easing yang dipilih:

- Masuk: ease-out, misalnya `cubic-bezier(0.16, 1, 0.3, 1)`. Objek tiba dengan energi dan melambat saat mendarat.
- Keluar: ease-in, misalnya `cubic-bezier(0.7, 0, 0.84, 0)`. Objek mempercepat perginya.
- Bergerak di layar: ease-in-out simetris, misalnya `cubic-bezier(0.65, 0, 0.35, 1)`.
- Overshoot hanya untuk satu atau dua momen yang memang playful, misalnya `cubic-bezier(0.34, 1.56, 0.64, 1)`. Arketipe premium tidak memakai overshoot.
- Linear hanya untuk loop kontinu seperti spinner dan progress bar. Gerak spasial linear terasa robotik.

## Pola yang dipilih

1. Tekan langsung. Setiap klik terasa terhubung ke tindakan fisiknya: `scale(0.97)` pada `:active` selama 100ms, dengan penurunan opasitas ringan ke 0,85. Gunakan `:focus-visible`, bukan `:focus`, agar ring fokus hanya muncul untuk navigasi keyboard.
2. Hover underline yang tumbuh dari tengah dengan `transform: scaleX()` dan `transform-origin: center`, bukan garis yang muncul seketika. Ini lebih halus daripada garis instan dan menandakan interaktivitas tanpa mengubah kursor.
3. Stagger yang dibatasi. Inkremen 40 sampai 60ms antar item, dibatasi 5 sampai 6 item. Item berikutnya muncul bersama item keenam. Total reveal kelompok tidak melebihi 600 sampai 800ms. Stagger hanya untuk urutan yang benar-benar berurutan, misalnya lima langkah pemesanan.
4. Validasi inline saat blur, bukan saat setiap ketukan. Kesalahan yang muncul sebelum pengguna selesai mengetik terasa seperti ditegur. Setelah kesalahan muncul, validasi real-time boleh dipakai saat pengguna memperbaiki.
5. Tombol submit masuk state loading segera saat diklik, dinonaktifkan agar tidak dikirim ulang, dan memulihkan dengan pesan kesalahan spesifik jika gagal. Jangan biarkan formulir diam setelah Submit ditekan.
6. Indikator progress yang terukur hanya jika progres benar-benar dapat dihitung. Bila tidak, gunakan state aktivitas atau kesalahan yang jujur. Baris progress 2px di atas formulir multi-langkah mengurangi abandonment lebih dari perancangan ulang layout formulir.
7. Indikator tab yang meluncur. Lacak posisi dan lebar tab aktif, lalu gerakkan satu elemen indikator dengan `transform: translateX()` selama 180ms ease-in-out. Lebih halus daripada mengganti border per tab dan menghindari penghitungan ulang layout.
8. Skeleton, bukan spinner kosong, untuk konten yang sedang dimuat. Skeleton menunjukkan isi yang datang ke bentuknya, bukan putaran di ruang kosong.

## Yang ditolak

- Animasi hover pada setiap elemen dengan gaya berbeda. Jika semua link, kartu, dan tombol punya animasi hover berbeda, antarmuka menjadi bising. Semua kartu memakai perlakuan hover yang sama, semua link teks memakai perilaku underline yang sama.
- Spinner tak berujung untuk operasi instan di bawah 50ms. Untuk operasi cepat yang asinkron, 50 sampai 200ms, update UI optimis lebih baik daripada spinner.
- Menganimasi container sambil mengubah isinya pada saat yang sama. Urutkan: fade out, tukar isi, fade in. Atau jaga container stabil dan animasi hanya isinya.
- Parallax pada hero. Parallax dapat menyakiti pengguna dengan gangguan vestibular, sering terlihat rusak atau lambat di ponsel, dan memaksa browser menghitung ulang posisi saat menggulir.
- Flip kartu 3D CSS untuk mengungkapkan informasi sekunder. Pengguna menemukan kartu belakang secara kebetulan, dan isinya tidak terlihat oleh pengguna yang tidak memakai pointer. Panel inline atau detail panel bekerja lebih baik.
- Animasi di setiap elemen pada muat halaman. Batasi animasi masuk ke satu atau dua elemen per halaman, biasanya area konten utama. Sisanya muncul seketika.
- Menggerakkan properti layout. Hanya `transform` dan `opacity` yang dapat dianimasikan, karena keduanya berjalan di thread compositor dan tidak memblokir thread utama.

## Aksesibilitas sebagai syarat, bukan tambahan

- Setiap perubahan state yang dikomunikasikan oleh mikro-interaksi juga harus dikomunikasikan melalui saluran non-animasi: label teks, ikon, atau pengumuman ARIA.
- Jangan mengandalkan warna saja. Border merah untuk kesalahan formulir harus disertai pesan kesalahan dan ikon.
- Dukungan `prefers-reduced-motion: reduce`. Ganti gerakan dengan perubahan state instan atau crossfade. Jangan hapus umpan balik sepenuhnya, karena umpan balik itu berkomunikasi, bukan dekorasi.
- Target sentuh minimal 48 kali 48 dp untuk kontrol utama, dan minimal 44px pada web mobile.
- Gunakan `aria-live="polite"` untuk toast dan pesan validasi.

## Penerapan ke LBC

- Filter katalog memberi umpan balik instan saat kategori dipilih, tanpa me-render ulang seluruh grid dengan berat. Lihat `14-performance-core-web-vitals.md` untuk batas INP.
- Kartu portofolio memakai hover yang mengungkapkan spesifikasi, bukan sekadar mengubah opasitas.
- Tombol WhatsApp dan telepon memakai umpan balik tekan yang sama dengan semua tombol primer, dan labelnya menjelaskan hasil.
- Formulir konsultasi memakai validasi saat blur, pesan spesifik di samping field, dan tombol loading yang pulih dengan pesan kesalahan spesifik.

## Daftar periksa penerimaan

- [ ] Tiga token durasi saja dipakai di seluruh situs
- [ ] Easing masuk ease-out, keluar ease-in, di layar ease-in-out
- [ ] Semua elemen interaktif punya state hover dan `:active`, dan fokus terlihat
- [ ] Stagger dibatasi 40 sampai 60ms dan tidak melebihi 6 item
- [ ] Hanya `transform` dan `opacity` yang dianimasikan
- [ ] Tidak ada parallax, flip kartu 3D, atau animasi masuk di setiap elemen
- [ ] `prefers-reduced-motion` dihormati, umpan balik tersedia melalui teks dan ikon
- [ ] Formulir punya state loading, validasi saat blur, dan pesan kesalahan spesifik

## Sumber

- Viral Patel Studio, "Micro-Interactions in UX: Design Patterns, Triggers", https://viralpatelstudio.in/blogs/micro-interactions-ux-design-patterns-examples-2025
- Social Animal, "Micro-Interactions: Timing, CSS, and INP", https://socialanimal.dev/blog/micro-interactions-web-design/
- Empire UI, "UI Microinteractions in 2026", https://empire-ui.com/blog/ui-microinteractions-guide
- GetDOM, "Mastering Micro Interaction Design: 2026 Guide", https://getdom.studio/blog/micro-interaction-design
- Eleken, "Microinteractions Examples That Improve UX and Feedback", https://www.eleken.co/blog-posts/micro-interactions
- Launchpad Design, "Micro-Interactions in UX Design: Why They Matter", https://launchpad-design.co.uk/micro-interactions-ux-design-small-details-big-difference/
- Denny Pratama, "11 Motion and Micro-Interaction Patterns Worth Using", https://dennypratama.com/blog/motion-micro-interaction-patterns-production-ui-ux
- iart-ai, "web-animation-skills: micro-interaction", https://github.com/iart-ai/web-animation-skills/blob/main/skills/micro-interaction/SKILL.md

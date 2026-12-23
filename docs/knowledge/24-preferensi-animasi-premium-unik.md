# 24. Preferensi Animasi Premium: Unik, tetapi Terkontrol

## Keputusan yang dipilih

Premium di sini tidak berarti mahal atau berdekorasi. Premium berarti satu karakter gerak yang konsisten, dengan easing tanda tangan, palet durasi, dan pola masuk yang sama di seluruh situs. Arketipe yang dipilih adalah premium: durasi 350 sampai 600ms untuk gerak besar, easing `cubic-bezier(0.4, 0, 0.2, 1)`, overshoot 0%. Elegan, minimal, mewah, dan sopan.

Setiap gerakan harus menjawab pertanyaan yang diam-diam diajukan pengguna: "Apakah itu berhasil?", "Ke mana saya pergi?", atau "Apa yang berubah?" Jika menghapus animasi tidak membuat apa pun membingungkan, animasi itu tidak dibutuhkan.

## Identitas gerak yang dipilih

Tiga konstanta yang mendefinisikan identitas gerak:

1. Satu easing tanda tangan untuk 80% gerak: `cubic-bezier(0.4, 0, 0.2, 1)`.
2. Palet durasi tiga nilai: cepat 100 sampai 200ms untuk mikro-interaksi, standar 200 sampai 400ms untuk transisi UI, lambat 400 sampai 800ms untuk elemen hero dan layar penuh.
3. Satu pola masuk yang konsisten: elemen datang dari bawah 20px, opasitas dari 0, dengan kurva melengkung ringan, lalu bayangan tiba 50ms kemudian dan isi memudar 100ms setelah kartu mendarat.

Dua aturan sepertiga yang mengunci koreografi:

- Aturan jarak: tidak ada gerak yang menempuh lebih dari sepertiga layar tanpa perubahan keyframe. Geseran panjang yang tidak terputus terbaca sebagai template yang bergerak, bukan sesuatu yang terjadi.
- Aturan simultanitas: dengan 3 atau lebih elemen, tidak lebih dari sepertiga yang bergerak aktif pada saat yang sama. Sisanya menahan atau bergerak sebagai ambient.

Budget stagger:

| Pola | Delay | Budget total | Dipakai untuk |
|---|---|---|---|
| Mikro cascade | 20 sampai 40ms | Di bawah 200ms | Item list, sel grid |
| Standar | 50 sampai 100ms | Di bawah 400ms | Kartu, panel |
| Dramatik | 100 sampai 200ms | Di bawah 600ms | Section hero |

Total stagger selalu di bawah 500 sampai 600ms.

## Tiga lapisan gerak

Gerak datar berarti lapisan hilang. Gerak yang dapat dipercaya berjalan dalam tiga lapisan sekaligus:

- Primer: tindakan utama yang diikuti mata, yaitu gerak hero.
- Sekunder: kekayaan pendukung yang bereaksi terhadap gerak primer, yaitu bayangan bergeser, ikon bergeser, atau label yang mendarat terlambat.
- Ambient: kehidupan latar yang tidak pernah menuntut perhatian, yaitu gradien lambat atau pulsa low-contrast. Untuk LBC, lapisan ambient biasanya dijawab dengan tidak ada. Menulis "tidak ada" di samping lapisan ambient adalah hal yang mencegah model mengarang gradien mesh yang melayang.

## Prinsip yang dipilih

- Perlambatan masuk, percepatan keluar. Masuk mendekati (fast start, gentle landing), keluar menjauh (gentle start, fast departure). Bergerak di layar memakai ease-in-out. Linear hanya untuk putaran kontinu dan progress.
- Antisipasi: gerakan kecil berlawanan 100 sampai 200ms sebelum tindakan utama, misalnya skala 0,97 selama 50ms sebelum pop.
- Follow-through dan overlapping: bagian anak terus bergerak 50 sampai 150ms setelah induk berhenti, dan berhenti 100 sampai 200ms kemudian. Bayangan dan label mendarat setelah kartu.
- Aksi sekunder: 30 sampai 50% amplitudo primer, 50 sampai 100ms kemudian, dengan easing berbeda. Bayangan, glow, atau bagian terkait pada tween atau keyframe sendiri.
- Koreografi berarah: semua elemen masuk dari arah yang sama atau asal bersama. Arah campuran sama dengan kekacauan. Counter-motion: hero bergerak ke kanan, ambient bergerak ke kiri pada kecepatan 20 sampai 30%.
- Jarak diskalakan durasi: 100px adalah dasar. 200px membutuhkan 1,3 kali. 400px membutuhkan 1,6 kali. Masuk 30 sampai 50% lebih lama daripada keluar.
- Fisika untuk gerakan yang dapat diganggu: spring dengan stiffness 300, damping 30, mass 1 untuk respons snappy. Bezier untuk sequence yang terchoreografikan dan terkunci timeline.
- Shared-element transition untuk hubungan: saat thumbnail produk mengembang menjadi tampilan detail, animasi memberi tahu pengguna bahwa layar baru adalah hal yang mereka sentuh. Gunakan `layoutId` yang sama pada kedua elemen.
- Hanya `transform` dan `opacity`. Animasi width, height, top, atau margin memaksa browser menghitung ulang layout setiap frame dan menyebabkan stutter. `will-change: transform` hanya ditambahkan pada elemen yang akan bergerak dan dihapus setelah berhenti.

## Yang ditolak

- Fade-in-up yang sama di semua elemen. Satu fade-up yang ditempatkan dengan sengaja pada headline hero itu baik. Setiap elemen mendapat fade yang sama itu template.
- Gerak ambient di mana-mana: gradien yang melayang, marquee, partikel, video loop. Halaman terasa ramai sebelum satu kata pun dibaca.
- Overshoot dan bounce sebagai kebiasaan. Overshoot dipakai hanya untuk satu atau dua momen playful. Arketipe premium memakai overshoot 0%.
- Animasi yang menunda fungsi utama. Aksi inti harus terasa instan. Animasi tidak boleh menunda tombol primer.
- Animasi tanpa cabang `prefers-reduced-motion`. Cabang ini menetapkan state akhir dan menonaktifkan pin serta gerakan scroll.

## Penerapan ke LBC

- Hero: satu urutan masuk yang terchoreografikan, headline dulu, lalu gambar, lalu ajakan. Sisa halaman muncul seketika atau memakai stagger kecil saat masuk viewport.
- Portofolio: kartu masuk dengan stagger standar 50ms, dibatasi 6 item. Hover kartu mengungkapkan spesifikasi, bukan mengulang animasi masuk.
- Proses pemesanan: stagger 50 sampai 100ms dibenarkan karena urutannya nyata.
- Katalog dan tabel spesifikasi: tidak bergerak saat digulir. Pengunjung datang untuk membaca, bukan menonton.
- Tombol: umpan balik tekan 100ms, masuk ease-out, keluar ease-in, tanpa overshoot.

## Daftar periksa penerimaan

- [ ] Satu easing tanda tangan dipakai untuk 80% gerak
- [ ] Palet durasi tiga nilai: cepat, standar, lambat
- [ ] Tidak ada gerak yang menempuh lebih dari sepertiga layar tanpa keyframe
- [ ] Tidak lebih dari sepertiga elemen bergerak aktif pada saat yang sama
- [ ] Tiga lapisan gerak didefinisikan, dan lapisan ambient biasanya dijawab "tidak ada"
- [ ] Hanya `transform` dan `opacity` yang dianimasikan
- [ ] Total stagger di bawah 600ms
- [ ] Cabang `prefers-reduced-motion` menetapkan state akhir

## Sumber

- SummationWorks, "Motion Design Principles for Web and Apps", https://summationworks.com/blog/motion-design-principles
- Subclip, "Motion Design Principles: Timing, Easing and the 12 Principles for Video", https://www.subclip.app/agent-skills/community/motion-design-principles
- LottieFiles, "motion-design-skill: choreography", https://github.com/LottieFiles/motion-design-skill/blob/main/skills/motion-design/director/choreography.md
- iart-ai, "motion-design-skills: animation-principles", https://github.com/iart-ai/motion-design-skills/blob/main/skills/animation-principles/SKILL.md
- Girard Media, "Brand Motion Design and Animation Guidelines", https://girardmedia.com/blog/brand-motion-design-animation-guidelines
- Fluent 2 Design System, "Motion", https://fluent2.microsoft.design/motion
- dylantarre, "animation-principles: web-motion-design", https://github.com/dylantarre/animation-principles/blob/main/docs/01-by-domain/web-motion-design.md

# Knowledge Base: Desain untuk Website Local BPN Creative

Status: riset pengetahuan, bukan aset website final.

## Kebijakan bahasa (wajib konsisten)

Semua isi dokumen ini ditulis dalam Bahasa Indonesia: judul, heading, paragraf, tabel, dan daftar periksa. Bahasa Inggris hanya dipakai untuk hal-hal berikut:

1. Istilah teknis yang belum punya padanan baku dalam Bahasa Indonesia, misalnya hero, grid, token, variable font, optical size, dan layout. Istilah ini tidak diterjemahkan setengah jalan.
2. Nama produk, perpustakaan, dan merek, misalnya Tailwind, shadcn/ui, Astro, Next.js, Plus Jakarta Sans, dan Fraunces.
3. Kode, atribut HTML, nama file, dan nilai CSS, misalnya `fetchpriority`, `loading="lazy"`, dan `wght`.
4. Judul sumber asli dan URL-nya, yang tidak diterjemahkan.

Nama file tetap memakai slug Bahasa Inggris (misalnya `01-ai-design.md`) hanya sebagai pengenal stabil untuk tautan. Isi file-nya Bahasa Indonesia. Website yang dibangun dari folder ini memakai Bahasa Indonesia sebagai bahasa utama dan Bahasa Inggris sebagai bahasa kedua, dengan penanda `id | en`, sesuai `04-local-bpn-creative-direction.md`.

## Aturan global untuk semua dokumen di folder ini

1. Tidak memakai tanda hubung panjang (em dash) dalam website, copy, dan dokumen desain. Gunakan tanda hubung pendek, koma, titik dua, atau kalimat baru.
2. Bahasa website utama: Bahasa Indonesia. Bahasa Inggris sebagai bahasa kedua, dengan penanda `id | en`.
3. AI hanya asisten. Arah visual, pilihan font, warna, dan prioritas halaman harus diputuskan manusia, lalu didokumentasikan sebagai token dan aturan yang bisa diulang.
4. Setiap pola "generik AI" yang tercatat di sini adalah pola yang harus dicegah, bukan gaya yang ditiru. Jika sebuah pola kebetulan cocok, gunakan karena alasan yang jelas, bukan karena itu default.

## Daftar isi

| File | Isi |
|---|---|
| `01-ai-design.md` | Apa itu AI Design, kenapa hasilnya terlihat sama, dan pola visual, warna, serta copy yang paling sering muncul |
| `02-ai-layouts.md` | Pola layout yang dihasilkan AI, kenapa pola itu terasa datar, dan cara membangun layout yang punya struktur |
| `03-ai-typography.md` | Pola tipografi AI, font yang terlalu sering dipakai, masalah kerning dan skala, serta cara memilih font dengan sengaja |
| `04-local-bpn-creative-direction.md` | Penerapan ke Local BPN Creative: posisi, bahasa, arah visual, checklist audit, dan keputusan yang masih perlu diambil |
| `05-ai-imagery.md` | Pola gambar AI, foto asli versus stok dan mockup, serta prosedur foto produk |
| `06-ai-copy.md` | Pola teks generik, suara merek dari contoh, daftar kata yang dilarang, dan contoh copy untuk Local BPN Creative |
| `07-ai-color-and-motion.md` | Warna default dan kontras WCAG, serta gerak fade-in-up yang berulang dan cara memerintahkannya dengan spesifikasi |
| `08-ai-icons.md` | Satu perpustakaan ikon, ikon di dalam lingkaran tinted, emoji, dan pencampuran gaya |
| `09-ai-forms-and-conversion.md` | Placeholder sebagai label, validasi on blur, kesalahan spesifik, dan formulir konsultasi untuk Local BPN Creative |
| `10-accessibility.md` | Kegagalan aksesibilitas yang tidak terlihat, semantik HTML, fokus, target sentuh, dan pemeriksaan keyboard serta pembaca layar |
| `11-local-search-and-structured-data.md` | JSON-LD LocalBusiness, `hreflang` id dan en, dan konsistensi nama, alamat, telepon, serta jam buka |
| `12-variable-typography-and-font-decision.md` | Sumbu variable font, `opsz`, anggaran byte, protokol uji dengan copy Bahasa Indonesia nyata, dan matriks kandidat font |
| `13-editorial-grid-system.md` | Grid kolom 12, grid modular, ritme baseline, komposisi asimetris 7/5 dan 8/4, dan mosaik portofolio feature, tall, wide |
| `14-performance-core-web-vitals.md` | LCP, INP, dan CLS di persentil ke-75 data lapangan, AVIF, `fetchpriority`, dan pengukuran lab versus lapangan |
| `15-logo-and-brand-mark.md` | Jebakan kesamaan logo AI, aturan untuk merek cetak satu warna, dan protokol uji lineup, favicon, dan grayscale |
| `16-color-token-system-oklch.md` | Skala tonal OKLCH 11 stop, tiga tingkat token, disiplin 60-30-10, dan pemetaan mode gelap lewat token semantik |
| `17-information-architecture-and-sitemap.md` | Navigasi primer enam item, struktur tiga tingkat, halaman depan, label berbahasa pengguna, dan rencana card sort serta tree test |
| `18-photography-shoot-plan.md` | Setup dua lampu yang dikunci, shot list per kategori, sesi berdasarkan setup, dan alur gambar referensi untuk katalog |
| `19-print-production-guide.md` | Perbandingan sablon, DTG, bordir, UV, dan laser: substrat, minimum, daya tahan, dan persyaratan berkas untuk klien |
| `20-privacy-uu-pdp-and-forms.md` | UU PDP 27/2022 dan PP 33/2026: enam dasar hukum, tujuh pengungkapan, persetujuan, dan tenggat 3 x 24 jam |
| `21-stack-and-deployment-decision.md` | Astro versus Next.js dan Hugo, aturan gambar `astro:assets`, Content Collections, dan backend formulir untuk situs statis |
| `22-preferensi-responsif-300-1200.md` | Mobile-first 300 sampai 1200+ px, breakpoint dari isi dalam rem, grid `auto-fit`, tipografi `clamp()`, dan container query |
| `23-preferensi-interaktif-mikro-aksi.md` | Mikro-interaksi dengan pemicu, aturan, umpan balik, token durasi tiga nilai, tekan langsung, dan skeleton |
| `24-preferensi-animasi-premium-unik.md` | Arketipe premium 350 sampai 600ms, satu easing tanda tangan, tiga lapisan gerak, dan aturan sepertiga |
| `25-preferensi-ui-premium-unik.md` | Premium sebagai restraint dan sistem token, asimetri yang disengaja, foto art-directed, dan uji penghilangan logo |
| `26-preferensi-nada-dan-tipografi.md` | Suara tetap dan nada situasional, daftar kata yang dibiarkan, kalimat di bawah 20 kata, dan tipografi sebagai kepribadian |
| `27-preferensi-performa-mobile.md` | Anggaran JS dan CSS, prioritas resource, lazy loading, dan pengujian di perangkat nyata dengan throttle 4G |
| `28-preferensi-alokasi-memori.md` | Biaya memori terdekode gambar, layer compositing, pembebasan memori native, dan batas cache |
| `29-preferensi-otentik-bukan-generik.md` | Otentisitas dari perilaku lokal, bahasa, bahan, dan sejarah; uji penghilangan lokasi dan foto bengkel |
| `30-preferensi-dinamis.md` | Dinamisme sebagai sumber data, aturan, dan renderer; halaman default yang dapat di-crawl, edge di bawah 100ms, tanpa flicker |

## Cara memakai folder ini

1. Baca `01-ai-design.md` sebelum diskusi arah visual apa pun.
2. Saat merancang halaman, buka `02-ai-layouts.md` dan `03-ai-typography.md` sebagai daftar periksa pencegahan.
3. Saat menulis brief atau prompt untuk alat bantu, salin aturan dari `04-local-bpn-creative-direction.md` ke dalam brief tersebut. Jangan memberi brief berupa kata sifat saja seperti "modern", "premium", atau "minimal". Beri nilai yang spesifik: font, heksadesimal warna, skala ruang, dan satu aturan layout yang harus diikuti.
4. Setelah halaman dibuat, jalankan checklist audit di `04-local-bpn-creative-direction.md` sebelum dianggap selesai.

## Sumber utama

Sumber dibaca pada pencarian riset dan dicatat di masing-masing file. Ringkasnya, pola yang sama muncul berulang di beberapa sumber independen: Curio, Clevyr, Rottoways, Developers Digest, Superdesign, medjiz, Squareblack, Bruvora, 925 Studios, Sailop, DEV Community, Superside, Everything Fonts, dan Font News.

Catatan penting: istilah "AI slop" adalah istilah komunitas untuk hasil yang teknisnya berfungsi tetapi tidak punya sudut pandang, spesifisitas merek, dan alasan desain. Istilah ini dipakai di sini sebagai alat deteksi, bukan sebagai penghinaan terhadap alat AI.

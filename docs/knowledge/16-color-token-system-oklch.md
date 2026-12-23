# 16. Sistem Token Warna dalam OKLCH: Aturan Konstruksi Detail

## Mengapa OKLCH, dan mengapa bukan HSL

OKLCH adalah bentuk silindris dari OKLab dengan lightness perseptual. Langkah yang sama dalam L menghasilkan warna yang sama terang tanpa memandang hue, dan langkah yang sama dalam chroma menghasilkan warna yang sama jenuhnya. Dalam HSL, kuning pada lightness 50 tampak jauh lebih terang daripada biru pada lightness 50, sehingga skala yang dibangun dengan menaikkan lightness HSL terasa tidak rata di produksi.

Aturannya sederhana: hasilkan ramp warna dalam OKLCH, jangan pernah menginterpolasi nilai hex secara membabi buta. Skala yang dibangun dengan melangkah L dari 0,15 sampai 0,92 dalam langkah yang sama terbaca merata, entah dibangun dalam biru, merah, atau hijau.

## Model token tiga tingkat

| Tingkat | Isinya | Contoh | Siapa yang memakainya |
|---|---|---|---|
| Primitive | Nilai warna mentah saja, tanpa makna | `color.blue.500`, `color.neutral.200` | Tidak pernah dipakai komponen |
| Semantic | Makna yang dipasangkan ke primitive | `color.surface.default`, `color.text.primary`, `color.border.interactive` | Komponen memakai lapisan ini |
| Component | Override terbatas untuk satu komponen | `button.background.primary` | Hanya ketika komponen harus menyimpang tanpa akses tak terbatas ke primitive |

Makna harus ada di namanya. `color.danger-text` itu benar, `color.red-700` bukan. Danger, success, dan warning hanya untuk status, tidak pernah sebagai dekorasi.

Ketika tema berubah, hanya penugasan semantic yang berubah. Primitive tetap tidak tersentuh. Mode gelap adalah pemetaan ulang semantic, bukan palet kedua warna mentah yang disebarkan ke komponen. Memetakan ulang semantic juga berarti warna merek sering perlu bergeser satu atau dua langkah lebih terang di mode gelap untuk menjaga kontras.

## Membangun ramp 11 stop

Skala standar berjalan 50, 100, 200, 300, 400, 500, 600, 700, 800, 900, 950. Titik tengah, 500, adalah jangkar merek.

| Stop | Target OKLCH L | Peran tipikal |
|---|---|---|
| 50 | 0,97 sampai 0,985 | Latar tint halus, wash hover |
| 100 | 0,93 sampai 0,965 | Permukaan lembut, isi tag |
| 200 | 0,87 sampai 0,925 | Isi dinonaktifkan, tint divider |
| 300 | 0,78 sampai 0,87 | Border, outline samar |
| 400 | 0,68 sampai 0,78 | Ikonografi muted, display besar |
| 500 | 0,58 sampai 0,68 | Jangkar merek, mid-tone |
| 600 | 0,49 sampai 0,585 | Tombol primer bawaan di mode terang |
| 700 | 0,41 sampai 0,50 | Hover tombol, langkah teks aman merek |
| 800 | 0,33 sampai 0,42 | State aktif dan ditekan |
| 900 | 0,25 sampai 0,34 | Teks latar gelap |
| 950 | 0,12 sampai 0,23 | Latar dalam yang pekat |

Aturan konstruksi:

1. Tetapkan hue dan chroma, ubah hanya lightness. Warna merek yang vivid berada sekitar chroma 0,18 sampai 0,25, netral abu sekitar 0,00 sampai 0,03.
2. Gunakan puncak chroma. Chroma memuncak sekitar stop 400 sampai 600 dan mereda ke kedua ujung. Saturasi penuh pada L 0,9 tampak garish, dan pada L 0,2 tampak keruh. Warna sangat terang dan sangat gelap tidak dapat memegang chroma tinggi tanpa keluar dari gamut sRGB, jadi jepit chroma di ekstrem.
3. Sebarkan nilai L secara linear dari sekitar 0,97 sampai 0,12, lalu audit langkah perseptual dengan mengekspor swatch dan menyipitkan mata. Langkah yang tampak jauh lebih besar atau lebih kecil dari tetangganya perlu nilai L-nya disesuaikan.
4. Sesuaikan stop 500 agar mencapai setidaknya 4,5:1 terhadap putih jika ia akan menjadi permukaan interaktif bawaan di latar terang. Jika tidak, pilih langkah teks aman, biasanya 600 atau 700, untuk teks dan tautan. Jangan pernah memakai warna merek mentah sebagai teks.
5. Netral mendapat tint chroma rendah dalam arah hue merek. Netral yang sedikit di-tint terasa lebih halus daripada abu murni, dan tetap menyatu lintas tema. Gunakan 9 sampai 11 langkah dari dekat putih sampai dekat hitam.
6. Warna umpan balik, success, warning, danger, dan info, dibangun pada lightness dan chroma yang sama lintas hue, misalnya semuanya pada L 58% dan chroma 0,18, sehingga terasa berada pada tangga yang sama.

## Disiplin 60-30-10, ditafsirkan ulang

| Porsi | Isinya |
|---|---|
| 60% | Netral: permukaan dan teks. Hangat atau dingin, tetapi satu keluarga. Dua sampai empat permukaan ditambah tiga langkah teks |
| 30% | Struktur: border, hairline, dan divider. Netral yang di-tint, bukan warna |
| 10% | Satu aksen jenuh dengan pekerjaan: call to action primer, tautan, dan state aktif. Jika ada aksen kedua, ia punya pekerjaan berbeda dan muncul di bawah 2% cakupan |

Aturan satu aksen: aksen adalah call to action primer, tautan, state aktif, dan satu seri data. Segala yang lain adalah netral atau semantic. Teks gelap di atas aksen terang sering kali pilihan yang benar. Teks putih membutuhkan aksen yang cukup gelap untuk lulus, sekitar rasio 4,5:1, dan harus diperiksa, bukan diasumsikan.

## Disiplin kontras

1. Jangan pernah menebak. Hitung setiap pasangan foreground dan background dengan fungsi kontras sebelum dikirim. Abu yang tampak terbaca di monitor terang penuh dapat gagal total di layar lebih redup atau bagi pengguna dengan penglihatan rendah.
2. Tulis setiap warna foreground bersama latar spesifik tempat ia akan duduk. Jika biru merek lulus di atas putih tetapi gagal di atas kartu abu terang, itu dua biru untuk dua konteks.
3. Uji setiap stop terhadap putih dan terhadap dekat hitam, kira-kira `#0a0a0a`. Tandai stop mana yang lulus 4,5:1 untuk teks normal, 3:1 untuk teks besar dan komponen UI, dan 7:1 untuk AAA. Catat stop yang lulus dalam definisi tokennya sendiri.
4. Desaturasi latar, bukan teks. Tampilan premium yang didesaturasi bukan alasan untuk kontras rendah.
5. Periksa opasitas dan alpha. `rgba(15, 23, 42, 0.6)` tampak disengaja di Figma dan ukurannya jauh lebih rendah di atas kartu putih. Latar yang diwarisi adalah jebakan yang sama: teks muted yang lulus di atas putih gagal di atas section yang di-tint.
6. Periksa teks di atas gambar dan gradien pada piksel terburuk, bukan rata-rata. Gunakan scrim atau panel solid untuk menjamin lantai.
7. Periksa warna state: hover, fokus, dinonaktifkan, terpilih, dan error. State bawaan lulus, warna state jarang lulus. Indikator fokus membutuhkan 3:1 terhadap warna di sekitarnya dan minimal 2px.

## Arah untuk LBC, tanpa mengunci palet final

Palet harus berasal dari pekerjaan, bukan dari default. Wilayah kandidat untuk dievaluasi: netral kertas hangat yang di-tint dalam satu arah hue, near-black seperti tinta, dan satu aksen yang milik cetak dan industri, seperti oranye keselamatan atau teal pekat. Setiap kandidat harus lulus aturan konstruksi di atas, dan aksen harus bertahan sebagai cetak satu warna dan sebagai teks di atas kertas. Jangan mulai dari default Tailwind. Pilih satu hex dasar, ubah ke OKLCH, hasilkan ramp-nya, tetapkan langkah teks aman lebih dulu, lalu bangun lapisan semantic dan audit tiga halaman nyata.

## Daftar periksa

- [ ] Ramp dibangun dalam OKLCH, hue terkunci, puncak chroma, ekstrem dijepit
- [ ] 11 stop: 50 sampai 950, peran ditetapkan
- [ ] Tiga tingkat: primitive tidak pernah dipakai di komponen, semantic dipetakan ulang untuk mode gelap
- [ ] 60% netral, 30% struktur, 10% satu aksen dengan pekerjaan
- [ ] Langkah teks aman merek dipilih, tidak pernah warna merek mentah sebagai teks
- [ ] Setiap pasangan semantic diverifikasi terhadap permukaannya sendiri, termasuk state hover, fokus, dinonaktifkan, dan error
- [ ] Warna umpan balik pada lightness dan chroma yang sama lintas hue
- [ ] Stop yang lulus didokumentasikan dalam definisi token

## Sumber

- Zudo CSS Wisdom, "Color Palette Strategy", https://zudo-css-wisdom.takazudomodular.com/docs/color/color-palette-strategy/
- Carmen Ansio, "oklch in CSS: Perceptual Color Scales and color-mix()", https://www.carmenansio.com/articles/oklch-and-the-modern-color-stack/
- Madebymustafa, "design-taste/skills/taste-color/SKILL.md", https://github.com/madebymustafa/design-taste/blob/main/skills/taste-color/SKILL.md
- UI/UX Atlas, "Palette Construction and Tonal Scales", https://www.uiuxatlas.com/lessons/color/palette-construction-and-tonal-scales/
- Levntools, "How to Build a Color Palette: Design System Step-by-Step Guide", https://levntools.com/guides/build-color-palette-guide
- ColorArchive, "OKLCH Color in Design: Why Perceptual Color Space Changes How You Build Palettes", https://colorarchive.org/guides/oklch-perceptual-color-design-guide/
- Generator Collection, "Building a Design System Palette from Scratch", https://www.generatorcollection.com/en/articles/design-system-palette-from-scratch
- Accessibility Build, "OKLCH + APCA Color Systems for Accessible Design Systems", https://accessibility.build/guides/oklch-apca-color-systems
- CapyToolkit, "Building Accessible, Contrast-Safe Color Systems in CSS Using OKLCH and WCAG", https://capytoolkit.com/blog/guides/building-accessible-contrast-safe-color-systems-css-oklch-wcag/

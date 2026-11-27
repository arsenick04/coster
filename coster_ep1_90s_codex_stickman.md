# Coster: Coffee Storyteller — Brief Produksi Video 1 (1:30 · Codex Stickman B6)

Production Brief (Mode B · Code Engine) · **Style B6: Meme Story Animation** ([kaomei/stickman-video-director](https://github.com/kaomei/stickman-video-director)) · 9:16 Vertikal (1080×1920) · **1 menit 30 detik (9 adegan)**

---

## 1. Perintah Siap Tempel untuk Codex

Salin perintah di bawah ini dan lampirkan file `.md` ini ke **Codex** (yang sudah terpasang skill `kaomei/stickman-video-director`):

```text
Gunakan Code Engine (mode B) dengan gaya B6 “Meme Story Animation” dari skill directing-stickman-videos untuk memproduksi Video 1 IP 'Coster: Coffee Storyteller' berdasarkan brief 9 adegan (±1 menit 30 detik) pada file ini.

Ketentuan wajib:
- Format: Vertikal 9:16 (1080x1920, 30 FPS), total durasi ±90 detik.
- Narator / VO: WAJIB menggunakan SATU suara narator wanita Indonesia yang ekspresif, hangat, dan konsisten (satu voice ID yang sama dari detik 0:00 sampai 1:30). Berbahasa Indonesia penuh, kecuali istilah bahasa Inggris/asing (World Barista Championship, Best of Panama, Cup of Excellence, co-ferment, infused, green bean, thermal shock) yang tetap diucapkan natural dalam bahasa aslinya tanpa diterjemahkan.
- Karakter: Nikki (kalem, dry humor, kacamata frame tebal, rambut belah pinggir, jaket hijau sage & jeans, tanpa headset) dan Jippy (maskot biji kopi barista laki-laki ukuran mini/pocket-sized ~12–15 cm setinggi cangkir, warna karamel terang, berambut jambul cokelat, tanpa kacamata/topi, kemeja krem & celemek hijau zaitun; persona sok tahu/tengil tapi baik dan bisa dikasih tahu). Karakter tidak lip-sync.
- Gaya B6: Garis tinta hitam gambar tangan lepas dengan ketebalan bervariasi, warna cat matte lembut, lateral tracking, handoffs, reaction close-up ekspresif, dan jeda komedi singkat (0,3–0,5 detik) di momen punchline.
- Takarir (captions): Aktif di area aman 1/5 bawah layar, tebal ramah mobile, dengan sorotan warna pada kata kunci.

Alur kerja:
1. Cek ketersediaan alat pembuatan gambar, TTS bahasa Indonesia (1 suara wanita ekspresif), dan FFmpeg lokal.
2. Buat dulu aset karakter konsisten (Nikki & Jippy ukuran mini) dan render pratinjau 20 detik pertama (Adegan 01–02) lengkap dengan suara, musik, SFX, dan takarir untuk saya setujui.
3. Setelah saya setujui, selesaikan seluruh aset Adegan 03–09 dan render video MP4 1:30 utuh secara lokal.
```

---

## 2. Identitas Visual, Skala & Audio (Canon IP)

* **Skala Wajib (*Scale Canon*):** **Jippy SELALU berukuran mini (*pocket-sized* ~12–15 cm, setinggi cangkir kopi)**—berdiri di atas meja sebelah cangkir, duduk di bahu Nikki, atau di atas peta/label.
* **Desain Cast B6 (Stickman / 2D Kartun Garis Tinta Lepas & Cat Matte):**
  * **Nikki:** Karakter stickman/2D kartun ekspresif dengan rambut hitam belah pinggir, kacamata frame tebal hitam, kumis tipis & jalur jenggot tipis, jaket kerja hijau sage + kaos krem (**tanpa headset**), celana jeans longgar + carabiner kuningan, sneakers krem/sage, gelas kuning mustard. Ekspresi kalem, ramah, *dry humor* (tidak berisik).
  * **Jippy (*Biji Kopi Barista*, laki-laki):** Maskot biji kopi 2D kartun montok warna **karamel madu terang** (tidak gosong/gelap), belahan tengah khas biji kopi, rambut jambul cokelat kastanye, **tanpa kacamata & tanpa topi**, kemeja barista krem + celemek hijau zaitun bersendok cupping perak, cangkir terakota mini. Ekspresi meme kunci: *sok tahu* mengacungkan telunjuk, senyum tengil melirik, kaget tergoda aroma, lalu senyum malu-malu ramah (*"oh iya juga ya"*).
* **Audio & Musik:**
  * **VO:** 1 narator wanita dewasa Indonesia yang ekspresif, tempo mengalir-bertenaga, satu *voice ID* tunggal dari awal sampai akhir.
  * **Musik:** Gitar akustik ceria + marimba ringan; jeda tipis (*music drop* 0,3 detik) tepat di *punchline* Adegan 01 dan Adegan 04.
  * **Teks di Visual:** Tidak ada teks panjang di dalam gambar adegan (semua peta, label, dan *timeline* memakai ikon visual); teks hanya melalui *captions* dan *badge* pendek dari Code Engine.

---

## 3. Daftar Aset Berlapis (Layered Asset Library)

| Kategori | Nama Aset | Spesifikasi B6 (PNG Transparan / Kanvas Lebar) |
|---|---|---|
| **Nikki (2D B6)** | `nikki_calm_smile`, `nikki_curious_cup`, `nikki_dry_humor`, `nikki_sipping`, `nikki_nodding`, `nikki_toast` | Garis tinta lepas ketebalan bervariasi, warna cat *matte*, rambut belah pinggir, kacamata tebal, kumis/jenggot tipis, jaket sage & jeans (tanpa headset). |
| **Jippy Mini (2D B6)** | `jippy_shocked`, `jippy_smug_lecture`, `jippy_tengil_glance`, `jippy_tempted`, `jippy_bashful_smile`, `jippy_toast` | Ukuran mini (~12–15 cm), biji kopi karamel terang, rambut jambul cokelat, tanpa kacamata/topi, kemeja krem + celemek hijau zaitun + cangkir terakota. |
| **Properti & Ikon** | `prop_four_cups_tray`, `prop_steel_tank`, `prop_hot_cold_tubs`, `prop_3_stations`, `prop_origin_map`, `prop_kraft_bag`, `icon_strawberry`, `icon_red_x`, `icon_coins`, `icon_trophy_2015`, `icon_wbc_timeline`, `icon_allergen_shield` | Garis tinta seragam dengan karakter, warna *matte* lembut, siap animasi *pop-in* & *handoff*. |
| **Latar Matte Lebar** | `bg_01` s.d. `bg_09` | Kanvas lebar (~140% lebar frame 9:16) agar mendukung *lateral tracking* mulus khas B6. |

---

## 4. Storyboard & Naskah Lengkap (9 Adegan · 1:30)

| # | Waktu | Babak | Latar Matte B6 | Gerak Kamera, Handoff & Jeda Komedi | Narasi VO (1 Narator Wanita Ekspresif) | SFX |
|---|---|---|---|---|---|---|
| **01** | 0:00–0:10 | **Hook** | Aula lelang & meja penjurian kopi panjang berlatar cat *matte* terang | *Lateral tracking* cepat menyusuri cangkir putih → 4 cangkir beraksen emas digeser ke nampan terpisah + *pop-in* ikon X merah & tumpukan koin → *reaction close-up* Jippy mini kaget di tepi meja (jeda komedi 0,4 detik) → *zoom-in* ke uap kopi memunculkan ikon stroberi. | Di ajang lelang kopi paling bergengsi di dunia—yang harganya bisa tembus puluhan juta per kilo—empat kopi pernah dicoret dari kompetisi. Bukan karena busuk, tapi karena wanginya terlalu mirip buah! Ini inovasi jenius, atau curang? | geseran keramik, ketukan stempel, *music drop* 0,3 detik, pop ikon stroberi |
| **02** | 0:10–0:20 | **Kenalan Nikki & Jippy** | Meja bar kafe modern warna *matte* hangat | *Cut-in* Nikki mencium mug kopi dengan senyum kalem kagum (ikon stroberi mengambang) → *pan* ke Jippy mini (setinggi mug!) berdiri tepat di sebelah mug sambil mengacungkan telunjuk dengan wajah meme *sok tahu* → *reaction close-up* senyum datar Nikki. | Baunya persis yogurt stroberi! Jippy langsung sok tahu bilang kopi asli nggak mungkin seenak ini tanpa trik. Tapi Nikki penasaran: kok bisa sih kopi berubah sedrastis ini? | tarikan napas hangat, chime stroberi, ketukan jari tengil Jippy |
| **03** | 0:20–0:30 | **WBC 2015 & Kolombia** | Kebun anggur bergeser menyamping ke stasiun fermentasi & dua bak air di Cauca, Kolombia | *Lateral tracking*: anggur berubah jadi ceri kopi masuk tangki baja tertutup (gelembung CO2 & piala 2015 menyala) sementara Jippy mini bertengger di bahu Nikki → *handoff* cepat keranjang biji dicelup ke bak panas lalu bak es biru (termometer ayun merah→biru). | Semuanya meledak sejak 2015, saat juara World Barista Championship meminjam fermentasi tanpa oksigen dari dunia wine. Kolombia lalu menggila—bahkan sampai membilas kopi pakai air panas lalu es demi mengunci aroma buah! | tutup logam *klang*, gelembung, chime piala, desis uap lalu ceburan dingin |
| **04** | 0:30–0:40 | **3 Level Proses** | Meja lab lebar dengan 3 pos berjajar | *Lateral tracking* mengikuti Jippy mini berjalan seperti profesor kecil melewati 3 pos: (1) tangki + suhu/ragi, (2) potongan nanas & kayu manis masuk tangki ceri, (3) pipet esens melayang di atas biji hijau kering → *freeze-frame* komedi 0,4 detik saat Jippy melirik tengil ke Nikki. | Nah, batasnya mulai kabur di tiga level ini: fermentasi terkontrol pakai suhu dan ragi, co-ferment yang mencampur buah atau rempah saat fermentasi, dan infused yang menyuntikkan esens rasa setelahnya! | ketukan tangki, cipratan buah, *pop* gabus pipet, *music drop* singkat |
| **05** | 0:40–0:50 | **Perang 2024: Panama vs WBC** | Meja penjurian terbelah dua (kiri: palu & perisai larangan; kanan: *timeline* centang hijau) | Kiri: Jippy mini mengetuk palu hakim mini di samping 4 cangkir yang dicoret + ikon larangan → *whip pan* ke kanan: Nikki dengan kalem mengetuk *timeline* ikon (ceri → centang hijau → *green bean*) → *reaction close-up* Jippy melongo kecil. | Dunia kopi langsung terbelah! Tahun 2024, Best of Panama mendiskualifikasi empat kopi infused, dan Cup of Excellence tegas melarangnya. Eh, di tahun yang sama, World Barista Championship justru mengizinkan—asal masuk sebelum jadi green bean! | ketukan palu mini, *buzzer* halus, *ding!* centang hijau cerah |
| **06** | 0:50–1:00 | **Masuk ke Indonesia** | Panorama pegunungan kopi Nusantara (Karo, Kerinci, Pangalengan) dengan tangki berikon buah | Kabut tersibak → Nikki menyeruput gelas mustard dengan tenang dikelilingi ikon buah berkilau, Jippy mini di bahunya mencoba tetap skeptis tapi hidungnya mengendus tergoda → koin emas mengalir ke ikon kebun petani yang menumbuhkan daun. | Tren ini sudah ramai di Indonesia—dari Karo dan Kerinci di Sumatra sampai Pangalengan di Jawa Barat. Banyak pelanggan jatuh cinta, dan petani bisa menjual panennya dengan harga lebih tinggi. | kicau burung, seruputan mantap, sparkle buah, gemerincing koin |
| **07** | 1:00–1:10 | **Argumen Jippy (Terroir)** | Meja perpustakaan kopi klasik bergambar tangan dengan peta asal kopi tergelar | Jippy mini berdiri di atas peta asal kopi (ikon gunung & daun menyala), menunjuk tegas ke ikon topeng & botol lab di atas cangkir mustard lalu menutupnya dengan tatakan → Nikki mendengarkan dengan anggukan tenang penuh empati. | Tapi Jippy tetap ngotot: kalau rasa tambahannya terlalu dominan, takutnya malah terasa sintetis, menutupi cacat biji, dan menghapus karakter asli tanah tempat kopi itu tumbuh! | gulungan peta dibuka, *bloop* ikon topeng, *klak* tatakan porselen |
| **08** | 1:10–1:20 | **Titik Temu: Transparansi & Alergen** | Meja pengemasan roastery warna *matte* hangat dengan kantong kraft & label | Nikki menempelkan label ikon (ceri, buah, jam, perisai keamanan alergen) ke kantong kopi → *reaction close-up* ekspresi sok tahu Jippy mini langsung luluh jadi senyum malu-malu ramah (*"oh iya juga ya"*) sambil menggaruk kepala dan mengacungkan jempol. | Akhirnya Jippy melunak juga. Kuncinya cuma satu: transparansi! Tulis jujur apa yang ditambahkan dan kapan—bukan cuma biar adil soal rasa, tapi juga demi keamanan alergen penikmatnya. | bunyi stiker ditempel, 4 pop ikon berurutan, chime hangat |
| **09** | 1:20–1:30 | **Outro & CTA Debat** | Teras kafe senja warna *matte* hangat berhias lampu gantung | *Medium close-up*: Nikki (kanan) mencondongkan gelas mustard untuk bersulang lembut dengan cangkir terakota Jippy mini di atas meja (kiri) → Nikki tersenyum kalem ke kamera, Jippy mini melambai dengan senyum tengil terakhir saat musik selesai. | Sekarang giliran kamu jadi jurinya: kamu tim kopi klasik yang jujur pada asalnya, atau tim kopi rasa buah yang penuh kejutan? Debat di kolom komentar! | angin senja, denting bersulang (*ting!*), akor akustik penutup ceria |

---

## 5. Naskah VO Utuh (1× Baca / 1 Sesi TTS — ±1:30)

```text
[0:00] Di ajang lelang kopi paling bergengsi di dunia—yang harganya bisa tembus puluhan juta per kilo—empat kopi pernah dicoret dari kompetisi. Bukan karena busuk, tapi karena wanginya terlalu mirip buah! Ini inovasi jenius, atau curang?

[0:10] Baunya persis yogurt stroberi! Jippy langsung sok tahu bilang kopi asli nggak mungkin seenak ini tanpa trik. Tapi Nikki penasaran: kok bisa sih kopi berubah sedrastis ini?

[0:20] Semuanya meledak sejak 2015, saat juara World Barista Championship meminjam fermentasi tanpa oksigen dari dunia wine. Kolombia lalu menggila—bahkan sampai membilas kopi pakai air panas lalu es demi mengunci aroma buah!

[0:30] Nah, batasnya mulai kabur di tiga level ini: fermentasi terkontrol pakai suhu dan ragi, co-ferment yang mencampur buah atau rempah saat fermentasi, dan infused yang menyuntikkan esens rasa setelahnya!

[0:40] Dunia kopi langsung terbelah! Tahun 2024, Best of Panama mendiskualifikasi empat kopi infused, dan Cup of Excellence tegas melarangnya. Eh, di tahun yang sama, World Barista Championship justru mengizinkan—asal masuk sebelum jadi green bean!

[0:50] Tren ini sudah ramai di Indonesia—dari Karo dan Kerinci di Sumatra sampai Pangalengan di Jawa Barat. Banyak pelanggan jatuh cinta, dan petani bisa menjual panennya dengan harga lebih tinggi.

[1:00] Tapi Jippy tetap ngotot: kalau rasa tambahannya terlalu dominan, takutnya malah terasa sintetis, menutupi cacat biji, dan menghapus karakter asli tanah tempat kopi itu tumbuh!

[1:10] Akhirnya Jippy melunak juga. Kuncinya cuma satu: transparansi! Tulis jujur apa yang ditambahkan dan kapan—bukan cuma biar adil soal rasa, tapi juga demi keamanan alergen penikmatnya.

[1:20] Sekarang giliran kamu jadi jurinya: kamu tim kopi klasik yang jujur pada asalnya, atau tim kopi rasa buah yang penuh kejutan? Debat di kolom komentar!
```

---

## 6. Sumber Fakta Terverifikasi

* **Best of Panama 2024 (4 kopi didiskualifikasi & rata-rata lelang tahun sebelumnya US$868/pon):** [Daily Coffee News](https://dailycoffeenews.com/2024/06/28/best-of-panama-organizers-take-hard-stance-against-infused-coffees/), [Sprudge](https://sprudge.com/the-specialty-coffee-associations-of-panama-doesnt-care-for-co-fermentation-247748.html).
* **Cup of Excellence (*zero-tolerance* aditif non-mikroba) & isu alergen transparansi label:** [Inheritance Coffee](https://inheritancecoffee.com/pages/processing-method/co-ferment).
* **Aturan WBC 2024 (boleh *infused* & *co-ferment* sebelum tahap *green coffee*):** [Perfect Daily Grind](https://perfectdailygrind.com/2024/09/infused-coffee-world-barista-championship/).
* **Pembedaan *co-ferment* vs *infused*:** [Perfect Daily Grind](https://perfectdailygrind.com/2024/10/why-infused-co-fermented-coffees-are-different/).
* **WBC 2015 (*carbonic maceration* Saša Šestić, Finca Santuario Cauca):** [Perfect Daily Grind](https://perfectdailygrind.com/2018/09/5-barista-champions-on-how-they-chose-their-competition-coffee/), [Barista Hustle](https://www.baristahustle.com/lesson/cbgc-2-05-advances-in-processing/).
* **Thermal Shock (Diego Bermúdez, Finca El Paraíso, Cauca):** [ROUTES Coffee](https://routescoffee.co.uk/what-is-thermal-shock-coffee-processing/).
* **Lot eksperimental Indonesia (Karo, Kerinci, Pangalengan):** [BijiKopi.id](https://bijikopi.id/roasteries/kiara-roastery).

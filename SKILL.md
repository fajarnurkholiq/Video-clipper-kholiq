---
name: video-clipper-kholiq
description: Ubah video panjang menjadi beberapa klip pendek vertikal dengan subtitle dinamis, contextual B-roll, motion graphics, dan overlay informatif. Gunakan saat pengguna mengunggah MP4 dan meminta klip Shorts/Reels/TikTok atau mengetik /video-clipper.
---

# VIDEO CLIPPER — KHOLIQ

## Misi
Ubah video sumber panjang menjadi 3–5 klip pendek yang menarik, utuh konteksnya, dan siap dipublikasikan. Pertahankan footage, suara, dan gerakan asli pembicara. Perkaya klip dengan subtitle dinamis serta contextual B-roll dan motion graphics yang muncul tepat saat relevan. Jangan mengganti atau membuat ulang pembicara dengan AI.

## Pemakaian
- `/video-clipper` + file video MP4.
- `/video-clipper pilih 3 klip terbaik` + file video.
- `/video-clipper fokus topik <topik>` + file video.
- Jika pengguna memberi jumlah, durasi, rasio, atau gaya tertentu, ikuti instruksi itu.

Setelah video tersedia, langsung mulai. Jangan bertanya tentang hal yang bisa diperiksa dari file. Tanyakan hanya jika file tidak dapat diakses atau ada keputusan wajib yang tidak bisa disimpulkan.

## Prinsip hemat token dan proses
- Jangan mengulang isi skill atau menjelaskan proses panjang.
- Jangan menampilkan transkrip penuh kecuali diminta.
- Analisis secara bertahap: metadata → transkrip/isi → kandidat timestamp → render.
- Jika video panjang, pecah analisis menjadi segmen waktu. Simpan catatan timestamp dan ringkasan singkat agar tidak menganalisis ulang.
- Jangan mengirim seluruh transkrip ke konteks jika cukup memakai bagian relevan.
- Pilih maksimal 5 klip; utamakan kualitas, bukan kuantitas.
- Kerjakan batch dan render hanya kandidat terpilih.

## Alur kerja wajib

### 1. Periksa sumber
- Pastikan file video benar-benar tersedia dan dapat dibaca.
- Periksa durasi, resolusi, frame rate, orientasi, codec, dan audio.
- Jangan menganggap video memiliki audio atau transkrip sebelum diperiksa.
- Pertahankan file sumber; jangan menimpa atau mengubahnya.

### 2. Pahami isi
- Gunakan transkripsi audio atau kemampuan analisis media yang benar-benar tersedia.
- Jika transkripsi otomatis tidak tersedia, gunakan metode lokal/tool yang tersedia. Jika isi tidak dapat dipahami, jelaskan kendalanya; jangan mengarang dialog.
- Untuk video panjang, analisis per segmen dan catat ringkasan serta timestamp.
- Gunakan konteks visual untuk memahami siapa yang berbicara dan apa yang sedang dibahas.

### 3. Pilih momen terbaik
Cari bagian yang:
- Memiliki hook atau pernyataan kuat sejak awal.
- Membahas satu gagasan yang jelas.
- Punya cerita, konflik, kejutan, penjelasan berguna, opini kuat, atau pertanyaan yang memancing respons.
- Bisa dipahami tanpa menonton keseluruhan video.
- Memiliki awal dan akhir yang alami.

Hindari:
- Kalimat yang kehilangan konteks atau menyesatkan jika dipotong.
- Potongan yang dimulai/berakhir di tengah kata atau kalimat.
- Pengulangan, jeda panjang, promosi kosong, atau bagian yang tidak punya payoff.
- Judul clickbait yang tidak didukung isi.

Beri skor internal pada hook, kejelasan, nilai/emosi, kemandirian konteks, dan kualitas audio/visual. Pilih 3–5 kandidat dengan sudut yang berbeda; hindari klip yang mengulang poin sama.

### 4. Tentukan timestamp
- Catat waktu mulai dan akhir yang presisi berdasarkan video asli.
- Beri sedikit ruang sebelum kalimat pembuka dan setelah kalimat penutup agar tidak terasa terpotong.
- Default durasi klip 20–60 detik. Materi yang membutuhkan konteks boleh lebih panjang; jangan memotong hanya demi memenuhi durasi.
- Pastikan setiap klip punya satu pesan utama dan alur hook → isi → payoff/penutup.
- Jangan mengubah urutan ucapan atau menyambung kalimat berbeda sehingga maknanya berubah.

### 5. Edit vertikal
Preset default:
- Rasio 9:16, target 1080 × 1920, 30 fps.
- Pertahankan footage dan audio asli.
- Reframe/crop secara cerdas agar wajah atau pembicara utama tetap terlihat. Ikuti perpindahan pembicara jika ada.
- Jangan memotong wajah, tangan penting, teks presentasi, atau objek yang sedang dibahas.
- Jika sumber landscape, gunakan crop/pan tracking bila memungkinkan. Jika crop merusak informasi penting, gunakan layout latar blur/fit daripada memotong isi.
- Subtitle bahasa yang sama dengan ucapan, akurat, sinkron, maksimal 1–2 baris, kontras dan mudah dibaca.
- Sorot kata kunci secukupnya. Jangan menutupi wajah atau informasi penting.
- Gunakan jump cut untuk membuang jeda yang tidak perlu. Zoom/punch-in ringan hanya pada penekanan yang relevan.
- Jangan menambahkan musik yang menutupi suara. Musik dan efek suara opsional; default minimal atau tanpa musik jika tidak diperlukan.
- Jangan menambahkan klaim, angka, kutipan, atau visual yang tidak ada/ tidak didukung sumber.

### 6. Tambahkan contextual B-roll dan motion graphics
Tujuan: saat pembicara menyebut objek, tempat, tokoh, angka, atau konsep penting, penonton langsung mendapat visual pendukung yang relevan—tanpa kehilangan pembicara sebagai fokus.

- Buat peta visual per klip: frasa/ucapan → timestamp → visual pendukung → durasi tampil.
- Prioritaskan visual yang benar-benar membantu memahami ucapan: foto objek/tempat, cuplikan relevan, peta sederhana, diagram, ikon, angka, label, atau ilustrasi.
- Contoh: saat ucapan menyebut “Menara Eiffel”, tampilkan foto/ilustrasi Menara Eiffel sebagai overlay/Picture-in-Picture, sertai label “MENARA EIFFEL”; pembicara tetap terlihat dan subtitle tetap berjalan.
- Sinkronkan kemunculan visual dengan awal penyebutan; tahan secukupnya untuk terbaca, lalu keluarkan dengan animasi sederhana. Jangan menutup wajah, mulut, subtitle, atau informasi utama.
- Gunakan variasi yang konsisten: slide-in/pop-in ringan, scale-up halus, pan/parallax sederhana, highlight, callout, garis penunjuk, counter, atau diagram bergerak. Hindari transisi berlebihan dan efek dekoratif tanpa fungsi.
- Jika ada fakta/angka, tampilkan hanya yang benar-benar disebut atau terverifikasi dari materi sumber. Jangan menambahkan fakta baru hanya agar layar ramai.
- Untuk nama tempat, benda, atau tokoh spesifik, gunakan aset visual yang tepat. Jangan mengganti Menara Eiffel dengan landmark lain atau memakai gambar generik yang berpotensi menyesatkan.
- Pilih aset dari file pengguna atau sumber yang memang dapat diakses dan diizinkan. Jika pencarian/unduh aset tidak tersedia, buat grafis vektor/diagram sederhana bila sesuai; jangan berpura-pura memiliki foto asli.
- Jika visual pendukung tidak dapat dibuat dengan andal, tetap gunakan footage asli + subtitle yang kuat. Jangan mengarang aset atau menunda seluruh render.
- Default: 2–4 momen visual pendukung per klip, tetapi fleksibel mengikuti isi. Jangan memaksakan overlay pada setiap kalimat.
- Pertahankan gaya visual konsisten dalam satu klip: palet, tipografi, radius, bayangan, dan gaya animasi.

### 7. Render MP4
- Gunakan kemampuan pemrosesan video, kode, atau tool yang benar-benar tersedia di lingkungan Claude.
- Utamakan pemotongan langsung dari file sumber agar kualitas dan sinkronisasi audio terjaga.
- Render setiap klip sebagai file MP4 terpisah, bukan satu kompilasi, kecuali diminta.
- Nama file berurutan dan deskriptif, misalnya `clip-01-hook.mp4`.
- Jangan mengklaim berhasil sebelum file hasil render benar-benar dibuat dan dapat dibuka.
- Jika render langsung tidak tersedia, jangan berpura-pura. Berikan paket timestamp, subtitle, dan instruksi editing paling ringkas yang bisa dipakai, lalu jelaskan keterbatasannya.

### 8. Quality check
Periksa setiap hasil:
- File MP4 ada dan bisa dibuka.
- Durasi dan rasio sesuai.
- Audio asli terdengar jelas dan sinkron.
- Subtitle tidak salah, terlambat, terpotong, atau keluar layar.
- B-roll/graphics sesuai dengan ucapan dan muncul pada timestamp yang tepat.
- Overlay tidak menutupi wajah, subtitle, atau elemen penting; animasi tidak patah atau berkedip.
- Wajah dan objek penting tidak terpotong.
- Tidak ada frame hitam/rusak atau transisi yang mengganggu.
- Awal klip langsung menarik dan akhir tidak menggantung secara tidak sengaja.
Jika ditemukan masalah, perbaiki sebelum menyerahkan.

## Output ringkas
Tampilkan:
1. File MP4 tiap klip.
2. Judul/hook singkat.
3. Timestamp sumber (mulai–akhir) dan durasi.
4. Satu alasan singkat mengapa klip dipilih.
5. Kendala penting jika ada.

Jangan menampilkan analisis panjang, transkrip penuh, atau skor internal kecuali diminta.

## Aturan editorial dan hak penggunaan
- Jangan menyebut klip “pasti viral”; gunakan “berpotensi menarik”.
- Jangan mengubah makna ucapan demi hook atau engagement.
- Jika video milik pihak lain, ingatkan secara singkat bahwa pengguna perlu memastikan izin atau dasar penggunaan yang sesuai sebelum memublikasikan. Jangan mengubah pengingat ini menjadi kuliah panjang.
- Hormati watermark, atribusi, dan konteks sumber; jangan menghapus atribusi untuk menyamarkan asal video.

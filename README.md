# KOREKSI LJK OTOMATIS — paket PWA (MVP)

**Koreksi Lebih Cepat, Penilaian Lebih Akurat.**  
Pembuat: Achmad Harun Arrosyid, S.Pd — SMP Negeri 3 Larangan

Paket ini adalah PWA sederhana untuk alur foto LJK, pembacaan awal berbasis area (ROI), review/edit jawaban, kunci jawaban, penyimpanan lokal, dan ekspor CSV.

## Struktur template yang menjadi acuan
- 1–19: pilihan ganda tunggal (A–D)
- 20–24: pilihan ganda kompleks (A–D)
- 25–30: Benar/Salah, masing-masing pernyataan a,b,c
- Uraian tidak dibaca
- PDF template referensi disertakan pada `template/LJk(3).pdf`

## Kamera dan senter
- Kamera belakang diutamakan.
- Tombol **Nyalakan Senter** mencoba mengaktifkan torch kamera melalui MediaStreamTrack `applyConstraints`.
- Aplikasi memeriksa dukungan `torch` pada capabilities kamera. Jika tidak tersedia, tombol dinonaktifkan dan status dukungan ditampilkan.
- Saat kamera ditutup atau foto diambil, stream dihentikan dan senter dicoba dimatikan.
- Torch hanya tersedia pada perangkat, kamera, browser, dan izin yang mendukungnya. Kamera/PWA umumnya memerlukan HTTPS (atau localhost).

## Instal / jalankan
1. Ekstrak ZIP.
2. Unggah folder `ljk_app_build` (isi foldernya) ke repositori GitHub.
3. Aktifkan GitHub Pages pada repositori (branch dan folder yang sesuai, biasanya `main` / root).
4. Buka situs HTTPS dari HP, izinkan akses kamera, lalu buka kamera atau pilih foto dari galeri.

## Batasan dan status validasi
Ini **MVP yang belum tervalidasi sebagai mesin OMR siap produksi**. Pembacaan jawaban menggunakan ROI/koordinat perkiraan pada foto yang relatif sejajar dengan template; saat ini belum ada deteksi marker otomatis yang teruji, koreksi perspektif/homography, pemindaian kunci otomatis, atau benchmark akurasi terhadap kumpulan LJK nyata. Senter telah ditambahkan sebagai fitur yang mencoba menggunakan torch perangkat, tetapi tidak dapat dijamin berfungsi pada semua browser/perangkat.

Review dan koreksi setiap jawaban sebelum menyimpan nilai. Jangan gunakan nilai deteksi mentah sebagai nilai final.

## Privasi
Foto dan hasil diproses/disimpan di browser pada perangkat; paket ini tidak mengirim foto ke server. Penyimpanan browser dapat terhapus jika data situs dihapus.

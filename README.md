<div align="center">

# 🇮🇩 Scrap Mechanic — Indonesian Translation Patch

**Patch terjemahan komunitas Scrap Mechanic ke Bahasa Indonesia.**

Mencakup antarmuka, deskripsi item, panduan editor, dan dialog misi.

</div>

## Status versi

- Basis terjemahan sebelumnya ialah Scrap Mechanic **1.0.7** (Patch 1.0.7 Hotfix).
- Sumber bahasa Inggris telah dibandingkan dengan instalasi Steam build `27478613`. Nomor versi game untuk build ini belum diverifikasi secara terpisah.
- `InterfaceTags.txt` telah diperbarui beserta terjemahan Indonesianya. Kompatibilitas patch dengan seluruh fitur versi 1.1 belum diuji di dalam game.

Patch menambahkan pilihan **Indonesian** dan folder bahasa baru. Folder bahasa Inggris tetap tersedia di game.

## 📊 Status penerjemahan

| Cakupan | Jumlah |
|:--|--:|
| File sumber Inggris di `Source/English` | 60 |
| File dalam folder terjemahan | 60 |
| File terjemahan di luar konfigurasi | 58 |
| File konfigurasi | 2 |

Dari 60 file sumber yang dibandingkan dengan instalasi Steam, 59 memiliki teks yang sama dan satu berubah, yaitu `InterfaceTags.txt`. File `languages.json` dari Steam disimpan di luar folder sumber tersebut dan tidak dihitung dalam tabel.

Angka di atas menggambarkan file yang tersedia di repositori. Pemeriksaan di dalam game dan verifikasi kompatibilitas versi 1.1 masih diperlukan.

### Pembaruan InterfaceTags

- Menambahkan 15 entri bahasa Inggris beserta terjemahannya.
- Memperbarui satu entri pengaturan fisika.
- Mempertahankan dua entri pilihan bahasa Indonesia khusus patch.

`CacheSettings.json` dan `Fonts.xml` merupakan file konfigurasi dan tidak dihitung sebagai target penerjemahan.

## 🎯 Prinsip penerjemahan

- Menggunakan Bahasa Indonesia yang alami dan konsisten.
- Mempertahankan ID, key, UUID, placeholder, kode warna, dan struktur file.
- Menyimpan sumber Inggris di `Source/English` dan terjemahan di `Translation/Indonesian`.
- Memeriksa perubahan sebelum menerbitkan pembaruan.

## 📦 Cara memasang patch

1. Buka [Releases](https://github.com/rijalsaiful20-beep/Scrap-Mechanic-ID-Patch/releases) dan periksa versi rilis yang tersedia. Perubahan di branch `main` dapat lebih baru daripada rilis.
2. Tutup Scrap Mechanic dan cadangkan folder `Data/Gui/Language` serta `Survival/Gui/Language` dari instalasi game.
3. Ikuti petunjuk pada rilis yang dipilih untuk mengekstrak dan menggabungkan folder patch ke folder utama game.
4. Jalankan game dan pilih **Indonesian** di menu bahasa.

Jika terjemahan kurang jelas, pilih **English** untuk melihat teks aslinya.

## 🤝 Kontribusi

Koreksi terjemahan, usulan istilah, dan laporan kesalahan dapat disampaikan melalui [Issues](https://github.com/rijalsaiful20-beep/Scrap-Mechanic-ID-Patch/issues).

## ⚠️ Disclaimer

Proyek ini merupakan patch komunitas yang tidak berafiliasi dengan, didukung oleh, atau disponsori oleh Axolot Games. Scrap Mechanic dan aset terkait tetap merupakan hak milik pemegang hak masing-masing.

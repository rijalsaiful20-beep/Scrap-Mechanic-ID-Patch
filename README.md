<div align="center">

# 🇮🇩 Scrap Mechanic — Indonesian Translation Patch

**Proyek penerjemahan Scrap Mechanic ke Bahasa Indonesia.**

Menerjemahkan antarmuka, deskripsi item, panduan editor, dan dialog agar lebih nyaman dimainkan oleh pemain Indonesia.

Patch ini menggunakan slot bahasa **Spanish** untuk menampilkan terjemahan Bahasa Indonesia. Folder bahasa **English** tetap menggunakan teks asli game. Jika ada kalimat terjemahan yang kurang jelas, pilih bahasa **English** di game untuk melihat dan memahami maksud teks sumbernya.

[![Translation Progress](https://img.shields.io/badge/Translation%20Progress-100%25-brightgreen?style=for-the-badge)](https://github.com/rijalsaiful20-beep/Scrap-Mechanic-ID-Patch)
[![Completed Files](https://img.shields.io/badge/Files%20Completed-57%2F57-2ea44f?style=for-the-badge)](https://github.com/rijalsaiful20-beep/Scrap-Mechanic-ID-Patch)
[![Remaining Files](https://img.shields.io/badge/Files%20Remaining-0-brightgreen?style=for-the-badge)](https://github.com/rijalsaiful20-beep/Scrap-Mechanic-ID-Patch)

</div>

---

## 📊 Progress Penerjemahan

| Status | Jumlah |
|:--|--:|
| ✅ Selesai diterjemahkan | **57 file** |
| 🕓 Belum diterjemahkan | **0 file** |
| 📁 Total file yang diterjemahkan | **57 file** |
| 🚫 File konfigurasi (tidak memerlukan terjemahan) | **2 file** |

**Progress keseluruhan: 100%**

`████████████████████` **100%**

> Persentase dihitung berdasarkan jumlah file terjemahan yang sudah selesai, bukan jumlah kata atau baris yang sudah diterjemahkan. File yang masih dikerjakan belum dihitung sebagai selesai.

## 🗂️ Rincian Status File

### ✅ Selesai

| Kategori | File | Status |
|:--|:--|:--:|
| Editor Help | 8 file panduan editor | ✅ |
| Deskripsi & kustomisasi | `CustomizationDescriptions.json` | ✅ |
| Antarmuka | `InterfaceTags.txt` | ✅ |
| Deskripsi item | `InventoryItemDescriptions.json` | ✅ |
| Layar pemuatan | `LoadingScreenTexts.json` | ✅ |
| Catatan / log | `LogEntryDescriptions.json` | ✅ |
| Antarmuka log item | `LogItemInterfaceTags.txt` | ✅ |
| Antarmuka misi | `QuestInterfaceTags.txt` | ✅ |
| Dialog misi | `AxobotBarkDialog.json`, `AxobotDialog.json`, `BosstrainQuestDialog.json`, `BuildWatchtowerQuestDialog.json`, `BuilderQuestDialog.json`, `BuilderQuestTemplateDialog.json`, `ClearMinidungeonQuest.json`, `ClearWarehouseQuest.json`, `DestroyWarehouseQuestDialog.json`, `DrillbotFightDialog.json`, `DrillbotIntroCutsceneDialog.json`, `DrillbotOutsideCutsceneDialog.json`, `EndQuestDialog.json`, `FeedFarmersQuestDialog.json`, `FindExcavationQuestDialog.json`, `FindRecordingQuestDialog.json`, `FirstQuotaDialog.json`, `HubertBarkDialog.json`, `HubertBondBuilding.json`, `HubertPhoneCalls.json`, `LorenzoBarkDialog.json`, `LorenzoBondBuilding.json`, `LorenzoPhoneCalls.json`, `LorenzoRemindersDialog.json`, `MiningHubDialog.json`, `MysteriousCallerDialog.json`, `PhaeBarkDialog.json`, `PhaeBondBuilding.json`, `PhoneCall.json`, `PhoneQuestDialog.json`, `RebuildWatchtowerQuestDialog.json`, `Recording1Dialog.json`, `Recording2Dialog.json`, `Recording3Dialog.json`, `SaveTheWatchtowerQuestDialog.json`, `SavingPhaeDialog.json`, `ScrapyardQuestDialog.json`, `SecondQuotaDialog.json`, `SecondStationDialog.json`, `TraderTrackingQuest.json`, `TrashbotFightDialog.json`, `WarehouseMainframeDialog.json` | ✅ |

### 🕓 Dalam antrean

| Kategori | Jumlah | Status |
|:--|--:|:--:|
| Dialog misi (`Dialog/QuestDialogs/`) | 0 file | ✅ |
| **Total tersisa** | **0 file** | |

### 🚫 Tidak termasuk target terjemahan

| File | Keterangan |
|:--|:--|
| `CacheSettings.json` | Pengaturan cache |
| `Fonts.xml` | Konfigurasi font |

Kedua file tersebut tetap dipertahankan sebagai bagian dari struktur sumber, tetapi tidak dihitung dalam persentase penerjemahan.

---

## 🎯 Prinsip Penerjemahan

- Menggunakan Bahasa Indonesia yang alami, jelas, dan mudah dipahami.
- Menjaga konsistensi istilah di seluruh bagian game.
- Mempertahankan ID, key, UUID, placeholder, kode warna, dan struktur file asli.
- Tidak mengubah file sumber berbahasa Inggris.
- Memeriksa kembali struktur dan hasil perubahan sebelum pembaruan dianggap selesai.

## 🔄 Alur Pengerjaan

1. Membandingkan file sumber berbahasa Inggris dengan file terjemahan.
2. Menerjemahkan dalam beberapa kelompok agar mudah ditinjau.
3. Meminta persetujuan sebelum menerapkan hasil terjemahan.
4. Memperbarui file terjemahan di repository.
5. Memvalidasi hasil dan memperbarui statistik di README.

Statistik dan daftar status pada halaman ini akan diperbarui seiring selesainya kelompok terjemahan berikutnya.

## 🤝 Kontribusi

Saran koreksi, istilah alternatif, dan laporan kesalahan terjemahan sangat terbuka. Tujuan proyek ini adalah menghasilkan terjemahan yang konsisten dan nyaman digunakan oleh komunitas pemain Scrap Mechanic Indonesia.

## ⚠️ Disclaimer

Proyek ini merupakan patch terjemahan komunitas dan tidak berafiliasi dengan, didukung oleh, atau disponsori oleh Axolot Games. Scrap Mechanic dan seluruh aset terkait tetap merupakan hak milik pemegang hak masing-masing.

---

## 📦 Cara Memasang Patch

### 1. Cadangkan folder bahasa Spanish

1. Buka folder instalasi Scrap Mechanic melalui Steam.
2. Masuk ke `Data/Gui/Language`.
3. Salin folder `Spanish`.
4. Tempelkan salinannya di folder yang sama.
5. Ubah nama salinan tersebut menjadi `Spanish-Backup`.

Cadangan ini menyimpan file bahasa Spanish asli sebelum patch dipasang.

### 2. Unduh dan pasang patch

1. Unduh [Scrap-Mechanic-Indonesian-Spanish-Patch.zip](https://github.com/rijalsaiful20-beep/Scrap-Mechanic-ID-Patch/raw/refs/heads/main/Scrap-Mechanic-Indonesian-Spanish-Patch.zip).
2. Ekstrak isi ZIP ke folder utama game. Arsip ini sudah memiliki struktur `Data/Gui/Language/Spanish`.
3. Jika Windows meminta konfirmasi penggabungan atau penggantian file, lanjutkan prosesnya.
4. Jalankan Scrap Mechanic dan pilih bahasa **Spanish** di pengaturan bahasa.
5. Bahasa **English** tetap berisi teks asli game. Jika ada terjemahan yang kurang jelas, pilih **English** untuk memahami maksud teks sumber.

### 3. Mengembalikan bahasa Spanish asli

1. Tutup game.
2. Buka `Data/Gui/Language`.
3. Hapus atau pindahkan folder `Spanish` hasil patch.
4. Ubah nama folder `Spanish-Backup` kembali menjadi `Spanish`.

---

<div align="center">

**Dibuat untuk komunitas Scrap Mechanic Indonesia 🇮🇩**

</div>

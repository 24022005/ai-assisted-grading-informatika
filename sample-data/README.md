# AI-Assisted Automated Essay Grading & Gradebook Pipeline (Informatika SMP)

Alur kerja (*workflow) koreksi otomatis lembar jawaban ujian esai tulisan tangan (*handwritten exam sheets*) dan rekapitulasi nilai rapor mata pelajaran **Informatika (TIK) tingakat SMP** menggunakan pendekatan *Multimodal Vision AI*, rubrik penilaian terstruktur, serta otomatisasi *spreadsheet\* ('openpyxl').

---

## Latar Belakang Masalah

Mengoreksi puluhan lembar jawaban esai tulisan tangan siswa secara manual-mulai dari membaca tulisan tangan, mencocokkan poin jawaban dengan rubrik, menghitung pembobotan nilai (tugas, UTS, UAS), hingga melakukan penyesuaian Kriteria Ketuntasan Minimal (KKM)-memakan waktu cukup lama dan rentan terhadap _human Error_.

proyek ini mendokumentasikan penerapan **AI-Assisted Grading Workflow** untuk mempercepat proses evaluasi akademik dengan tetap menjaga transparansi penilaian dan validasi manusia (_human-in-the-loop_).

---

## Alur Kerja (Workflow)

[foto lembar jawaban siswa] --> [OCR & Transkripsi AI] --> [Penilaian Berbasis Rubrik] --> [Validasi guru & KKM] --> [Generate Excel Otomatis]

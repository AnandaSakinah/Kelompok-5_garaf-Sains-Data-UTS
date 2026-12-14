# Proyek UTS Sains Data - Analisis Graf dengan Neo4j

Repositori ini memuat seluruh dokumentasi, kode pemrosesan data, serta hasil keluaran (output) untuk proyek Ujian Tengah Semester (UTS) mata kuliah Sains Data mengenai pemodelan dan analisis berbasis graf menggunakan Neo4j.

## Anggota Kelompok 5 (Kelas 2023-E)

| No | Nama Lengkap | NIM |
| :---: | :--- | :---: |
| 1 | Ananda Sakinah | 23031554060 |
| 2 | Destia Rika | 23031554052 |
| 3 | Nanik Erawati | 23031554066 |
| 4 | Brilliyanda Annisaatulrohmah | 23031554216 |
| 5 | Angelica Rosa Yuniva | 23031554209 |

## Struktur Repositori

Berikut adalah rincian berkas yang tersedia di dalam repositori ini:

| Jenis Berkas | Keterangan |
| :--- | :--- |
| .ipynb (Jupyter Notebook) | Berisi seluruh tahapan kode pemrograman untuk pengolahan data (data preprocessing), mulai dari pembersihan data sebelum dimasukkan ke dalam basis data graf Neo4j hingga analisis lanjutan terhadap data hasil keluaran Neo4j. |
| .zip (Arsip Output Neo4j) | Berisi kumpulan berkas keluaran (output) yang diekspor langsung dari Neo4j, seperti hasil query Cypher, metrik algoritma graf, maupun visualisasi jaringan. |
| .pdf (Laporan Akhir) | Dokumen laporan lengkap Kelompok 5 yang merangkum latar belakang masalah, metodologi pemodelan graf, hasil analisis, pembahasan, serta kesimpulan proyek. |

## Alur Pengerjaan (Workflow)

1. Pra-pemrosesan Data (Pre-processing): Membersihkan dan menyiapkan data mentah menggunakan Python pada .ipynb agar sesuai dengan struktur node dan relationship.
2. Pemodelan & Analisis di Neo4j: Mengimpor data ke dalam Neo4j dan menjalankan query Cypher / algoritma graf untuk mengekstrak insight (hasil disimpan di dalam berkas .zip).
3. Pasca-pemrosesan (Post-processing): Mengolah dan mengevaluasi kembali data keluaran dari Neo4j menggunakan Python pada .ipynb.
4. Penyusunan Laporan: Mendokumentasikan seluruh tahapan, visualisasi, dan temuan ke dalam laporan akhir (.pdf).

## Teknologi yang Digunakan

* Bahasa Pemrograman: Python
* Environment: Jupyter Notebook / Google Colab
* Graph Database: Neo4j (Cypher Query Language)
* Library Python: pandas, numpy

# MOOC Analisis Sekuen Genomik

**Program Doktor Ilmu Biomedik, Fakultas Kedokteran Universitas Indonesia** · 1 SKS · daring

🌐 **Situs kursus:** https://fikaparamita04.github.io/moocasg.github.io/
▶️ **Mulai dari sini:** [00_Mulai_di_Sini.ipynb](00_Mulai_di_Sini.ipynb)

Repositori ini berisi notebook pendamping MOOC *Analisis Sekuen Genomik*: alur analisis data *next-generation sequencing* (NGS) dari read mentah sampai varian prioritas. Notebook memuat perintah *command line* yang dibahas di video dan modul [WS_Varcal_25](https://github.com/fikaparamita04/WS_Varcal_25). Tugas mandiri peserta dikerjakan di **[Galaxy](https://galaxy-main.usegalaxy.org)**, yang menjalankan perangkat lunak yang sama lewat peramban.

## Alur setiap topik

**pre-test (Google Form) → maksimal 3 video ≤ 15 menit (YouTube) + notebook → tugas mandiri di Galaxy → post-test (Google Form)**

Tautan formulir, data latihan, dan diskusi: [Tautan Kursus](https://fikaparamita04.github.io/moocasg.github.io/tautan.html). Video dikirim ke email peserta terdaftar.

## Isi materi

| Minggu | Topik | Notebook | Narasumber |
|---|---|---|---|
| 1 | Pre-course: orientasi, akun Galaxy, pemilihan proyek | [00_Mulai_di_Sini](00_Mulai_di_Sini.ipynb) | Dr. apt. Rafika Indah Paramita, M.Farm. |
| 1 | 1. Linux dan Galaxy untuk Analisis Genomik | [Topik1_Linux_Galaxy](Topik1_Linux_Galaxy/index.ipynb) | Dr. Linda Erlina, M.Farm |
| 2 | 2. Format Data NGS (FASTA, FASTQ, SAM/BAM/CRAM, VCF/BCF) | [Topik2_Format_Data](Topik2_Format_Data/index.ipynb) | Dr. Linda Erlina, M.Farm |
| 3 | 3. Pengunduhan Data dan Kontrol Kualitas (SRA, FastQC, Trimmomatic) | [Topik3_Unduh_Data_QC](Topik3_Unduh_Data_QC/index.ipynb) | Dr. Linda Erlina, M.Farm |
| 4 | 4. Penjajaran Read ke Genom Rujukan (BWA-MEM, MarkDuplicates, IGV) | [Topik4_Penjajaran](Topik4_Penjajaran/index.ipynb) | Dr. apt. Rafika Indah Paramita, M.Farm. |
| 5 | 5. Pemanggilan Varian (bcftools) | [Topik5_Pemanggilan_Varian](Topik5_Pemanggilan_Varian/index.ipynb) | Dr. apt. Rafika Indah Paramita, M.Farm. |
| 6 | 6. Anotasi, Penyaringan, dan Interpretasi Varian (SnpEff/SnpSift, ClinVar, ACMG/AMP, VarSome, AlphaGenome Atlas) | [Topik6_Anotasi_Interpretasi](Topik6_Anotasi_Interpretasi/index.ipynb) | Dr. apt. Rafika Indah Paramita, M.Farm. |
| 7–8 | Proyek analisis dan laporan | [Proyek_Analisis](Proyek_Analisis.ipynb) | |

Setiap folder topik berisi `index.ipynb` (peta topik), satu notebook per video (`n.1` dan `n.2` kuliah, `n.3` demo), dan tugas mandiri di akhir notebook demo. Data latihan kecil ada di folder [`data/`](data/).

## Proyek

Peserta memilih satu BioProject: PRJNA606794, PRJNA644607, PRJNA801361, PRJNA319560, atau PRJNA416395. Maksimal 10 sampel, ≤ 500 MB per sampel. Tugas Topik 3–6 dikerjakan pada sampel proyek tersebut.

## Struktur repositori

```
├── 00_Mulai_di_Sini.ipynb
├── Topik1_Linux_Galaxy/ … Topik6_Anotasi_Interpretasi/
├── Proyek_Analisis.ipynb
├── data/                                 data latihan Topik 2 dan 6
├── index.qmd, tautan.qmd, _quarto.yml, styles.scss   halaman situs (Quarto)
└── .github/workflows/publish.yml         membangun situs otomatis setiap push
```

Situs dibangun otomatis dengan [Quarto](https://quarto.org) setiap ada perubahan di branch `main`. Cukup sunting notebook atau `index.qmd`, lalu commit.

## Rujukan dan lisensi

- Modul GitHub [WS_Varcal_25](https://github.com/fikaparamita04/WS_Varcal_25)
- [Galaxy Training Network](https://training.galaxyproject.org)
- Sebagian materi diadaptasi dari [WCS Genome Sequence Analysis Standardised Resources](https://wcscourses.github.io/Genome-Sequence-Analysis-Standardised-Resources/) (CC BY 4.0).

# Praktikum Kecerdasan Buatan - Pertemuan 10

## Studi Kasus: Knapsack Problem dengan Algoritma Genetika

Repository ini berisi implementasi **Algoritma Genetika (Genetic Algorithm - GA)** untuk menyelesaikan permasalahan _Knapsack Problem_. Penentuan metode seleksi, crossover, dan mutasi disesuaikan secara khusus berdasarkan **NIM Mahasiswa**.

---

## Identitas Mahasiswa

- **Nama**: Rinaldi Dasa Bahtiar
- **NIM**: H1D024065

---

## Penentuan Metode GA (NIM: H1D024065)

Berdasarkan dua digit terakhir NIM (**65**), berikut adalah rincian metode yang digunakan:

1. **Seleksi (Digit Pertama = 6)**
   - **Metode**: **Roulette Wheel Selection (RWS)**
   - Memilih individu berdasarkan probabilitas yang proporsional dengan nilai fitness-nya.

2. **Crossover (Digit Kedua = 5)**
   - **Metode**: **Uniform Crossover**
   - Mengkombinasikan gen orang tua secara acak menggunakan _mask_ biner (0 atau 1) untuk menentukan gen mana yang diwarisi oleh anak.

3. **Mutasi (Penjumlahan Digit: 6 + 5 = 11 -> Digit Terakhir = 1)**
   - **Metode**: **Inversion Mutation**
   - Membalik urutan sub-string gen di antara dua titik potong acak pada kromosom.

---

## Struktur File Proyek

- **`main.py`**: File utama untuk menjalankan seluruh proses Algoritma Genetika dan menampilkan visualisasi grafik perkembangan nilai fitness.
- **`InisiasiPopulasi.py`**: Berisi fungsi untuk membuat populasi awal berupa kromosom biner secara acak.
- **`EvaluasiFitness.py`**: Berisi fungsi untuk menghitung nilai fitness (total keuntungan barang) dengan penalti jika melebihi kapasitas gudang.
- **`selection.py`**: Implementasi metode seleksi (Roulette Wheel Selection & Tournament Selection).
- **`crossover.py`**: Implementasi metode crossover (One-Point, Two-Point, & Uniform Crossover).
- **`mutation.py`**: Implementasi metode mutasi (Swap, Inversion, & Uniform Mutation).

---

## Cara Menjalankan Program

### 1. Prasyarat (Prerequisites)

Pastikan Anda sudah menginstal pustaka Python yang diperlukan (terutama `matplotlib` untuk menampilkan grafik):

```bash
pip install matplotlib
```

### 2. Eksekusi Program

Jalankan file `main.py` menggunakan terminal:

```bash
python main.py
```

---

## Hasil Analisis Terbaik

Setelah program selesai dijalankan (default 50 generasi, 20 populasi), program akan menghasilkan keuntungan optimal berupa:

```text
========================================
         HASIL TERBAIK GA
========================================
Keuntungan Maksimal : 125
Total Ukuran        : 14 / 15
Barang Terpilih     :
  - Barang2 | Keuntungan: 40 | Ukuran: 4
  - Barang4 | Keuntungan: 50 | Ukuran: 3
  - Barang5 | Keuntungan: 35 | Ukuran: 7
========================================
```

Program juga akan menampilkan visualisasi kurva perkembangan nilai fitness (Terbaik, Terendah, dan Rata-rata) dari generasi ke generasi.

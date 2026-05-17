# TUGAS-1-PBO — Pemrograman Berorientasi Objek (C++)

Latihan pertama untuk mata kuliah **Pemrograman Berorientasi Objek (PBO)**. Repo ini berisi lima program C++ yang mendemonstrasikan konsep dasar OOP — kelas, atribut, konstruktor (default & berparameter), getter/setter, `toString`, overloading method, dan komposisi objek.

Semua identifier (nama kelas dan method) ditulis dalam Bahasa Indonesia (`Lingkaran`, `Titik`, `Tanggal`, `Waktu`, `Rekening`, `dapatkanLuas`, `aturX`, dll.) supaya sesuai dengan modul mata kuliah.

---

## Daftar Isi

1. [Ringkasan Tugas](#ringkasan-tugas)
2. [Struktur Repository](#struktur-repository)
3. [Daftar Program](#daftar-program)
4. [Cara Kompilasi & Menjalankan](#cara-kompilasi--menjalankan)
5. [Konsep OOP yang Didemonstrasikan](#konsep-oop-yang-didemonstrasikan)
6. [Review Kode](#review-kode)
7. [Output Demo (Screenshot)](#output-demo-screenshot)
8. [Lisensi](#lisensi)

---

## Ringkasan Tugas

Setiap file `.cpp` berdiri sendiri dan berisi:

- Satu kelas utama dengan atribut `private`.
- Konstruktor (sebagian dengan overload / nilai default).
- Getter & setter untuk seluruh atribut.
- Method yang mencerminkan perilaku objek (mis. `kredit`, `debet`, `transferKe` untuk `Rekening`).
- `toString()` untuk merepresentasikan state objek sebagai `std::string`.
- `int main()` yang melakukan uji coba sederhana terhadap kelas tersebut.

Tidak ada `Makefile` atau `CMakeLists.txt` — tiap file dapat langsung dikompilasi dengan `g++`.

## Struktur Repository

```
TUGAS-1-PBO/
├── account.cpp           # Kelas Rekening (perbankan sederhana)
├── circle.cpp            # Kelas Lingkaran (geometri)
├── date.cpp              # Kelas Tanggal
├── point.cpp             # Kelas Titik (titik 2D + jarak)
├── time.cpp              # Kelas Waktu (jam:menit:detik + nextSecond)
├── ACCOUNT DEMO.png      # Screenshot output account.cpp
├── CIRLE DEMO.png        # Screenshot output circle.cpp
├── DATE DEMO.png         # Screenshot output date.cpp
├── POINT DEMO.png        # Screenshot output point.cpp
└── TIME DEMO.png         # Screenshot output time.cpp
```

## Daftar Program

### 1. `circle.cpp` — Kelas `Lingkaran`

Demonstrasi paling sederhana: konstruktor **dengan nilai default**, getter, dan satu method `dapatkanLuas()`.

| Atribut       | Tipe     | Akses    |
| ------------- | -------- | -------- |
| `jari_jari`   | `double` | `private` |
| `warna`       | `string` | `private` |

**Method utama:**
- `Lingkaran(double r = 1.0, string c = "merah")` — konstruktor dengan default.
- `double dapatkanJariJari()` / `string dapatkanWarna()` — getter.
- `double dapatkanLuas()` — mengembalikan `π · r²` (dengan konstanta `3.1416`).

### 2. `point.cpp` — Kelas `Titik`

Titik 2 dimensi dengan **method overloading** pada `jarak()`.

| Atribut | Tipe | Akses    |
| ------- | ---- | -------- |
| `x`     | `int` | `private` |
| `y`     | `int` | `private` |

**Method utama:**
- `Titik()` — konstruktor default (`(0, 0)`).
- `Titik(int x, int y)` — konstruktor berparameter.
- Getter/setter `dapatkanX`, `aturX`, `dapatkanY`, `aturY`.
- `int* dapatkanXY()` — mengembalikan pasangan `[x, y]` di heap.
- `void aturXY(int, int)` — set sekaligus.
- `string toString()` — mengembalikan `"(x,y)"`.
- `double jarak(int x, int y)` — jarak ke titik literal.
- `double jarak(Titik lain)` — jarak ke titik lain (overload).
- `double jarak()` — jarak ke origin (overload).

### 3. `date.cpp` — Kelas `Tanggal`

Representasi tanggal sederhana (tanpa validasi).

| Atribut  | Tipe | Akses    |
| -------- | ---- | -------- |
| `tahun`  | `int` | `private` |
| `bulan`  | `int` | `private` |
| `hari`   | `int` | `private` |

**Method utama:**
- `Tanggal(int tahun, int bulan, int hari)`.
- Getter/setter untuk tiap atribut.
- `void aturTanggal(int, int, int)` — set sekaligus.
- `string toString()` — format `bulan/hari/tahun`.

### 4. `time.cpp` — Kelas `Waktu`

Demonstrasi **method chaining** lewat `nextSecond()`.

| Atribut  | Tipe | Akses    |
| -------- | ---- | -------- |
| `jam`    | `int` | `private` |
| `menit`  | `int` | `private` |
| `detik`  | `int` | `private` |

**Method utama:**
- `Waktu()` & `Waktu(int detik, int menit, int jam)` — overload konstruktor.
- Getter/setter untuk tiap atribut.
- `void aturWaktu(int, int, int)`.
- `string toString()` — format `jam:menit:detik`.
- `Waktu nextSecond()` — increment 1 detik dengan rollover `60 → menit++` / `60 → jam++` / `24 → 0`, dan mengembalikan `*this` agar bisa dirantai (`w.nextSecond().nextSecond()`).

### 5. `account.cpp` — Kelas `Rekening`

Studi kasus paling kompleks: simulasi rekening tabungan dengan transfer antar instance.

| Atribut  | Tipe     | Akses    |
| -------- | -------- | -------- |
| `nomor`  | `int`    | `private` |
| `saldo`  | `double` | `private` |

**Method utama:**
- `Rekening(int nomor)` & `Rekening(int nomor, double saldo)` — overload.
- `int dapatkanNomor()` / `double dapatkanSaldo()` — getter.
- `string toString()` — `"Rekening[nomor=...,saldo=Rp...]"` (dengan `setprecision(2)`).
- `void kredit(double jumlah)` — tambah saldo.
- `void debet(double jumlah)` — kurangi saldo, dengan validasi `saldo >= jumlah`.
- `void transferKe(double jumlah, Rekening& lain)` — pindahkan saldo ke rekening lain (memanggil `kredit` pada `lain`). **Komposisi objek**.

## Cara Kompilasi & Menjalankan

Membutuhkan compiler C++ (g++ direkomendasikan, standar C++11 atau lebih baru).

```bash
# Clone repo
git clone https://github.com/zXmill/TUGAS-1-PBO.git
cd TUGAS-1-PBO

# Kompilasi satu per satu
g++ -std=c++11 -o circle  circle.cpp
g++ -std=c++11 -o point   point.cpp
g++ -std=c++11 -o date    date.cpp
g++ -std=c++11 -o time    time.cpp
g++ -std=c++11 -o account account.cpp

# Jalankan
./circle
./point
./date
./time
./account
```

Di Windows (MinGW) cukup ganti `./circle` jadi `circle.exe`.

### One-liner untuk semua file

```bash
for f in *.cpp; do
  out="${f%.cpp}"
  g++ -std=c++11 -Wall -o "$out" "$f" && ./"$out"
  echo "---"
done
```

## Konsep OOP yang Didemonstrasikan

| Konsep                          | File yang relevan                          |
| ------------------------------- | ------------------------------------------ |
| Encapsulation (atribut `private` + getter/setter) | semua file                  |
| Konstruktor default vs. berparameter | `point.cpp`, `time.cpp`, `account.cpp` |
| Konstruktor dengan default value | `circle.cpp`                              |
| Method overloading              | `point.cpp` (`jarak()` tiga versi), `account.cpp` (dua konstruktor) |
| `this` pointer                  | semua file (penggunaan `this->`)           |
| String formatting (`ostringstream`, `setprecision`) | `account.cpp`           |
| Komposisi / interaksi antar objek | `account.cpp` (`transferKe`)             |
| Method chaining (`return *this;`) | `time.cpp` (`nextSecond`)                |
| Dynamic memory (`new int[2]`)   | `point.cpp` (`dapatkanXY`)                 |

## Review Kode

Beberapa catatan untuk perbaikan berikutnya:

1. **Tidak ada `const`-correctness** — semua getter (`dapatkanX`, `dapatkanSaldo`, dll.) seharusnya `const`:
   ```cpp
   int dapatkanX() const { return this->x; }
   ```
   Ini memungkinkan getter dipanggil pada objek `const` dan menyampaikan intent ke compiler.
2. **Konstanta π hard-coded** — `circle.cpp` memakai `3.1416`. Gunakan `M_PI` (dengan `#define _USE_MATH_DEFINES` + `<cmath>`) atau `constexpr double PI = 3.14159265358979323846;`.
3. **Memory leak di `point.cpp`** — `dapatkanXY()` mengalokasikan `new int[2]` tapi tidak ada `delete[]` di caller. Lebih aman mengembalikan `std::pair<int,int>` atau `std::array<int,2>`:
   ```cpp
   std::array<int,2> dapatkanXY() const { return {x, y}; }
   ```
4. **`debet` & `transferKe` mencetak error ke `cout`** — campur antara model dan I/O. Lebih baik mengembalikan `bool` dan biarkan caller yang menampilkan pesan, atau lempar `std::runtime_error`.
5. **`Tanggal::aturTanggal` tanpa validasi** — bulan bisa di-set ke `13`, hari ke `45`. Tambahkan guard sederhana atau gunakan `<chrono>` / `std::tm`.
6. **Order parameter `Waktu(int detik, int menit, int jam)`** — terbalik dari konvensi alami `(jam, menit, detik)`. Saat memanggil `Waktu w(30, 15, 10)` mudah salah mengartikan `30` sebagai jam.
7. **`Waktu::nextSecond()` mengembalikan salinan** — `return *this` tetapi tipe kembalian `Waktu` (by-value). Jika niatnya method chaining, ganti ke `Waktu&` untuk menghindari copy:
   ```cpp
   Waktu& nextSecond() { /* ... */ return *this; }
   ```
8. **Tidak ada destructor / Rule of Three** — kelas yang mengalokasikan memori (`point.cpp` `dapatkanXY`) seharusnya mempertimbangkan kepemilikan, tapi karena alokasi terjadi di getter (bukan member), ini lebih ke isu API.
9. **`using namespace std;` di header-style code** — aman di file `.cpp` mandiri seperti ini, tapi jangan dipakai di header bila kode dipecah ke file `.h`/`.cpp` nanti.
10. **Typo nama file** — `CIRLE DEMO.png` seharusnya `CIRCLE DEMO.png`. Tidak fatal, tapi membuat referensi gambar di README rentan typo.

## Output Demo (Screenshot)

Hasil eksekusi tiap program ada di lima file PNG yang sudah disertakan:

- **`circle.cpp`** → `CIRLE DEMO.png`
- **`point.cpp`** → `POINT DEMO.png`
- **`date.cpp`** → `DATE DEMO.png`
- **`time.cpp`** → `TIME DEMO.png`
- **`account.cpp`** → `ACCOUNT DEMO.png`

Buka file PNG langsung di GitHub untuk melihat output yang diharapkan.

## Lisensi

Repo tidak menyertakan file `LICENSE`. Anggap **All Rights Reserved** sampai lisensi ditambahkan. Diperuntukkan untuk keperluan tugas akademik PBO.

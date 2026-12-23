# Modul 2 — Pemrograman Dasar Lanjutan

Kumpulan contoh dan latihan Python untuk mempelajari **string** (teks) dan cara memanipulasinya. Materi mencakup operasi dasar pada teks, pencarian, pemformatan, serta latihan yang menerima masukan dari pengguna.

## Tujuan pembelajaran

Setelah mempelajari contoh-contoh di folder ini, diharapkan Anda dapat:

- mengenali string dan menyimpan teks dalam variabel;
- mengambil karakter atau bagian teks menggunakan indeks dan slicing;
- menggabungkan, mengulang, memeriksa, menghitung, serta mencari teks;
- mengubah kapitalisasi dan merapikan spasi;
- memecah string menjadi list dan menggabungkannya kembali;
- menyisipkan nilai ke teks menggunakan f-string, `format()`, dan format `%`;
- memakai input, fungsi, validasi sederhana, dan percabangan dalam program kecil.

## Persiapan

Pastikan Python 3 sudah terpasang. Periksa dari terminal:

```text
python --version
```

Jika perintah `python` tidak tersedia di Windows, coba:

```text
py --version
```

Tidak ada paket tambahan yang diperlukan untuk contoh-contoh ini.

## Menjalankan program

Buka terminal di folder ini, lalu jalankan satu file pada satu waktu. Contoh:

```text
python String.py
```

Di Windows, perintah berikut juga dapat digunakan:

```text
py String.py
```

Untuk mencoba latihan:

```text
python Latihan1.py
```

Program latihan yang memakai `input()` akan menunggu Anda mengetik jawaban di terminal. Ganti nama file pada perintah untuk menjalankan contoh lain. Sebagian besar file adalah program mandiri dan tidak perlu dijalankan dalam urutan tertentu.

## Isi folder

### Materi rangkuman

- **`ManipulasiString.py`** — rangkuman konsep string, escape character, operator, slicing, pemeriksaan, pemformatan, dan metode string.

### Contoh string dasar

- **`String.py`** — membuat dan menampilkan string.
- **`StringEscape.py`** — baris baru (`\n`) dan tab (`\t`).
- **`StringIn.py`** — indeks karakter dan operator `in` untuk memeriksa keberadaan teks.
- **`StringLEN.py`** — menghitung panjang teks dengan `len()`.
- **`StringSlicing.py`** — mengambil bagian dari string.
- **`StringCombine.py`** — menggabungkan string dengan `+`.
- **`StringPerkalian.py`** — mengulang string dengan `*`.
- **`StringStartswith.py`** dan **`StringEndswith.py`** — memeriksa awalan dan akhiran.

### Pemformatan teks

- **`StringFormatSpecifiers.py`** — format `%s` dan `%d`.
- **`StringFormat.py`** — pemformatan dengan `.format()`.
- **`StringF-Strings.py`** — pemformatan dengan f-string.

### Metode untuk memproses string

- **`StringSplitJoin.py`** — memecah teks dengan `.split()` dan menyusunnya kembali dengan `.join()`.
- **`StringUpperCase.py`**, **`StringLowerCase.py`**, dan **`StringReverseCase.py`** — mengubah kapitalisasi.
- **`StringStrip.py`** — menghapus spasi di awal dan/atau akhir teks.
- **`StringCount.py`** — menghitung kemunculan teks dengan `.count()`.
- **`StringFind.py`** — mencari posisi teks dengan `.find()`.
- **`StringReplace.py`** — mengganti bagian teks dengan `.replace()`.

### Latihan dan contoh program

- **`Latihan1.py`** — input nama dan alamat, f-string, serta karakter khusus.
- **`Latihan2.py`** — memeriksa huruf awal dan keberadaan kata.
- **`Latihan3.py`** — menghitung karakter yang dimasukkan pengguna.
- **`Latihan4.py`** — memecah kalimat dan menggabungkan kata dengan tanda hubung.
- **`Latihan5.py`** — mencoba perubahan kapitalisasi.
- **`Latihan6.py`** — mengganti kata dalam kalimat.
- **`RegisterApps.py`** — contoh fungsi, input, validasi panjang password, dan percabangan peran.

## Catatan belajar

- Indeks string dimulai dari `0`. Pada slicing `teks[awal:akhir]`, posisi `akhir` tidak ikut diambil.
- Pemeriksaan seperti `in`, `.find()`, `.startswith()`, dan `.endswith()` peka terhadap huruf besar-kecil.
- Metode string menghasilkan nilai string baru; metode tersebut tidak mengubah string asal.
- `input()` menghasilkan string. Jika nantinya perlu angka untuk perhitungan, nilai input perlu dikonversi terlebih dahulu.
- `RegisterApps.py` adalah contoh pembelajaran: program tersebut tidak benar-benar menyimpan password. Jangan gunakan contoh ini untuk mengelola akun sungguhan.
- `Latihan2.py` mengakses karakter pertama menggunakan `teks[0]`; masukan kosong dapat menyebabkan error karena karakter tersebut tidak ada.
- File bernama `String` tanpa ekstensi `.py` adalah file kosong, bukan contoh program Python.

## Saran urutan belajar

1. Mulai dari `String.py`, lalu coba contoh-contoh string dasar.
2. Pelajari metode pemrosesan string dan pemformatan.
3. Baca `ManipulasiString.py` sebagai rangkuman.
4. Kerjakan `Latihan1.py` sampai `Latihan6.py` dan ubah input untuk mengamati hasilnya.
5. Terakhir, telusuri `RegisterApps.py` untuk melihat bagaimana beberapa konsep digabungkan.

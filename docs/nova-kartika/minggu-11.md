## READ
Pastikan seeder penuh sudah dijalankan (migrate:fresh --seed). Lalu tanpa AI, isi tabel ini di docs/performa.md:
Kemudian:
1. Urutkan dari yang terburuk.
2. Untuk halaman terburuk, buka Debugbar tab Queries. Temukan query yang berulang dengan pola sama. Itu N+1 Anda.
3. Salin satu query terlambat, jalankan EXPLAIN di database. Catat kolom type dan rows.

Jawab:
berikut urutan halaman berdasarkan total waktu query debugbar

| Urutan | Halaman                     | Query | Waktu Query | Memori |
|------:|-----------------------------|------:|------------:|-------:|
| 1     | Dashboard dosen             | 13    | 51,43 ms    | 3 MB   |
| 2     | Detail mata kuliah          | 9     | 47,53 ms    | 8 MB   |
| 3     | Daftar pengumpulan (dosen)  | 10    | 28,99 ms    | 4 MB   |
| 4     | Daftar mata kuliah          | 7     | 28,26 ms    | 3 MB   |
| 5     | Daftar tugas mahasiswa      | 6     | 27,27 ms    | 3 MB   |
| 6     | Rekap nilai                 | 10    | 24,95 ms    | 4 MB   |
| 7     | Dashboard mahasiswa         | 7     | 20,49 ms    | 3 MB   |

**Query berulang dan N+1**
dari hasil pengukuran, yang memiliki total waktu query paling lama di antara halaman lain yang berhasil dibuka adalah dashboard dosen. setelah diperiksa query yang paling lama adalah query untuk mengambil data sesi dari tabel sessions, tapi tidak ditemukan pola query yang sama yang dijalankan berulang kali

jadi hasil tsb belum menunjukkan adanya masalah N+1 pada dashboard dosen. pada halaman detail mata kuliah, memang terdapat query users yang sama sebanyak dua kali. tapi hal itu belum cukup untuk disebut N+1 karena jumlah pengulangannya tidak menunjukkan pola yang terus bertambah mengikuti jumlah data.

**EXPLAIN untuk query paling lambat di dashboard dosen**
query yang butuh waktu paling lama di dashboard dosen digunakan untuk mencari data sesi berdasarkan ID
```php
SELECT * FROM `sessions` WHERE `id` = '<ID sesi>' LIMIT 1;
```
ID sesi disamarin supaya tidak menampilkan nilai aslinya. saya kemudian menjalankan EXPLAIN menggunakan pola query yang sama. hasilnya pada tabel sessions menunjukkan:
- type: const
- rows: 1
- key: PRIMARY
hasil tersebut menunjukkan bahwa database mencari data menggunakan primary key dan hanya memperkirakan membaca satu baris, jadi query ini bukan bukti adanya N+1

| # | Yang dicoba | Yang harus Anda amati | Perilaku yang terjadi | Yang saya pelajari |
|---|---|---|---|---|
| 1 | Pasang `Model::preventLazyLoading()`, jalankan seluruh halaman | **Berapa N+1 tersembunyi yang muncul?** | muncul error `Illuminate\Database\LazyLoadingViolationException` pas buka halaman yang pakai relasi tanpa eager loading, seperti detail matkul atau rekap nilai. error ini yang menunjukkan model dan relasi yang masih pakai lazy loading. | fitur ini bantu nemuin masalah N+1 pas proses development, jadi developer bisa langsung tau bagian mana yang perlu diperbaiki dengan nambahin eager loading (`with()`) sebelum aplikasi dijalankan di production |
| 2 | Hapus semua `with()` dari satu controller, ukur ulang | **Bandingkan angkanya** | jumlah query di halaman tsb meningkat cukup banyak. contohnya, di `CourseController@index`, setelah `with('lecturer')` dihapus, jumlah query meningkat dari 4 jadi 19 karena setiap data mata kuliah menjalankan query tambahan untuk mengambil data dosen | kalau tanpa `with()`, laravel akan mengambil data relasi satu per satu pas dibutuhin. ini yang menyebabkan masalah N+1 query. kalau jumlah datanya makin banyak, query yang dijalankan juga makin banyak dan halamannya jadi lebih lambat |
| 3 | Ganti `withCount('students')` menjadi `count($course->students)`, ukur memori | **Beda menghitung vs memuat** | penggunaan memori php meningkat karena seluruh data mahasiswa harus diambil dulu sebelum dihitung. makin banyak jumlah mahasiswa, makin besar juga memori yang dipakai. | `withCount('students')` lebih hemat karena database cuma hitung jumlah mahasiswa tanpa ambil semua datanya ke php. sedangkan `count($course->students)` bakal ambil seluruh data mahasiswa lebih dulu. jadi penggunaan memorinya lebih besar walaupun data tersebut cuma dibutuhin untuk hitung jumlahnya |
| 4 | Hapus index dari `assignments.course_id`, jalankan `EXPLAIN` | **`type` berubah menjadi `ALL`** | setelah index dihapus, nilai pada kolom `type` bisa berubah dari `ref` jadi `ALL`. jumlah baris yang harus diperiksa di kolom `rows` juga meningkat karena database perlu baca lebih banyak data di tabel `assignments`. | index bantu database mencari data lebih cepat, terutama di kolom yang sering digunakan dalam `WHERE` atau `JOIN`. kalau index dihapus, database harus memeriksa baris satu per satu untuk nemuin data yang dibutuhkan. ini bikin proses query jadi lebih lambat kalau jumlah datanya makin banyak. |
| 5 | Naikkan seeder menjadi 300 mahasiswa dan 1000 submission, buka rekap nilai | **Masalah yang tadinya kecil jadi jelas** | halaman rekap nilai jadi jauh lebih lambat pas dibuka. aplikasi bisa error kalau penggunaan waktu proses atau memorinya sudah melewati batas. jumlah query juga bisa meningkat sampai ratusan atau ribuan kalau masih ada masalah N+1. | pengujian ini untuk melihat apakah aplikasi tetap berjalan dengan baik pas jumlah datanya bertambah. kode yang kelihatan lancar pas datanya sedikit belum tentu bisa bekerja dengan baik pas jumlah penggunanya makin banyak. makannya performa aplikasi harus diuji menggunakan jumlah data yang lebih besar |
| 6 | Jalankan `config:cache`, lalu panggil `env('APP_NAME')` dari sebuah controller | **Mengembalikan null — ingat baik-baik** | fungsi `env('APP_NAME')` menghasilkan `null` meskipun variabel `APP_NAME` sudah diisi di file `.env`. | setelah `config:cache` dijalankan, laravel pakai konfigurasi yang sudah disimpan di cache dan tidak lagi membaca file `.env` secara langsung. karena itu `env()` harusnya cuma digunakan di dalam folder `config`. kalau mau mengambil konfigurasi dari controller atau model, pakai `config('app.name')` |
| 7 | Pasang cache 10 menit pada nilai mahasiswa, ubah nilainya, muat ulang | **Data basi yang merugikan pengguna** | setelah dosen ubah nilai mahasiswa, misalnya dari 70 jadi 95, mahasiswa masih bisa melihat nilai sebelumnya yaitu 70 pas halaman dimuat ulang. ini karena data lama masih tersimpan di cache. | cache memang bisa bantu mempercepat pemuatan data, tapi isinya juga perlu diperbarui pas ada perubahan. kalau cache tidak dihapus atau diperbarui setelah proses create, update, atau delete, pengguna bisa lihat data lama yang sudah tidak sesuai dengan kondisi yg sebenarnya |

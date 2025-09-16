# Laporan Modul 1: Perkenalan Laravel

**Mata Kuliah:** Workshop Web Lanjut  
**Nama:** Zakiatunnisa  
**NIM:** 2024573010128
**Kelas:** TI 2B

---

## Abstrak

Tuliskan ringkasan singkat tentang isi laporan ini dan tujuan Anda membuat laporan.
jawab:
Laporan ini membahas pengenalan framework Laravel, mulai dari teori dasar, komponen utama, hingga struktur folder dalam sebuah project. Laravel dipilih karena merupakan salah satu framework PHP yang paling populer dan banyak digunakan dalam pengembangan aplikasi web. Tujuan dibuatnya laporan ini adalah untuk memberikan pemahaman awal mengenai cara kerja Laravel serta konsep MVC yang menjadi dasar dalam membangun aplikasi web modern.

---

## 1. Pendahuluan

- Tuliskan teori perkenalan tentang laravel
  jawab:
  Laravel adalah salah satu framework modern berbasis PHP yang digunakan untuk membangun aplikasi web. Framework ini hadir sebagai solusi atas kesulitan yang sering dialami ketika membuat aplikasi dari nol menggunakan PHP murni. Dengan adanya Laravel, proses pengembangan menjadi lebih cepat, terstruktur, dan mudah dipelihara. Laravel juga dikenal memiliki komunitas yang sangat aktif sehingga banyak tersedia dokumentasi, tutorial, serta package tambahan yang bisa digunakan untuk menambah fitur aplikasi.

- Apa itu Laravel?
  jawab:
  Secara sederhana, Laravel adalah framework open-source yang dikembangkan dengan tujuan untuk membuat pengembangan aplikasi web lebih efisien dan menyenangkan. Laravel mengadopsi konsep MVC (Model-View-Controller) yang membantu developer memisahkan antara data, tampilan, dan logika aplikasi. Dengan sintaks yang bersih dan elegan, Laravel memberikan pengalaman coding yang lebih rapi dan terorganisir. Selain itu, Laravel juga sudah menyediakan berbagai fitur bawaan seperti autentikasi, sistem routing, manajemen database, hingga sistem templating, sehingga developer tidak perlu membangun semuanya dari awal.

- Karakteristik utama (MVC, opinionated, dsb.)
  jawab:
  Laravel memiliki sejumlah karakteristik yang membuatnya populer dan banyak digunakan oleh developer di seluruh dunia. Salah satu ciri utamanya adalah penerapan arsitektur MVC (Model-View-Controller) yang memisahkan antara data, tampilan, dan logika, sehingga kode menjadi lebih terstruktur, mudah dipahami, dan gampang dikembangkan oleh tim. Laravel juga dikenal sebagai framework yang bersifat opinionated, artinya framework ini sudah menyiapkan pola, aturan, serta struktur default yang dianggap terbaik dalam pengembangan aplikasi web. Dengan begitu, developer tidak perlu repot menentukan standar sendiri, cukup mengikuti alur yang sudah ada.

  Selain itu, Laravel dilengkapi dengan Eloquent ORM, sebuah fitur yang mempermudah pengelolaan database karena developer bisa berinteraksi dengan tabel menggunakan sintaks PHP sederhana tanpa harus menulis query SQL panjang. Dari sisi tampilan, Laravel menyediakan Blade templating engine yang memungkinkan pembuatan view menjadi lebih dinamis, efisien, dan mudah digunakan kembali. Untuk mendukung produktivitas, Laravel juga punya Artisan CLI, yaitu command line bawaan yang menyediakan berbagai perintah otomatis, seperti membuat controller, migration, hingga melakukan testing. Tidak hanya itu, ada juga middleware yang berfungsi sebagai lapisan pengaman untuk memfilter request, misalnya memastikan pengguna sudah login sebelum mengakses halaman tertentu. Ditambah lagi dengan ekosistem yang sangat luas, Laravel mampu mendukung berbagai kebutuhan, mulai dari autentikasi, API, hingga integrasi dengan layanan pihak ketiga. Semua karakteristik ini menjadikan Laravel sebagai framework yang powerful, fleksibel, dan tetap ramah digunakan bahkan oleh mahasiswa atau developer pemula.

- Untuk jenis aplikasi apa Laravel cocok?
  jawab:
  Laravel termasuk framework yang serbaguna karena bisa digunakan untuk berbagai skala dan jenis aplikasi. Untuk aplikasi kecil, Laravel cocok dipakai membuat website sederhana seperti blog, portofolio pribadi, company profile, atau landing page. Namun, Laravel juga sangat kuat untuk aplikasi skala menengah, misalnya sistem informasi akademik, aplikasi manajemen inventaris, sistem keuangan, dan berbagai sistem administrasi yang membutuhkan pengelolaan data terstruktur. Framework ini bahkan sering dipilih untuk membangun aplikasi e-commerce, karena mendukung fitur penting seperti autentikasi pengguna, pengelolaan produk, keranjang belanja, dan integrasi pembayaran online.

  Tidak hanya itu, Laravel juga mendukung pengembangan API backend yang biasanya dipakai untuk aplikasi mobile maupun frontend modern berbasis JavaScript seperti React atau Vue. Dengan kemampuannya tersebut, Laravel dapat menjadi tulang punggung untuk aplikasi yang membutuhkan komunikasi data cepat dan aman. Bahkan pada level enterprise, Laravel mampu digunakan untuk aplikasi skala besar yang kompleks karena strukturnya modular, mudah diperluas, dan memiliki dokumentasi lengkap. Jadi, baik untuk mahasiswa yang sedang belajar, startup yang membangun produk baru, hingga perusahaan besar yang membutuhkan aplikasi web canggih, Laravel tetap bisa menjadi pilihan utama.

---

## 2. Komponen Utama Laravel (ringkas)

Tuliskan penjelasan singkat (1–3 kalimat) untuk tiap komponen berikut:

- Blade (templating)
  jawab:
  Mesin template bawaan Laravel yang memudahkan pembuatan tampilan dengan sintaks sederhana, mendukung inheritance dan komponen. Blade juga memungkinkan penggunaan logika sederhana seperti perulangan dan kondisi langsung di dalam file view tanpa membuat kode menjadi berantakan.

- Eloquent (ORM)
  jawab:
  Fitur untuk menghubungkan Laravel dengan database, memudahkan query tanpa harus menulis SQL panjang. Dengan Eloquent, setiap tabel bisa direpresentasikan sebagai model, sehingga hubungan antar tabel seperti one-to-many atau many-to-many dapat ditulis dengan mudah.

- Routing
  jawab:
  Menentukan alamat URL (route) yang akan dijalankan oleh aplikasi. Routing di Laravel sangat fleksibel, karena bisa diarahkan langsung ke fungsi sederhana atau ke sebuah controller, bahkan mendukung route dengan parameter dinamis.

- Controllers
  jawab:
  Tempat menuliskan logika bisnis aplikasi yang terhubung dengan route. Dengan memisahkan logika ke dalam controller, kode menjadi lebih terorganisir dan mudah dipelihara saat aplikasi semakin berkembang.

- Migrations & Seeders
  jawab:
  Migration digunakan untuk membuat dan mengatur struktur tabel, sedangkan seeder untuk mengisi data awal pada database. Dengan migration, pengaturan database bisa dilacak seperti versi, sehingga memudahkan jika bekerja secara tim.

- Artisan CLI
  jawab:
  Command line bawaan Laravel yang menyediakan berbagai perintah otomatis untuk mempermudah pengembangan. Misalnya membuat controller, model, migration, hingga menjalankan server lokal hanya dengan satu baris perintah.

- Testing (PHPUnit)
  jawab:
  Mendukung pengujian aplikasi agar fitur berjalan sesuai kebutuhan. Laravel sudah terintegrasi dengan PHPUnit sehingga developer bisa menulis testing unit atau feature untuk memastikan aplikasi tetap stabil meskipun ada perubahan kode.

---

## 3. Berikan penjelasan untuk setiap folder dan files yang ada didalam struktur sebuah project laravel.

jawab:

- app
  Berisi kode utama aplikasi seperti Models, Controllers, dan Middleware. Di sinilah logika inti aplikasi dituliskan dan biasanya paling sering digunakan oleh developer.

- bootstrap
  Mengatur proses awal saat aplikasi dijalankan, termasuk autoloading dan pengaturan performa melalui file cache.

- config
  Berisi file konfigurasi aplikasi seperti database, mail, cache, dan service lain. Semua pengaturan inti bisa disesuaikan di folder ini tanpa perlu mengubah kode utama.

- database
  Berisi migration, seeder, dan factory untuk data dummy. Folder ini memudahkan pengelolaan struktur dan data database agar konsisten di semua lingkungan (development, staging, production).

- public
  Folder utama yang bisa diakses langsung oleh browser, berisi file index.php, CSS, JS, dan asset publik lainnya. Semua permintaan aplikasi akan diarahkan melalui folder ini.

- resources
  Berisi file Blade (view), file bahasa (lang), serta asset mentah (CSS/JS) sebelum diproses. Folder ini biasanya digunakan untuk mengatur tampilan aplikasi.

- routes
  Tempat mendefinisikan semua route aplikasi, misalnya web.php untuk halaman web dan api.php untuk API. Routing di sini menentukan bagaimana request akan diproses.

- storage
  Digunakan untuk menyimpan cache, log, file sementara, hingga file upload pengguna. Laravel secara otomatis memanfaatkan folder ini untuk kebutuhan penyimpanan internal.

- tests
  Folder untuk menulis dan menjalankan testing. Dengan folder ini, developer bisa menguji unit kecil maupun fitur besar agar aplikasi tetap stabil.

- vendor
  Berisi library yang di-install melalui Composer. Semua dependency eksternal Laravel disimpan di sini, sehingga aplikasi bisa memanfaatkan berbagai paket pihak ketiga.

- env
  File ini berisi pengaturan lingkungan (environment) yang sifatnya sensitif, seperti konfigurasi database, layanan email, dan application key. Biasanya isinya berbeda antara server lokal dan server produksi.

- artisan
  Merupakan file command-line bawaan Laravel yang bisa digunakan untuk menjalankan berbagai perintah otomatis, misalnya membuat model, menjalankan migrasi database, atau menyalakan server lokal dengan php artisan serve.

- composer.json
  File ini berfungsi untuk mencatat semua dependensi yang digunakan oleh project Laravel, termasuk versi paket PHP yang dipakai. Composer menggunakan file ini untuk mengatur dan menginstall library yang dibutuhkan.

- package.json
  Digunakan untuk mengatur dependensi JavaScript pada bagian frontend, seperti Laravel Mix atau Vite. File ini juga menyimpan skrip build yang membantu proses pengelolaan asset (CSS, JS).

---

## 4. Diagram MVC dan Cara kerjanya

Diagramnya sebagai berikut.
![Diagram mvc](./gambar/mvc.png)

Cara kerjanya:
Laravel menganut pola Model–View–Controller (MVC) sebagai arsitektur utama dalam pengembangan aplikasinya. Pola ini bertujuan untuk memisahkan antara logika aplikasi, bagian yang mengatur tampilan, serta pengelolaan data. Dengan adanya pemisahan ini, kode program menjadi lebih terstruktur, mudah dipelihara, dan meminimalkan kerumitan ketika aplikasi berkembang semakin besar. Selain itu, pendekatan MVC juga membuat kerja tim lebih efisien karena setiap bagian (Model, View, dan Controller) bisa dikerjakan secara terpisah sesuai fungsinya.

Alur kerja MVC di Laravel bisa dijelaskan sebagai berikut:

1.  User Request (Permintaan Pengguna)
    Pengguna memulai interaksi dengan aplikasi melalui browser, misalnya dengan mengetik URL atau mengklik sebuah tombol/link. Permintaan ini akan diteruskan ke sistem routing Laravel.
2.  Routing
    Route yang ada pada file routes/web.php atau routes/api.php akan mengecek permintaan tersebut dan menentukan ke mana harus diarahkan. Route bisa langsung memberikan respon sederhana, namun pada umumnya diarahkan ke controller.
3.  Controller
    Controller berfungsi sebagai pengatur alur logika aplikasi. Jika ada data yang diperlukan, controller akan meminta data tersebut dari model. Controller juga bisa mengolah data sebelum akhirnya mengirimkannya ke view.
4.  Model
    Model merepresentasikan tabel dalam database dan digunakan untuk mengelola data. Dengan Eloquent ORM, model memungkinkan developer untuk berinteraksi dengan database secara lebih mudah tanpa menulis query SQL
5.  Kembali ke Controller
    Setelah data didapat dari model, controller bisa memproses atau memanipulasi data sesuai kebutuhan, misalnya menghitung nilai tertentu, memfilter hasil, atau menambahkan informasi tambahan.
6.  View
    Controller kemudian meneruskan data ke view. View di Laravel menggunakan Blade template yang membuat tampilan lebih dinamis dan mudah diatur, seperti menampilkan data dalam tabel, grafik, atau form.
7.  Response ke User
    Hasil akhirnya adalah halaman HTML yang sudah di-render oleh view, kemudian dikirim kembali ke browser. Pengguna dapat melihat tampilan akhir sesuai permintaan yang ia lakukan di awal.

---

## 6. Kelebihan & Kekurangan (refleksi singkat)

- Kelebihan Laravel menurut Anda
  jawab:
  Laravel punya banyak keunggulan yang membuatnya populer di kalangan pengembang web. Framework ini menyediakan sintaks yang rapi dan mudah dipahami, sehingga pengembangan aplikasi terasa lebih cepat dan terstruktur. Fitur bawaan seperti Eloquent ORM, Blade template engine, serta Artisan CLI sangat membantu dalam mempercepat pembuatan aplikasi tanpa harus menulis kode dari nol. Selain itu, dokumentasi Laravel tergolong lengkap dan aktif didukung oleh komunitas besar, sehingga ketika ada masalah biasanya mudah menemukan solusinya.

- Hal yang mungkin menjadi tantangan bagi pemula
  jawab:
  Meskipun memiliki banyak kelebihan, Laravel juga tidak lepas dari kekurangan. Framework ini relatif lebih “berat” dibandingkan framework PHP sederhana, sehingga bisa mengonsumsi lebih banyak resource server. Selain itu, beberapa fitur canggihnya mungkin terasa berlebihan atau membingungkan jika hanya digunakan untuk membuat aplikasi kecil.

---

## 7. Referensi

Cantumkan sumber yang Anda baca (buku, artikel, dokumentasi) — minimal 2 sumber. Gunakan format sederhana (judul — URL).
Kenalan dengan Laravel: Framework PHP yang Keren dan Serbaguna - https://www.dicoding.com/blog/kenalan-dengan-laravel-framework-php-yang-keren-dan-serbaguna/

Apa itu Laravel: fitur utama, contoh penggunaan, dan kelebihannya - https://www.hostinger.com/id/tutorial/apa-itu-laravel

Modul 1 - Introduction - https://hackmd.io/@mohdrzu/By0Wc1Dule#Modul-1---Introduction

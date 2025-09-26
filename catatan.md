Step by Step penggunaan Laravel

Yang harus dimengerti awalnya 

Bahan yang di persiapkan
1. LocalServer (MAMP, Laragon, Xampp, atau Herd)
2. PHP versi berapapun (baknya 8 keatas)
3. Composer 
4. Node JS
5. Git

Ilmu yang harus di persiapkan
1. Paham PHP (sampai penggunaan OOP, HTTP)
2. Paham MVC (Minimal sudah pernah membuat MVC native PHP)
3. Paham penggunaan MySQL dalam phpmyadmin (sebagai starter DB Base, Penggunaan Auto Increment di table)
4. Paham pembuatan folder dan file di VsCode



Jika step by step yang diatas sudah di kuasai, maka selanjutnya


1. Membaca dokumentasi dengan baik, tidak menggunakan AI dalam pengerjaan, jika pun menggunakan AI seenggaknya GUIDE saja, selalu re-check apa yang AI sampaikan 

2. nonton videonya sandika galih wkwkw, ini adalah rangkuman yang aku catat

Yang terpenting adalah di folder 

1. app (hampir semua komponen aplikasi di dalam folder)
2. bootstrap (file app.php melakukan penarikan aplikasi dalam framework, jadi saat aplikasi berjalan, app.php yang dimulai duluan )
3. config (konfigurasi dari aplikasi kita)
4. .env (database + overwrite konfigurasi)
5. database (disini adalah konfigurasi dari database yang kita mau buat, termasuk macem kek php myadmin dll, nah ada istilah schema, schema ini kalo di indoin tu artinya adalah skema, kita buat tablenya disini, dan detail dari database yang kita mau buat, jika sudah baru deh migrate pake artisan migrate)
6. public (disinilah front-end bermain, dari mulai CSS dan Javascript)
7. resource (tempat menyimpan view, assets dan lain lain)
8. routes (
    - web.php (mengattur session, CSRF, cookie enkripsi)
    - console.php (kudu di pelajari lagi)
)
9. vendor (
    sesuai dengan isi library composer
)
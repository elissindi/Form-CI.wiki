1. Unduh CodeIgniter di codeigniter.com pilih versi yang diinginkan.

   !![0](https://user-images.githubusercontent.com/62318295/86789282-51991800-c091-11ea-926f-7e6ae4b1428e.PNG)

   ekstrak file yang sudah di download. Lalu, pindahkan ke XAMPP/htdocs, saya mengubah nama folder menjadi ci4.

   ![00](https://user-images.githubusercontent.com/62318295/86789286-5362db80-c091-11ea-958a-99bfacf9ac73.PNG)

2. Unduh tampilan form. Saya menggunakan Stisla. Buka alamat website Stisla. Kemudian, klik pada Button Download. 

   ![0 1](https://user-images.githubusercontent.com/62318295/86787475-51981880-c08f-11ea-9dd8-1cace52b44d3.PNG)

   Setelah diarahkan ke github. Klik pada Code, lalu pilih Download ZIP untuk mengunduh file.

   ![0 2](https://user-images.githubusercontent.com/62318295/86787466-4fce5500-c08f-11ea-9890-ebc50210ffc4.PNG)

   Setelah selesai diunduh. ekstrak file tersebut, lalu salin folder yang ada di file stisla tersebut.

   ![000](https://user-images.githubusercontent.com/62318295/86791361-a8075600-c093-11ea-92c5-10df2d9b5781.PNG)

   Buat folder baru di XAMPP/htdocs/ci4/public dengan nama **template**. kemudian tempel beberapa folder yang disalin tadi.

   ![6](https://user-images.githubusercontent.com/62318295/86790555-c4ef5980-c092-11ea-8c56-69d7abc89fd1.PNG)

3. Jalankan XAMPP dan Apache. Buka browser, dan buka **localhost/phpmyadmin** untuk memulai membuat database. Buat database baru dengan nama **form_login**. dan isi tabel User yang memiliki beberapa kolom seperti pada gambar. Jika sudah, Klik tombol **Save**.

   ![1](https://user-images.githubusercontent.com/62318295/86788380-4e515c80-c090-11ea-9e32-e4899d236f9e.PNG)

4. Berikut adalah struktur dari tabel User yang telah dibuat.

   ![2](https://user-images.githubusercontent.com/62318295/86788395-53161080-c090-11ea-803f-4ffe8ea6f6d1.PNG)

5. Buka file editor, buka folder ci4 yang tadi kita unduh. Buka file App.php di App/Config/Boot. Ubah alamat pada public $baseURL dan hapus alamat tujuan pada $indexpage sesuaikan seperti gambar berikut.

   **sebelum diedit**

   ![3 1](https://user-images.githubusercontent.com/62318295/86788400-53aea700-c090-11ea-8e58-e94695e7e654.PNG)

   **sesudah diedit**

   ![3 3](https://user-images.githubusercontent.com/62318295/86788390-51e4e380-c090-11ea-82d3-db73cd1b54ea.PNG)

6. Buka file Database.php yang berada di folder yang sama. pada username isi 'root' dan pada Database isikan nama database yang tadi dibuat untuk form login. 

   ![4](https://user-images.githubusercontent.com/62318295/86788394-527d7a00-c090-11ea-91c6-5d874631399a.PNG)

7. Pada file **env** tambahkan titik seperti berikut.

   **Sebelum diubah**
   ![5](https://user-images.githubusercontent.com/62318295/86790564-c751b380-c092-11ea-905a-827853e8c0bd.PNG)

   **Sesudah diubah**

   ![5 2](https://user-images.githubusercontent.com/62318295/86790561-c6208680-c092-11ea-9d20-d5c1006f86c2.PNG)

   Lalu, pada # CI_ENVIRONMENT ubah production menjadi development.

   ![5 3](https://user-images.githubusercontent.com/62318295/86790563-c6b91d00-c092-11ea-9d04-3c0b80bcf51e.PNG)

8. Buka **Views** kemudian pada folder templates.

   ![7](https://user-images.githubusercontent.com/62318295/86792191-70e57480-c094-11ea-8bbd-9b49787c6087.PNG)

   Buat beberapa file seperti pada gambar berikut.
   
   ![7 2](https://user-images.githubusercontent.com/62318295/86792187-704cde00-c094-11ea-93dd-d4b3bb4114f2.PNG)

9. Buka file **Auth-login.html** dari folder Public/Template/Pages yang merupakan file tampilan dari form.

   ![8](https://user-images.githubusercontent.com/62318295/86792958-2f08fe00-c095-11ea-8bf7-b28be0942f17.PNG)

   Salin bagian Head dari file ini.
    
   ![8 1](https://user-images.githubusercontent.com/62318295/86792195-70e57480-c094-11ea-8217-96286ef6f992.PNG)

   Kemudian, tempel pada file header.php yang tadi dibuat di folder Views/templates.

   ![8 2](https://user-images.githubusercontent.com/62318295/86792200-717e0b00-c094-11ea-80fb-10773a85f4b8.PNG)

   Salin bagian body berikut, ke file login.php

   ![8 3](https://user-images.githubusercontent.com/62318295/86792202-7216a180-c094-11ea-8eef-401b5307c992.PNG)

   Salin bagian berikut ke file footer.php

   ![8 4](https://user-images.githubusercontent.com/62318295/86792174-6e831a80-c094-11ea-90e1-5763558102b7.PNG)

   ![8 5](https://user-images.githubusercontent.com/62318295/86792184-6fb44780-c094-11ea-8c0a-7dddfda99293.PNG)

10. Buka file user.php dari folder ci4/App/Controllers

    ![9 1](https://user-images.githubusercontent.com/62318295/86793754-f87fb300-c095-11ea-84ac-4d233a32ea9d.PNG)


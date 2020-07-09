### Langkah-Langkah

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

11. Pada file user.php, buat class user yang berisikan function index data. untuk membuat tampilan title dan tampil.

    ![12](https://user-images.githubusercontent.com/62318295/87009093-e6fdee80-c1ee-11ea-95ee-4b28c287639f.PNG)

12. Pada file content.php, masukkan perintah berikut untuk memanggil tampil, dan mencetaknya.

    ![10](https://user-images.githubusercontent.com/62318295/87009119-ee24fc80-c1ee-11ea-873c-d96e59668dfb.PNG)

13. pada file wrapper.php masukkan perintah berikut untuk mencetak file header, content, dan footer.

    ![11](https://user-images.githubusercontent.com/62318295/87009124-ef562980-c1ee-11ea-8a2e-411e0d5ec388.PNG)

14. Bukan file App/Config/Routes.php untuk membuat jalur. Ubah file seperti gamabr berikut.

    Sebelum diubah

    ![13 1](https://user-images.githubusercontent.com/62318295/87009102-e9604880-c1ee-11ea-9e1f-bf565c85a090.PNG)

    Setelah diubah
    
    ![13 2](https://user-images.githubusercontent.com/62318295/87009107-ebc2a280-c1ee-11ea-987c-e77be6cdb141.PNG)

15. Tampilan menjadi seperti di bawah ini. masih bernama Login - Stisla.
 
    ![14](https://user-images.githubusercontent.com/62318295/87009113-ecf3cf80-c1ee-11ea-9e89-189b3eb0b304.PNG)

16. Buka file Header.php, kemudian ubah bagian title nya.

    Sebelum diubah

    ![15 1](https://user-images.githubusercontent.com/62318295/87009986-21b45680-c1f0-11ea-8d50-5e100cc9b880.PNG)

    Sesudah diubah

    ![15 2](https://user-images.githubusercontent.com/62318295/87009991-224ced00-c1f0-11ea-878d-d41dfae24eb8.PNG)

    Hasil
    
    ![15 3](https://user-images.githubusercontent.com/62318295/87009993-22e58380-c1f0-11ea-8822-595a8e5c6e19.PNG)

17. Pada file footer.php ubah menjadi seperti gambar di bawah ini.

    ![16 1](https://user-images.githubusercontent.com/62318295/87009996-237e1a00-c1f0-11ea-8bed-2277adc8df33.PNG)

    Pada file Header.php ubah menjadi seperti di bawah ini.

    ![16](https://user-images.githubusercontent.com/62318295/87009982-1f51fc80-c1f0-11ea-9506-187a20f17222.PNG)

    Pada file login.php, ubah alamat foto logo di simpan untuk menampilkan gambar logonya.

    ![16 3](https://user-images.githubusercontent.com/62318295/87010003-26790a80-c1f0-11ea-8129-d65339ad0db9.PNG)

    Hasil Tampilannya.

    ![16 4](https://user-images.githubusercontent.com/62318295/87010008-27aa3780-c1f0-11ea-9b32-f6468a2321ef.PNG)

18. Salin isi dari file berikut.

    ![17](https://user-images.githubusercontent.com/62318295/87010639-0e55bb00-c1f1-11ea-8de0-9dc4e21c4d6e.PNG)
  
    Lalu, tempel pada file register.php.

    ![17 1](https://user-images.githubusercontent.com/62318295/87010618-05fd8000-c1f1-11ea-8126-7ac35d5945b7.PNG)

    Hapus bagian header, sisakan hanya bagian body hingga akhir.

    ![17 2](https://user-images.githubusercontent.com/62318295/87010631-0a299d80-c1f1-11ea-8304-f43082f609ee.PNG)

    Ubah alamat gambar logo sesuai alamat logo yang digunakan.

    ![17 3](https://user-images.githubusercontent.com/62318295/87010641-0eee5180-c1f1-11ea-871f-573b007bb9e1.PNG)

19. Pada file login.php hapus bagian login dengan social media, karena tidak dibutuhkan.

    ![17 4](https://user-images.githubusercontent.com/62318295/87010644-101f7e80-c1f1-11ea-9daa-604046edc02a.PNG)

    Ubah perintah menjadi sepertiberikut agar url halaman tujuan ke register.

    ![17 5](https://user-images.githubusercontent.com/62318295/87011525-3eea2480-c1f2-11ea-8863-118fd8f4d3a8.PNG)
  
    Tampilannya menjadi seperti berikut.

    ![17 6](https://user-images.githubusercontent.com/62318295/87011533-40b3e800-c1f2-11ea-8309-2cd37347a217.PNG)

20. Pada file user.php tambahkan function register seperti berikut.

    ![17 8](https://user-images.githubusercontent.com/62318295/87010610-04cc5300-c1f1-11ea-84b7-031cf3343253.PNG)

    Ubah alamat gambar logo.

    ![17 10](https://user-images.githubusercontent.com/62318295/87011965-ce8fd300-c1f2-11ea-9e07-5febb832b085.PNG)

    Hapus bagian yang tidak diperlukan.

    ![17 11](https://user-images.githubusercontent.com/62318295/87011975-d0f22d00-c1f2-11ea-854b-a089ccbdea51.PNG)

    Tambahkan skrip berikut untuk memberikan form action.

    ![18](https://user-images.githubusercontent.com/62318295/87011993-d8193b00-c1f2-11ea-9ee4-195af29dac3f.PNG)

    Tampilan halaman register.

    ![17 12](https://user-images.githubusercontent.com/62318295/87011984-d485b400-c1f2-11ea-9e84-5f1d37644ba8.PNG)

21. Buat file M_User.php pada folder ci4/Models. berisikan skrip berikut.

    ![19 2](https://user-images.githubusercontent.com/62318295/87012666-c5533600-c1f3-11ea-94f5-b02b311ad7db.PNG)

22. Pada file user.php, tambahkan function regis.

    ![19 3](https://user-images.githubusercontent.com/62318295/87012677-c6846300-c1f3-11ea-8f0a-ef31b17dd9e6.PNG)

23. Pada login.php tambahkan skrip berikut, untuk memberikan alert di halaman login ketika sudah melakukan registrasi.

    ![19 4](https://user-images.githubusercontent.com/62318295/87012694-ca17ea00-c1f3-11ea-8037-a7b316109356.PNG)

    Tampilan alert di halaman login setelah sukses melakukan registrasi.

    ![19 5](https://user-images.githubusercontent.com/62318295/87012701-cbe1ad80-c1f3-11ea-8e36-a0881a298196.PNG)

24. Buat file di folder ci4 dengan nama koneksi.php

    ![20](https://user-images.githubusercontent.com/62318295/87012715-cf753480-c1f3-11ea-92dd-e9d88058f8c4.PNG) 

    Dengan isi seperti berikut.

    ![21](https://user-images.githubusercontent.com/62318295/87012649-c08e8200-c1f3-11ea-9eb1-fdb3b8e9bcfb.PNG)

25. Pada file login.php tambahkan skrip berikut, agar saat login kata sandi salah atau email salah akan muncul alert peringatan.

    ![22](https://user-images.githubusercontent.com/62318295/87012656-c2584580-c1f3-11ea-966a-962bf7775730.PNG)  



### Tampilan Halaman

1. Tampilan Halaman Login

   ![1](https://user-images.githubusercontent.com/62318295/87015384-8c1cc500-c1f7-11ea-94ed-e786d9666ada.PNG)

2. Tampilan Halaman Register

   ![2](https://user-images.githubusercontent.com/62318295/87015341-80c99980-c1f7-11ea-88b4-7e0b3f3feb6d.PNG)

3. Berhasil Registrasi

   ![3](https://user-images.githubusercontent.com/62318295/87015352-832bf380-c1f7-11ea-8690-a702310caf3e.PNG)

4. Data otomatis terinput di database.

   ![4](https://user-images.githubusercontent.com/62318295/87015358-84f5b700-c1f7-11ea-98f6-959c86a52538.PNG)

5. Peringatan data tidak boleh kosong.

   ![5](https://user-images.githubusercontent.com/62318295/87015364-87f0a780-c1f7-11ea-9780-205b9bc172c2.PNG)

6. Salah memasukkan kata sandi atau email

   ![6](https://user-images.githubusercontent.com/62318295/87015369-8921d480-c1f7-11ea-9901-8487d09e4379.PNG)

7. Halaman Utama atau index.

   ![7](https://user-images.githubusercontent.com/62318295/87015375-8a530180-c1f7-11ea-91ed-e796d6ffcd45.PNG)

8. Dropdown untuk logout. saat logout kembali ke halaman login.

   ![8](https://user-images.githubusercontent.com/62318295/87015380-8aeb9800-c1f7-11ea-8cc7-999aab04472d.PNG)

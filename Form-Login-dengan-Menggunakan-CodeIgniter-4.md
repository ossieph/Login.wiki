**Membuat Form Login dengan menggunakan CodeIgniter 4**

1. Pertama, membuat database dengan nama "login" kemudain membuat tabel dengan nama "users".

   ![1](https://user-images.githubusercontent.com/62318886/86553834-076f4400-bf76-11ea-9f06-8255bfe58e1d.PNG)

2. Selanjutnya melakukan konfigurasi koneksi database dengan framework CodeIgniter, dengan membuka file .env, kemudian pada bagian hostname diganti menjadi "localhost", username menjadi "root", bagian password dikosongi, dan pada bagian database diganti dengan "login".

   ![3](https://user-images.githubusercontent.com/62318886/86553835-08a07100-bf76-11ea-95a5-ed3f0b7363eb.PNG)

3. Membuat file baru di dalam direktori app/views dengan nama "login.php". File ini berfungsi untuk menampilkan halaman login.
   
   ![4](https://user-images.githubusercontent.com/62318886/86553838-09d19e00-bf76-11ea-9cef-97e7194e3110.PNG)

4. Kemudian membuat file bare di dalam direktori app/controllers dengan nama "Users.php". Pada Controller ini berfungsi menampilkan form login, verifikasi email dan password.

   ![5](https://user-images.githubusercontent.com/62318886/86554006-98deb600-bf76-11ea-926c-4dbccaeaa60e.PNG)

   ![6](https://user-images.githubusercontent.com/62318886/86553993-91b7a800-bf76-11ea-9f94-ae11265e5115.PNG)

   ![7](https://user-images.githubusercontent.com/62318886/86554004-967c5c00-bf76-11ea-8ead-6f945655d4f4.PNG)

   ![8](https://user-images.githubusercontent.com/62318886/86554005-98461f80-bf76-11ea-9b31-b85cdfb80d07.PNG)

5. Membuat file baru di dalam direktori app/models dengan nama "UserModes.php". Pada file ini berfungsi untuk menyimpan Model, dan konponen terkait dengan database atau penyimpanan.
 
   ![9](https://user-images.githubusercontent.com/62318886/86554110-e3f8c900-bf76-11ea-8ea0-689e011bf9b6.PNG)

6. Selanjutnya membuat dashboard-nya, dengan cara membuat fie baru dengan nama "dashboard.php" didalam direktori app/views. File ini digunakan untuk menampilkan hasil dari login. Jika login berhasil maka akan menampilkan halaman dashboard ini.

   ![13](https://user-images.githubusercontent.com/62318886/86554154-038ff180-bf77-11ea-98de-aac1ed4162fb.PNG)

7. Setelah membuat tampilan dari dashboard, membuat file controller dashboardnya di direktori app/controller dengan nama "Dashboard.php".

   ![10](https://user-images.githubusercontent.com/62318886/86554187-186c8500-bf77-11ea-9aba-9849ae9b16c4.PNG)

8. Selanjutnya membuat tampilan Registrasi di dalam direktori app/view, dengan code sebagai berikut.

   ![11](https://user-images.githubusercontent.com/62318886/86554280-5d90b700-bf77-11ea-8a0b-82253d1996e0.PNG)   

   ![12](https://user-images.githubusercontent.com/62318886/86554285-61243e00-bf77-11ea-9bdb-0cd3ef6ea196.PNG)

9. Dan ini adalah halaman dari file Register diatas.

   
   ![17](https://user-images.githubusercontent.com/62318886/86554492-ffb09f00-bf77-11ea-82bb-79e0a3fc576a.PNG)

10. Menjalankan form login dengan mengetikkan link http://localhost:8080 kemudian mengisi pada bagian email : ossieph26@gmail.com dan password : ossieph26@gmail.com seperti gambar dibawah ini :

    ![18](https://user-images.githubusercontent.com/62318886/86554496-03442600-bf78-11ea-88e1-f731420e7b7a.PNG)


    Jika email dan password tersedia pada database yang dibuat di atas, maka akn muncul halaman dashboard yang telah dibuat seperti gambar dibawah ini
 
    ![14](https://user-images.githubusercontent.com/62318886/86554558-2a9af300-bf78-11ea-8d01-ed073003ce5e.PNG)

11. Kemudian jika memasukan email dan password yang belum terdapat di database seperti dibawah ini :

    ![15](https://user-images.githubusercontent.com/62318886/86554550-25d63f00-bf78-11ea-8c4f-a76af4e8c540.PNG)

    Maka akan muncul peringatan dan akan tetap di halam login seperti dibawah ini 

    ![16](https://user-images.githubusercontent.com/62318886/86554554-28d12f80-bf78-11ea-8cbd-c4d9d817854d.PNG)


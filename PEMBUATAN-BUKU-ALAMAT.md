## ****Langkah pembuatan aplikasi Buku-Alamat****
  1. buat folder Buku-Alamat dengan angular menggunakan perintah ng new buku-alamat
  2. setelah itu kita pasangkan template nya dengan perintah ng add @angular/material
![Screenshot (204)](https://user-images.githubusercontent.com/62324517/80180685-81f21e00-862d-11ea-92c7-2e0c49a8adb8.png)
  3. pada app.module.ts masukan codingan seperti gambar
![Screenshot (205)](https://user-images.githubusercontent.com/62324517/80180781-ac43db80-862d-11ea-9e1a-912c28693183.png)
  4. pada app.component.ts masukan fungsi" seperti dibawah
![Screenshot (206)](https://user-images.githubusercontent.com/62324517/80180844-d5646c00-862d-11ea-80c8-d7249ca2362b.png)
![Screenshot (207)](https://user-images.githubusercontent.com/62324517/80180900-f88f1b80-862d-11ea-8928-c66496bc3417.png)
  5. pada app.component.html
![Screenshot (208)](https://user-images.githubusercontent.com/62324517/80181067-53287780-862e-11ea-89b6-a17da043ac96.png)
  6. dan pada app.component.css
![Screenshot (209)](https://user-images.githubusercontent.com/62324517/80181117-70f5dc80-862e-11ea-89b1-971cd250abce.png)
  7. selanjutnya buat folder tambah-alamat dengan perintah ng g c tambah-alamat dan pada tambah-alamat.component.ts masukan coding dibawah ini
![Screenshot (210)](https://user-images.githubusercontent.com/62324517/80181283-badec280-862e-11ea-97f1-9b00604a8fe5.png)
  8. pada tambah-alamat.component.html masukan codingan seperti dibawah
![Screenshot (211)](https://user-images.githubusercontent.com/62324517/80181342-db0e8180-862e-11ea-9478-b481dc02433e.png)
  9. lalu buat juga folder detail-alamat dengan perintah ng g c detail-alamat dan pada detail-alamat.component.ts masukan coding seperti ini
![Screenshot (212)](https://user-images.githubusercontent.com/62324517/80181419-07c29900-862f-11ea-96e6-3daaebd5dab5.png)
  10. pada detail-alamat.component.html kita isikan seperti dibawah
![Screenshot (213)](https://user-images.githubusercontent.com/62324517/80181493-2cb70c00-862f-11ea-8499-95a763b2f2f5.png)
  11. buat juga dialog-konfirmasi dengan perintah ng g c dialog-konfirmasi dan pada dialog-konfirmasi.component.ts kita isikan seperti ini
![Screenshot (214)](https://user-images.githubusercontent.com/62324517/80181589-58d28d00-862f-11ea-9a87-85da06e0d172.png)
  12. dialog-konfirmasi.html
![Screenshot (215)](https://user-images.githubusercontent.com/62324517/80181769-acdd7180-862f-11ea-81aa-ce211984e800.png)
  13. lalu download folder https://github.com/faridsurya/restapi_codeigniter3 setelah itu extract pada xampp/htdocs dan ubah nama folder extract menjadi rest-api
![Screenshot (216)](https://user-images.githubusercontent.com/62324517/80181916-f62dc100-862f-11ea-919d-d232a7f63df7.png)
  14. selanjutnya buat api.service.ts dengan perinta ng g service api lalu codingan dibawah diisikan pada api.service.ts
![Screenshot (217)](https://user-images.githubusercontent.com/62324517/80182783-dd260f80-8631-11ea-85d4-923961e305bb.png)
   15. kita tambahkan codingan dibawah pada xampp\htdocs\rest-api\application\config\database.php
![Screenshot (104)](https://user-images.githubusercontent.com/62324517/80183529-2f1b6500-8633-11ea-9a80-26ca5cdb1740.png)
   16. pada xampp\htdocs\rest-api\application\controllers\api.php tambahkan juga code seperti dibawah:
![Screenshot (106)](https://user-images.githubusercontent.com/62324517/80183589-4d816080-8633-11ea-9898-449fb0fd747f.png)
  17. lalu bikin database buku_alamat dengan tabel alamat dan sesuaikan kolom seperti ini
![Screenshot (101)](https://user-images.githubusercontent.com/62324517/80183729-89b4c100-8633-11ea-85a7-7e3d45c999bf.png)
  18. jalankan perintah ng build --base-href ./ dan pindahkan folder dist ke xampp/htdocs, ubah nama folder dist menjadi buku-alamat agar bisa dijalan dibrowser
![Screenshot (196)](https://user-images.githubusercontent.com/62324517/80183969-fd56ce00-8633-11ea-8b6f-902689bc1cfa.png)
  19. hasil network pada browser
![Screenshot (189)](https://user-images.githubusercontent.com/62324517/80184214-5e7ea180-8634-11ea-9189-6ce5c1e05d20.png)
 
**berikut adalah hasil pembuatan aplikasi buku alamat saya :**

 1. Tambah alamat
![Screenshot (218)](https://user-images.githubusercontent.com/62324517/80185343-62abbe80-8636-11ea-8d23-858562486f2c.png)
 2. Detail alamat
![Screenshot (219)](https://user-images.githubusercontent.com/62324517/80185551-b7e7d000-8636-11ea-8267-29a81123948c.png)
 3. Edit alamat
![Screenshot (220)](https://user-images.githubusercontent.com/62324517/80185653-e5347e00-8636-11ea-8026-1d9645619a71.png)
 4. Hapus alamat
![Screenshot (221)](https://user-images.githubusercontent.com/62324517/80185719-009f8900-8637-11ea-90ab-7460a604a58b.png)


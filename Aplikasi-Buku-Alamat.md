**Membuat Aplikasi Buku Alamat**
1. Install angular. jika belum installah terlebih dahulu, dengan ketikkan perintah " npm install -g @angular/cli "
   ![1](https://user-images.githubusercontent.com/62318272/79229585-782e2500-7e8d-11ea-8578-a2570ba4b714.png)
2. Membuat project baru angular "buku-alamat" dengan ketikkan perintah "ng new buku-alamat"
   pilih CSS untuk membuat pengaturan style desain

   ![2](https://user-images.githubusercontent.com/62318272/79229622-8bd98b80-7e8d-11ea-98ce-ee3da10003e2.png)
3. Masuk ke folder buku-alamat yang sudah dibuat. Setelah itu ketikkan perintah "ng serve"
   Buka browser localhost:4200
   ![3](https://user-images.githubusercontent.com/62318272/79229657-9a27a780-7e8d-11ea-872c-895a17e24249.png)
4. Memasang template untuk mendesain tampilan, dengan ketikkan perintah "ng add @angular/material"
   akan muncul beberapa pilihan tema, pilihlah sesuai selera.
   ![4](https://user-images.githubusercontent.com/62318272/79229685-a57ad300-7e8d-11ea-9d28-03af64fbbc04.png)
5. Menerapkan template dalam aplikasi
   - Memasukkan modul komponen Material Desain kedalam modul app.module.ts
     ![5](https://user-images.githubusercontent.com/62318272/79229794-cc390980-7e8d-11ea-8590-165fc06c6ab6.png)
   - Memasukkan komponen desain pada appp.component.html

     ![6](https://user-images.githubusercontent.com/62318272/79229833-da872580-7e8d-11ea-8993-3b065ae69436.png)
6. Membuat Desain UI
7. Membuat Toolbar
   - Menambahkan CSS pada file app.component.ts

     ![11](https://user-images.githubusercontent.com/62318272/79411275-aebe8980-7fcc-11ea-9833-73c752a9027b.png)
   - Menambahkan modul komponen Button pada app.module.ts
     ![8](https://user-images.githubusercontent.com/62318272/79229875-ed99f580-7e8d-11ea-9145-9271359898a7.png)
   - Menambahkan Button pada app.component.html

     ![9](https://user-images.githubusercontent.com/62318272/79229891-f5599a00-7e8d-11ea-928d-2d4496039e66.png)
8. Membuat Card Daftar Alamat
   - Memasukkan komponen Card, List, dan Icon kedalam app.module.ts
     ![10](https://user-images.githubusercontent.com/62318272/79229922-00acc580-7e8e-11ea-824e-52560988cec5.png)
   - Membuat desain pada app.component.html

     ![11](https://user-images.githubusercontent.com/62318272/79229949-0c988780-7e8e-11ea-8723-78896c3e4ab8.png)
   - Menambahkan CSS pada app.component.css . Container akan membuat tampilan card memiliki batas 100px dikanan dan
     dikiri, serta batas 50px diatas dan dibawah

     ![12](https://user-images.githubusercontent.com/62318272/79229968-14f0c280-7e8e-11ea-9968-6b4b808b4a58.png)

   Membuat List Menu
   - Memasukkan MatMenuModule ke dalama app.module.ts
     ![13](https://user-images.githubusercontent.com/62318272/79229980-1b7f3a00-7e8e-11ea-9784-3acd02433c40.png)
   - Menambahkan kode HTML pada file app.component.html
     ![14](https://user-images.githubusercontent.com/62318272/79230000-289c2900-7e8e-11ea-9c58-9e7e7e05d9cb.png)
9. Dialog Penambahan Alamat
    - Menambahkan modul MatDialog, MatFormField, dan MatInput pada module app.module.ts
      ![15](https://user-images.githubusercontent.com/62318272/79230014-2fc33700-7e8e-11ea-8bd8-78f394fd37df.png)
    - Membuat komponen baru untuk membuat desain dialog melalui CMD. Ketikkan perintah
     "ng generate component tambah-alamat"

      ![16](https://user-images.githubusercontent.com/62318272/79230041-38b40880-7e8e-11ea-9453-b9589dc8025d.png)
    - Pada saat membuat komponen baru, secara otomatis sistem angular juga menambahkan kode baru pada app.module.ts
      ![17](https://user-images.githubusercontent.com/62318272/79230066-410c4380-7e8e-11ea-87e8-67a80d344afe.png)
    - Menambahkan komponen pada atribut EntryComponent pada file app.module.ts
      ![18](https://user-images.githubusercontent.com/62318272/79230107-508b8c80-7e8e-11ea-82db-0a2fcb4450a2.png)
    - Membuat desain HTML dengan menambahkan alamat baru pada tambah-alamat.component.html
      ![19](https://user-images.githubusercontent.com/62318272/79230128-58e3c780-7e8e-11ea-8829-cf5d23cd5d78.png)
    - Menambahkan perintah untuk menampilkan dialog pada file app.component.ts
      ![20](https://user-images.githubusercontent.com/62318272/79230281-8892cf80-7e8e-11ea-82e9-c1c226e5242b.png)
    - Menambahkan trigger pada tombol Tambah Alamat yang ada pada Toolbar. Menambahkan perintah
     (click)="tambahAlamat()" pada file app.component.html

      ![21](https://user-images.githubusercontent.com/62318272/79230312-92b4ce00-7e8e-11ea-9194-9417c718da5f.png)

10. Dialog Detail Alamat
    - Membuat komponen baru pada CMD dengan ketikkan perintah "ng generate component detail-alamat"
![26](https://user-images.githubusercontent.com/62318272/79406481-6fd70680-7fc1-11ea-8092-adec663f937d.png)
    - Menambahkan kode HTML pada detail-alamat.component.html

      ![27](https://user-images.githubusercontent.com/62318272/79406498-7c5b5f00-7fc1-11ea-8b08-f1dbebce3a43.png)
    - Menambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts
![28](https://user-images.githubusercontent.com/62318272/79406505-81b8a980-7fc1-11ea-84db-c313a506c4d6.PNG)
    - Menambahkan komponen DetailAlamatComponent pada app.component.ts dan juga membuat fungsi untuk membuka dialog
![29](https://user-images.githubusercontent.com/62318272/79406519-8a10e480-7fc1-11ea-9f57-50a16c70d7ba.PNG)
    - Kemudian memanggil fungsi detailAlamat() melalui tombol Detail pada list menu di file app.component.html
![30](https://user-images.githubusercontent.com/62318272/79406530-8f6e2f00-7fc1-11ea-894c-5b410937ebd9.png)

    Membuat Dialof Konfirmasi Hapus Data
    - Membuat komponen dialog konfirmasi di CMD dengan ketikkan perintah "ng generate component dialog-konfirmasi"
![31](https://user-images.githubusercontent.com/62318272/79406540-95641000-7fc1-11ea-81d7-98d8cb32bc94.png)
    - Menambahkan DialogKonfirmasiComponent pada atribut EctryComponents pada file app.module.ts
![32](https://user-images.githubusercontent.com/62318272/79406550-9ac15a80-7fc1-11ea-8a9a-25480247c0b5.PNG)
    - Menambahkan import komponen DialogKonfirmasiComponent pada app.component.ts dan menambahkan fungsi untuk
      menampilkan dialog

      ![34](https://user-images.githubusercontent.com/62318272/79406572-a3b22c00-7fc1-11ea-8ff4-0002df876014.PNG)
    - Menambahkan kode HTML pada file dialog-konfirmasi.component.html
![35](https://user-images.githubusercontent.com/62318272/79406581-a90f7680-7fc1-11ea-9964-814ca8d0e1c0.png)
    - Menambahkan fungsi konfirmasi() pada dialog-konfirmasi.component.ts
![36](https://user-images.githubusercontent.com/62318272/79406585-ad3b9400-7fc1-11ea-9516-ecaf561cfa3b.PNG)
11. Membuat Dialog Edit Data
12. Komunikasi Angular dengan Server
13. Membuat API menggunakan Codeigniter
    
    Instalasi Codeigniter
    - unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Exstract file aplikasi dan 
      pindahkan pada folder htdocs pada XAMPP dan ubah nama folder yang sudah diexstract menjadi **rest-api**
    
    Mengatur Koneksi HTTP Angular
    - Memasang modul HTTP pada app.module.ts
![37](https://user-images.githubusercontent.com/62318272/79406601-b62c6580-7fc1-11ea-9dc4-5c205ce75fbd.png)
    - Membuat api.service.ts dengan menjalankn di CMD ketikkan perintah "ng g service api"
![38](https://user-images.githubusercontent.com/62318272/79406608-ba588300-7fc1-11ea-881d-2dd3abc2a5d4.png)
    - Membuat fungsi pada api.service.ts

      ![39 (2)](https://user-images.githubusercontent.com/62318272/79406711-ff7cb500-7fc1-11ea-8162-e5b4a0dc5860.png)

      ![40](https://user-images.githubusercontent.com/62318272/79406721-05729600-7fc2-11ea-9002-e28d0172598f.PNG)
    - Memanggil data pada server melalui komponen app.component.ts
      http://localhost/rest-api/index.php/api/status
![41](https://user-images.githubusercontent.com/62318272/79406735-0b687700-7fc2-11ea-88e5-aa0a3fbd99a7.PNG)
14. Menampilkan Data Server
    
    Menyediakan Data pada API
    - Membuat Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Membuat
      database baru dengan nama "buku-alamat" setelah itu membuat table
      ![61](https://user-images.githubusercontent.com/62318272/79411306-c1d15980-7fcc-11ea-86d8-98e81039971d.PNG)
    - Buka file pada application/config/database.php dan isikan buku-alamat pada atribut database
      ![62](https://user-images.githubusercontent.com/62318272/79411308-c39b1d00-7fcc-11ea-8b42-d86618aa8546.PNG)
    - Buka file applicattion/controllers/Api.php
      dapat diakses melalui http://localhost/rest-api/index.php/api/data
      ![63](https://user-images.githubusercontent.com/62318272/79411309-c433b380-7fcc-11ea-91d4-6aaa10b053d1.PNG)

    Menampilkan Data pada Aplikasi Angular
    - Mengupdate file api.service.ts

      ![42](https://user-images.githubusercontent.com/62318272/79406740-0f949480-7fc2-11ea-95f7-39b4d792e7ee.PNG)
    - Mengupdate file app.component.ts Jalankan aplikasi Angular

      ![43](https://user-images.githubusercontent.com/62318272/79406747-13c0b200-7fc2-11ea-9c3b-b450d5c198b2.PNG)
    - Mengupdate file app.component.html

      ![44](https://user-images.githubusercontent.com/62318272/79406813-32bf4400-7fc2-11ea-9947-60de84b7c644.PNG)
15. Menambahkan Data Baru
    - Membuka file api.service.ts

      ![45 1](https://user-images.githubusercontent.com/62318272/79406816-3357da80-7fc2-11ea-928f-53e656683d46.PNG)
    - Membuka file tambah-alamat.component.ts
![46](https://user-images.githubusercontent.com/62318272/79406785-289d4580-7fc2-11ea-8513-ed974ae00bf3.PNG)
    - Membuka file tambah-alamt.component.html
![47](https://user-images.githubusercontent.com/62318272/79406788-29ce7280-7fc2-11ea-92f9-7060b616bd6e.PNG)
    - Menambahkan modul Form pada app.module.ts

      ![48](https://user-images.githubusercontent.com/62318272/79406789-2a670900-7fc2-11ea-8f15-ba0bb0ad1696.PNG)

    Membuat List Daftar Alamat Otomatis Diperbarui
    - Membuka file app.component.ts

      ![49](https://user-images.githubusercontent.com/62318272/79406790-2aff9f80-7fc2-11ea-9f72-b228b5ad70da.PNG)
16. Menampilkan Data
    - Membuka dialog detail pada file app.component.html
![50](https://user-images.githubusercontent.com/62318272/79406791-2b983600-7fc2-11ea-861d-9c97d327d2d4.PNG)
    - Membuka file app.component.ts dan sesuaikan dengan kode berikut
![51](https://user-images.githubusercontent.com/62318272/79406793-2c30cc80-7fc2-11ea-8fd3-3594934d7e41.PNG)
    - Membuka file detail-alamat.component.ts dan sesuaikan dengan kode berikut
![52](https://user-images.githubusercontent.com/62318272/79406794-2cc96300-7fc2-11ea-8fcd-3b811f141c29.PNG)
    - Membuka file detail-alamat.component.html dan sesuaikan dengan kode berikut
![53](https://user-images.githubusercontent.com/62318272/79406796-2d61f980-7fc2-11ea-9a56-374563b8ece1.PNG)
17. Memperbarui Data
    - Membuka file app.component.html dan sesuaikan pada gambar tersebut
![54](https://user-images.githubusercontent.com/62318272/79406798-2e932680-7fc2-11ea-8e71-971c8843cb21.PNG)
    - Membuat fungsi untuk menampilkan dialog formulir pada app.component.ts
![55](https://user-images.githubusercontent.com/62318272/79406800-2f2bbd00-7fc2-11ea-9280-9ce1325cc659.PNG)
    - Menyesuaikan file tambah-alamat.component.ts

      ![56](https://user-images.githubusercontent.com/62318272/79406802-2fc45380-7fc2-11ea-8712-62fa6930495d.PNG)
    - Memperbarui data dan sesuaikan kode pada app.component.ts
![57](https://user-images.githubusercontent.com/62318272/79406804-305cea00-7fc2-11ea-8c50-b8f51fb19a43.PNG)
18. Menghapus data
    - Menambahkan fungsi penghapusan data pada app.component.ts dan sesuaikan dengan kode berikut
![58](https://user-images.githubusercontent.com/62318272/79406806-30f58080-7fc2-11ea-94e5-def26867c23b.PNG)
    - Menambahkan parameter id data pada app.component.html
![59](https://user-images.githubusercontent.com/62318272/79406808-318e1700-7fc2-11ea-9691-f9e9de593071.PNG)
19. Mendistribusikan Aplikasi ke Website
    - Ketikkan perintah "ng build --base-href/."
![60](https://user-images.githubusercontent.com/62318272/79406810-3226ad80-7fc2-11ea-89ac-db4540a69458.png)
    - Pindahkan folder Dist ke dalam folder htdocs dan ganti dist menjadi buku-alamat
    - Akses melalui browser dengan alamat localhost/buku-alamat
![64](https://user-images.githubusercontent.com/62318272/79411311-c4cc4a00-7fcc-11ea-9b49-a048449f91e6.PNG)


**Erorr**
1. Pada file tambah-alamat.component.ts. property 'ubah' does not exist on type 'ApiService'
   this.api.ubah(data).subscribe(res=>{
   Karena belum membuat fungsi ubah dan hapus pada app.component.ts

   ![66](https://user-images.githubusercontent.com/62318272/79413032-18d92d80-7fd1-11ea-8174-a679fd54c70f.png)
2. pada file app.component.html ada eror di property "item"
   ![67](https://user-images.githubusercontent.com/62318272/79413034-1971c400-7fd1-11ea-81e8-f2d8daf56135.png)
   karena di app.component.html bagian button salah penempatan
   ![68](https://user-images.githubusercontent.com/62318272/79413014-124ab600-7fd1-11ea-9b3d-d43af4838187.png)
3. Tidak bisa menyimpan tambah alamat
   ![69](https://user-images.githubusercontent.com/62318272/79413020-14147980-7fd1-11ea-8c90-7a0be47a9c48.png)
   karena pada database tulisan provinsi di tambah-alamat.component.html berbeda dengan di database, dan kodepos
   didatabase belum dibuat


**Mengunggah File ke Github**

![70](https://user-images.githubusercontent.com/62318272/79413023-15de3d00-7fd1-11ea-9d4f-6eb6ee7caa90.png)
![71](https://user-images.githubusercontent.com/62318272/79413025-1676d380-7fd1-11ea-9316-99a89c9e1abc.png)
![72](https://user-images.githubusercontent.com/62318272/79413027-17a80080-7fd1-11ea-944d-c10d71896a77.png)
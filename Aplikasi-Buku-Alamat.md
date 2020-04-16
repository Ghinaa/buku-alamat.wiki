1. Persyaratan utama sebelum melakukan instalasi Angular adalah NodeJS.
Membuat project baru Angular dilakukan menggunakan command line (cmd) NodeJs jika menggunakan Windows atau aplikasi Terminal jika menggunakan Linux.
Yang pertama buka cmd kemudian masukkan **ng new buku-alamat**. Perintah tersebut akan menghasilkan output seperti dibawah ini. 
Pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS. Perintah ng new buku-alamat akan menghasilkan folder baru bernama buku-alamat.
![1](https://user-images.githubusercontent.com/62321231/79349030-a2620000-7eea-11ea-8cf6-a4900e7eaf54.png)

2. Setelah terminal masuk kedalam folder aplikasi Angular tulislah perintah **ng serve**.
![2](https://user-images.githubusercontent.com/62321231/79349041-a5f58700-7eea-11ea-9a45-7a699f96050f.png)

3. Tanda proses ini berhasil adalah munculnya informasi Compiled successfully.
![3](https://user-images.githubusercontent.com/62321231/79349044-a7bf4a80-7eea-11ea-8b2c-b86b169f6f8c.png)

4. Buka browser Anda dan arahkan ke alamat **localhost:4200**
![4](https://user-images.githubusercontent.com/62321231/79349050-a9890e00-7eea-11ea-8980-bf768e27ad5e.png)

5. Memasang Template
Menggunakan Material Desain sebagai framework UI. Material Desain (MD) merupakan framework UI yang dibangun oleh Google untuk memudahkan pengembang membuat desain UI.
Untuk mengintegrasikan MD kedalam project Angular, masukkan perintah seperti dibawah ini:
MD memberikan pilihan untuk tema yang akan digunakan. MD memberikan 4 pilihan tema yang dapat kita pilih. Selain pilihan tema, MD juga menyediakan pilihan untuk memasukkan library untuk animasi. Saya memilih tema Indigo/Pink.
![5](https://user-images.githubusercontent.com/62321231/79349060-aaba3b00-7eea-11ea-8055-1dfb13eb6315.png)

6. Menerapkan Template pada Aplikasi
Memasukkan komponen Material Desain kedalam **app.module.ts** seperti dibawah ini:
![6](https://user-images.githubusercontent.com/62321231/79349065-abeb6800-7eea-11ea-904f-191b0c1e9ff8.png)

7. Memasukkan komponen desain pada **app.component.html**
Hapus semua yang ada pada file tersebut dan ganti dengan file dibawah ini:
![7](https://user-images.githubusercontent.com/62321231/79349070-ad1c9500-7eea-11ea-92f4-9037ecebd04c.png)

_Membuat Toolbar_
8. Tambahkan CSS pada file **app.component.css**
![8](https://user-images.githubusercontent.com/62321231/79349073-aee65880-7eea-11ea-83a5-97cc2c854a7a.png)

9. Menambahkan komponen Button pada **app.module.ts**
![9](https://user-images.githubusercontent.com/62321231/79349077-b0178580-7eea-11ea-9257-aa5dbce2aeb3.png)

10. Menambahkan button pada **app.component.html** didalam Toolbar.
![10](https://user-images.githubusercontent.com/62321231/79349081-b279df80-7eea-11ea-8195-21a84460015d.png)

_Membuat Card Daftar Alamat_
11. Card daftar alamat digunakan untuk menampilkan data alamat. Masukkan komponen Card, List, dan Icon kedalam app.module.ts
![11](https://user-images.githubusercontent.com/62321231/79349084-b3ab0c80-7eea-11ea-9feb-e0905a29b5c9.png)

12. Membuat desain card pada **app.component.html**
![12](https://user-images.githubusercontent.com/62321231/79349088-b4dc3980-7eea-11ea-9a6c-031130b08b29.png)

13. Tambahkan gambar dengan nama avatar.png, matListAvatar mengarah pada folder src/assets.
![13](https://user-images.githubusercontent.com/62321231/79349092-b60d6680-7eea-11ea-97e1-d4284758f285.png)

14. Menambahkan CSS pada **app.component.css**. CSS container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.
![14](https://user-images.githubusercontent.com/62321231/79349096-b73e9380-7eea-11ea-86b6-f46c9fc49245.png)

_Membuat list menu_ 
15. Menambah kode pada **app.module.ts**, list menu merupakan komponen Material Desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan.
![15](https://user-images.githubusercontent.com/62321231/79349100-b86fc080-7eea-11ea-8311-6fe1d4e0919f.png)

16. Kemudian tambahkan **app.component.html**
![16](https://user-images.githubusercontent.com/62321231/79349104-b9a0ed80-7eea-11ea-8ad3-29f7cd27d1c6.png)

_Dialog penambahan alamat_
17. Aplikasi ini menggunakan MatDialog untuk menambahkan data baru. Untuk menambahkan dialog, menambahkan modul MatDialog, MatFormField, dan MatInput pada **app.module.ts**
![17](https://user-images.githubusercontent.com/62321231/79349107-bad21a80-7eea-11ea-954b-4eac927467dc.png)

18. Membuat Component baru untuk membuat desain dialog. Ketik **ng generate component tambah-alamat** pada cmd.
![18](https://user-images.githubusercontent.com/62321231/79349111-bc034780-7eea-11ea-843d-0bd2e16cbf8f.png)

19. Menambahkan komponen pada atribut EntryComponents yang ada pada app.module.ts. TambahAlamatComponent.
Membuat desain HTML untuk menambahkan alamat baru. Pada file **tambah-alamat.component.html**
![19](https://user-images.githubusercontent.com/62321231/79349119-be65a180-7eea-11ea-9ad6-b6f2adfffcec.png)
![19(1)](https://user-images.githubusercontent.com/62321231/79349115-bd347480-7eea-11ea-85f5-9cb23bdd21cf.png)

20. Menambahkan perintah untuk menampilkan dialog pada file **app.component.ts**, Perintah ini memanggil halaman TambahAlamatComponent yang ditampilkan dalam dialog.
![20](https://user-images.githubusercontent.com/62321231/79349124-befe3800-7eea-11ea-801d-e12b194c7bfd.png)

21. Menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahAlamat()" pada file **app.component.html**. Perintah (click)="tambahAlamat() adalah trigger untuk memanggil fungsi tambahAlamat() pada saat tombol TAMBAH ALAMAT ditekan.
![21](https://user-images.githubusercontent.com/62321231/79349129-c02f6500-7eea-11ea-9897-89a9f4f312cf.png)

_Dialong Detail Alamat_
22. Dialog detail alamat digunakan untuk menampilkan data alamat secara detail. Proses untuk membuat dialog detail alamat ini sama seperti saat membuat dialog tambah alamat. Perbedaannya hanyalah pada kode HTML pada dialog yang dibuat. Membuat komponen baru, masukkan perintah ng generate component detail-alamat.
![22](https://user-images.githubusercontent.com/62321231/79349134-c1f92880-7eea-11ea-8f9a-9ff4e3b958b1.png)

23. Menambahkan kode HTML pada **detail-alamat.component.html**
![23](https://user-images.githubusercontent.com/62321231/79349139-c291bf00-7eea-11ea-856c-b8ab10df1d78.png)

24. Menambahkan komponen DetailAlamatComponent pada **app.component.ts** dan membuat fungsi untuk membuka dialog.
![24](https://user-images.githubusercontent.com/62321231/79349152-c6254600-7eea-11ea-852a-28d2bc0ede11.png)

25. Membuat Dialog Konfirmasi Hapus Data, membuat komponen baru dialog-konfirmasi menggunakan perintah **ng g c dialog-konfirmasi**.
![25](https://user-images.githubusercontent.com/62321231/79349156-c7567300-7eea-11ea-9423-e4bba5491c23.png)

26. Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog. Menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.
Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi **rest-api**.
![26](https://user-images.githubusercontent.com/62321231/79349158-c887a000-7eea-11ea-9104-7df7d7312cab.png)

27. Berikutnya adalah membuat api.service.ts dengan menjalankan perintah **ng g service api**.
Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts.
![27](https://user-images.githubusercontent.com/62321231/79349162-c9b8cd00-7eea-11ea-82f8-db3183f60ee6.png)

28. Menambahkan komponen pada file **api.service.ts**
![28](https://user-images.githubusercontent.com/62321231/79349165-cae9fa00-7eea-11ea-9848-0eb50be71893.png)

29. Membuat fungsi **api.serice.ts**
![29](https://user-images.githubusercontent.com/62321231/79349169-cc1b2700-7eea-11ea-882a-caf55de76a68.png)

30. Menjalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network.
![30](https://user-images.githubusercontent.com/62321231/79349174-ccb3bd80-7eea-11ea-9250-b797b8b58022.png)

_Menampilkan Data Server_
31. Menyediakan Data pada API, membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat _localhost/phpmyadmin_. Buatlah database baru dengan nama buku_alamat.
![31](https://user-images.githubusercontent.com/62321231/79349202-d4736200-7eea-11ea-8b62-7d947a904fc9.png)
![31(1)](https://user-images.githubusercontent.com/62321231/79349180-cde4ea80-7eea-11ea-96e0-ca6f6f9e6c04.png)
![31(2)](https://user-images.githubusercontent.com/62321231/79349183-cf161780-7eea-11ea-8b57-269a1efcdaef.png)
![31(3)](https://user-images.githubusercontent.com/62321231/79349187-d0474480-7eea-11ea-9765-6e8fb3d35255.png)
![31(4)](https://user-images.githubusercontent.com/62321231/79349190-d2110800-7eea-11ea-9a40-67f56eabe31d.png)
![31(5)](https://user-images.githubusercontent.com/62321231/79349197-d3423500-7eea-11ea-9a45-9e875acd41e1.png)

32. Membuatlah data sample dengan mengeksekusi kode SQL. Masukkan
INSERT INTO ‘alamat’(‘id’,’nama’,’hp’,’email’,’alamat,’,kota’,’propinsi,’,kodepos’)VALUES(NULL,’Haanudding,’0868393826’,’hasanudin@gmail.com’,’Jl. Kenangan No. 66 Umbulharjo’,’Yogyakarta’,’DIY’,’23456’);
![32](https://user-images.githubusercontent.com/62321231/79349207-d5a48f00-7eea-11ea-91c6-573e40c83629.png)

33. Buka file pada **application/config/database.php** dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah di buat pada langkah pertama.
![33](https://user-images.githubusercontent.com/62321231/79349210-d6d5bc00-7eea-11ea-9538-e330b362f002.png)

34. Berikutnya buka file **application/controllers/Api.php** yang ada pada aplikasi API Codeigniter.
![34](https://user-images.githubusercontent.com/62321231/79349217-d9381600-7eea-11ea-8127-14de9ab42f25.png)
![34(1)](https://user-images.githubusercontent.com/62321231/79349213-d806e900-7eea-11ea-95a5-e3b996a514de.png)

_Menampilkan Data pada Aplikasi Angular_
35. Menampilkan data yang tersedia pada API pada daftar alamat yang sudah kita buat sebelumnya di aplikasi Angular. Update file api.service.ts
![35](https://user-images.githubusercontent.com/62321231/79349220-da694300-7eea-11ea-8775-926aec72c7b7.png)

36. Update file app.component.ts.

37. Menjalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser.
![37](https://user-images.githubusercontent.com/62321231/79349222-db9a7000-7eea-11ea-9f28-99789d76f66e.png)

38. Update file app.component.html

39. Kode *ngFor="let item of dataAlamat" yang ada pada tag list-item akan melakukan perulangan sepanjang data dataAlamat yang merupakan hasil dari pembacaan data pada server.
![39](https://user-images.githubusercontent.com/62321231/79349231-dccb9d00-7eea-11ea-86a4-c67ed53b275a.png)

40. Tampilan data yang berhasil diambil dari server.
![40](https://user-images.githubusercontent.com/62321231/79349236-de956080-7eea-11ea-8c4c-6ad6df0a89f2.png)

41. Terjadi beberapa kesalahan di bagian app.component.html dan app.component.ts
![41](https://user-images.githubusercontent.com/62321231/79349242-dfc68d80-7eea-11ea-8694-5e2734ab48ab.png)

_Menambahkan Data Baru_
42. Buka kembali api.service.ts
Fungsi simpan(data) akan mengirimkan data ke server dengan metode POST. Data tersebut akan diterima oleh aplikasi API Codeigniter melalui fungsi data_post() pada Class Api.php.
![42](https://user-images.githubusercontent.com/62321231/79349246-e05f2400-7eea-11ea-91e6-73b194a28fc1.png)

43. Buka file **tambah-alamat.component.ts**
ApiService digunakan untuk mengakses service yang menghubungkan aplikasi Angular dengan API Codeigniter yang terapat pada server. MatDialogRef digunakan untuk menutup dialog setelah data berhasil disimpan oleh fungsi simpan(data).
Parameter data pada fungsi simpan() diperoleh dari trigger tombol yang terdapat pada tambah-alamat.component.html. Parameter data tersebut merupakan objek yang berisi data-data formulir yang diisi oleh pengguna.
![43](https://user-images.githubusercontent.com/62321231/79349254-e1905100-7eea-11ea-8bb9-c042fbf19ae5.png)

44. Buka file **tambah-alamat.component.html**
Menggunakan [(ngModel)] untuk mengambil data input. Trigger penyimpanan diletakkan pada tombol pada saat di klik yakni dengan menjalankan fungsi simpan(data).
![44](https://user-images.githubusercontent.com/62321231/79349260-e3f2ab00-7eea-11ea-9c02-a222a124e0b8.png)

45. Tambahkan modul Form pada **app.module.ts**
![45](https://user-images.githubusercontent.com/62321231/79349271-e6550500-7eea-11ea-8e58-4b9463a47e55.png)
![45(1)](https://user-images.githubusercontent.com/62321231/79349264-e523d800-7eea-11ea-87c0-08a88c549a9d.png)

_Membuat List Daftar Alamat Otomatis Diperbarui_
46. Buka file **app.component.ts**
![46](https://user-images.githubusercontent.com/62321231/79349280-e7863200-7eea-11ea-84c7-6d71bfe44c69.png)

_Menampilkan Data_
47. Mesuaiakan trigger pada tombol yang membuka dialog detail data pada file **app.component.html**.
Membuka detail alamat dieksekusi oleh perintah (click)="detailAlamat(item)". Parameter item merupakan object yang didalamnya terdapat data-data alamat (nama, email, hp, dll).
![47](https://user-images.githubusercontent.com/62321231/79349284-e8b75f00-7eea-11ea-806c-2d835e05bac4.png)

48. Buka file **app.component.ts**
Atribut data:item pada object dialogRef akan mengirimkan data item ke komponen dialog detail data.
![48](https://user-images.githubusercontent.com/62321231/79349289-e9e88c00-7eea-11ea-97f1-82b24b12ecbf.png)

49. Buka file **detail-alamat.component.ts**
Object data : any merupakan variabel yang dapat dibaca pada komponen HTML.
![49](https://user-images.githubusercontent.com/62321231/79349293-eb19b900-7eea-11ea-940f-14fda51e110b.png)

50. Terjadi kesalahan pada detail-alamat.component.ts
![50](https://user-images.githubusercontent.com/62321231/79349295-ec4ae600-7eea-11ea-8429-a79974aa1f66.png)

51. Buka file **detail-alamat.component.html**
{{data.nama}} akan menampilkan variabel nama yang diperoleh dari list data. Nama atribut pada objek data merupakan nama atribut yang ada pada database.
![51](https://user-images.githubusercontent.com/62321231/79349301-ece37c80-7eea-11ea-8df4-d94630cdb692.png)

_Memperbarui Data_
52. Untuk memperbarui data, menggunakan desain UI yang sama dengan fungsi penambahan data. Melakukan modifikasi pada file tambah-alamat.component.ts sehingga dapat berfungsi juga untuk melakukan pembaruan data. Buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).
![52](https://user-images.githubusercontent.com/62321231/79349307-ee14a980-7eea-11ea-8850-1b5830d8241f.png)

53. Menyesuaikan kode pada **app.component.ts**
Parameter data akan dikirimkan ke dialog sebagai data masukan yang ditampilkan pada formulir. 
![53](https://user-images.githubusercontent.com/62321231/79349312-efde6d00-7eea-11ea-8735-5f97134385f8.png)

54. Menyesuaikan file **tambah-alamat.component.ts**
Variabel data akan diisi oleh data detail alamat jika nilai variabel itemData bernilai null.
![54](https://user-images.githubusercontent.com/62321231/79349319-f10f9a00-7eea-11ea-90c6-3c8ccc30d4a4.png)

55. Melakukan modifikasi terhadap file **app.component.ts** untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada.
Kondisional if(data.id == undefined) pada fungsi simpan(data) adalah untuk membedakan fungsi tambah baru atau pembaruan data. Jika variabel data tidak memiliki atribut id maka berarti formulir tersebut adalah formulir baru. Oleh sebab itu perintah yang diberikan adalah perintah penambahan data baru.
![55](https://user-images.githubusercontent.com/62321231/79349326-f240c700-7eea-11ea-9d47-4aa793a26d74.png)

_Menghapus data_
56. Untuk menambahka fungsi penghapusan data, perlu melakukan modifikasi pada **app.component.ts**
![56](https://user-images.githubusercontent.com/62321231/79349334-f4a32100-7eea-11ea-9aeb-175c1fcbd305.png)

57. Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.
![57](https://user-images.githubusercontent.com/62321231/79349342-f5d44e00-7eea-11ea-91b7-eddc37bed615.png)

**PERBAIKAN**
58. App.component.ts
![58](https://user-images.githubusercontent.com/62321231/79349360-f967d500-7eea-11ea-9172-10f77c4841ee.png)
![58(1)](https://user-images.githubusercontent.com/62321231/79349349-f7057b00-7eea-11ea-912e-e93c22dfd920.png)
![58(2)](https://user-images.githubusercontent.com/62321231/79349354-f836a800-7eea-11ea-8f59-eb20158e152f.png)

59. Detai-alamat.component.ts
![59](https://user-images.githubusercontent.com/62321231/79349370-fbca2f00-7eea-11ea-8cd4-2813be8c85ba.png)
![59(1)](https://user-images.githubusercontent.com/62321231/79349366-fa990200-7eea-11ea-85c2-7739629cbf09.png)

60. Tambah-alamat.component.ts
![60](https://user-images.githubusercontent.com/62321231/79349387-fe2c8900-7eea-11ea-960f-8e850a210bd0.png)
![60(1)](https://user-images.githubusercontent.com/62321231/79349381-fcfb5c00-7eea-11ea-9c6e-a9f1d573a4b4.png)

61. Api.service.ts
![61](https://user-images.githubusercontent.com/62321231/79349392-008ee300-7eeb-11ea-8ef0-09955861f9f7.png)
![61(1)](https://user-images.githubusercontent.com/62321231/79349391-ff5db600-7eea-11ea-99f6-b33fdf3052e7.png)

62. Mendistribusikan Aplikasi ke Website
Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser.
![62](https://user-images.githubusercontent.com/62321231/79349394-01c01000-7eeb-11ea-8392-335765bb191e.png)

63. Perintah tersebut akan menciptakan folder dist pada proyek Angular.
File-file ini merupakan file hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile.
![63](https://user-images.githubusercontent.com/62321231/79349395-02f13d00-7eeb-11ea-858b-bc6f0c22accf.png)

64. Pindahkan isi folder tersebut pada folder htdocs pada Xampp.
![64](https://user-images.githubusercontent.com/62321231/79349398-04bb0080-7eeb-11ea-8785-619147b274d4.png)

65. Tambah Alamat Baru.
![65](https://user-images.githubusercontent.com/62321231/79349413-084e8780-7eeb-11ea-9dcd-ed0f1093b121.png)
![65(1)](https://user-images.githubusercontent.com/62321231/79349399-05ec2d80-7eeb-11ea-9238-9c32753397d4.png)
![65(2)](https://user-images.githubusercontent.com/62321231/79349405-071d5a80-7eeb-11ea-87fc-4eb407f30c56.png)

66. Menambah akun.
![66](https://user-images.githubusercontent.com/62321231/79349417-097fb480-7eeb-11ea-91d5-85f89db34e15.png)

**Assalamualaikum wr wb**

Kembali lagi bersama saya dan saya akan membahas tentang Permission Linux pada Debian, apa itu Permission Linux? Linux menerapkan hak akses file yang sangat ketat, setiap file akan dibeli label (rwx) yang menjabarkan hak akses untuk user dan group terhadap file tersebut. Hanya user dan group tertentu yang bisa membaca,memodifikasi dan mengeksekusi file tersebut. Tujuan nya untuk memberi user, group ataupun other hak untuk mengakses file/direktori.

Seperti yang dijelaskan diatas, pada sebuah file terdapat 3 kelas yaitu :

1. Owner : Yang memiliki file atau direktori.

2. Group : Beberapa user yang digabung kan dalam suatu grup.

3. Other : User yang bukan owner dan bukan user yang berada dalam group.

File tersebut ada 2 type, yaitu :

1. (d) : menunjukan jenis file tersebut merupakan Driketori.

2. (-) : menunjukan jenis file tersebut merupakan bukan Driketori.

Kita ambil contoh dari sebuah direktori agar lebih mudah dipahami.

![Screenshot_1](https://user-images.githubusercontent.com/75656539/106095388-4fe68d00-6166-11eb-9a29-63b990ef8d74.png)

Dan untuk penjelasannya lihat gambar dibawah : 

![Screenshot_2](https://user-images.githubusercontent.com/75656539/106095393-51b05080-6166-11eb-959a-0cfaa4abc445.png)

Dalam menentukan permission, terdapat 2 cara yaitu cara numbering (angka) dan cara symbol. Cara tersebut digunakan untuk mengetahui permission file/direktori tersebut yang digunakan.

* **Cara Numbering**

(-) Angka (0) menunjukan owner/group/other tidak memiliki permission.

(-) Angka (1) menunjukan owner/group/other memiliki permission read.

(-) Angka (2) menunjukan owner/group/other memiliki permission write.

(-) Angka (4) menunjukan owner/group/other memiliki permission execute.

Jadi jika kalian ingin memberi permission read dan write untuk owner/group/other maka numbering nya adalah 1 + 2 + 0 = 3, diterjemahkan dalam symbol adalah **rw-**.

Contoh dengan chmod 771 : 

(-) Digit pertama (7) menunjukan bahwa owner memiliki permission untuk read, write dan execute untuk file/direktori. Dalam symbol diterjemahkan **rwx**.

(-) Digit kedua (7) menunjukan bahwa group memiliki permission untuk read, write dan execute untuk file/direktori. Dalam symbol diterjemahkan **rwx**.

(-) Digit ketiga (1) menunjukan bahwa other hanya memiliki permission read. Dalam symbol diterjemahkan **r--**.

* **Cara Symbol**

Symbol operation

----------------

(-) Symbol + berfungsi untuk menambahkan permission suatu file/direktori.

(-) Symbol - berfungsi untuk mengurangi permission suatu file/direktori.

(-) Symbol = berfungsi untuk menambahkan dan men
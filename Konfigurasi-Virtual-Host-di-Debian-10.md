Assalamualaikum wr wb

Kali ini saya akan menjelaskan langkah-langkah konfigurasi Virtual host pada Debian 10. Apa itu Virtual host? **Virtual Host** adalah cara untuk mengatur banyak website atau URL di dalam satu mesin atau satu IP. Contohnya kita mempunyai banyak domain tapi hanya mempunyai 1 IP public atau 1 server. Cara untuk mengatasi hal tersebut adalah dengan cara membuat virtualhost yang ada di web server. Langsung saja ke langkah-langkah sebagai berikut:

1. Login pada debian menggunakan username dan password kalian.

![1](https://user-images.githubusercontent.com/75656539/105002410-d4992300-5a63-11eb-913a-80336e3eafcc.png)

2. Update repository terlebih dahulu jika belum, lalu install apache 2 menggunakan perintah ***apt-get update install apache2*** dan ketik "y" lalu enter.

![](https://github.com/MuhammadHafidz01/Virtual-Host/blob/main/Screenshot_4.png) 

3. Jika sudah terinstall cek pada browser kalian (chrome/opera/uc browser/dll) dengan memasukan IP yang kalian gunakan di debian.

![](https://github.com/MuhammadHafidz01/Virtual-Host/blob/main/Screenshot_27.png)

> Jika sudah ada tampilan seperti diatas maka sudah berhasil terinstall apache 2 nya.

4. Pindah ke direktori apache2 menggunakan perintah ***cd /etc/apache2***.

![](https://github.com/MuhammadHafidz01/Virtual-Host/blob/main/Screenshot_6.png)

5. Masuk ke *sites-available* dengan perintah *cd*.

![](https://github.com/MuhammadHafidz01/Virtual-Host/blob/main/Screenshot_7.png)

6. Jika sudah masuk, install lynx dengan perintah **apt-get install lynx** lalu ketik "y" dan enter.

![](https://github.com/MuhammadHafidz01/Virtual-Host/blob/main/Screenshot_8.png)

> Pastikan repository kalian benar dan sesuai dengan versi debian.

7. Setelah periksa isi *sites-available* dan lihat isi file 000-default.conf dengan perintah *cat*. Lihat port berapa yang digunakan.

![](https://github.com/MuhammadHafidz01/Virtual-Host/blob/main/Screenshot_9.png)

![](https://github.com/MuhammadHafidz01/Virtual-Host/blob/main/Screenshot_10.png)

8. Pindah ke direktori apache2 dengan perintah ***cd /etc/apache2***. Kemudian masuk ke file ports.conf dengan perintah *nano*.

![](https://github.com/MuhammadHafidz01/Virtual-Host/blob/main/Screenshot_11.png)

9. Edit file dengan menambahkan **Listen 8080** dibawah Listen 80. Jika sudah klik *Ctrl + O* lalu enter dan klik *Ctrl + X*.

![](https://github.com/MuhammadHafidz01/Virtual-Host/blob/main/Screenshot_12.png)

> Maksud dari Listen 80 dan 8080 adalah Port 80 dan 8080.

10. Masuk ke *sites-available* kembali dan buat file baru menggunakan perintah *cp*. Contoh : cp 000-default.conf namafile.conf.

![](https://github.com/MuhammadHafidz01/Virtual-Host/blob/main/Screenshot_25.png)

11. Masuk ke file yang elah dibuat dengan perintah *nano*.

![](https://github.com/MuhammadHafidz01/Virtual-Host/blob/main/Screenshot_26.png)

12. Pada port 80 diubah menjadi port 8080. Jika sudah klik *Ctrl + O* lalu enter dan klik *Ctrl + X*.

![](https://github.com/MuhammadHafidz01/Virtual-Host/blob/main/Screenshot_13.png)

13. Lalu cek isi file dengan perintah *cat* untuk melihat apakah sudah terganti port pada file terserbut.

![](https://github.com/MuhammadHafidz01/Virtual-Host/blob/main/Screenshot_14.png)

14. Pindah ke direktori **/var/www** dengan perintah *cd*.

![](https://github.com/MuhammadHafidz01/Virtual-Host/blob/main/Screenshot_15.png)

15. Buat direktori baru dengan perintah ***mkdir -p namadirektori***. Lalu cek dengan perintah *ls -lah*.

![](https://github.com/MuhammadHafidz01/Virtual-Host/blob/main/Screenshot_16.png)

16. Pindah ke direktori yang telah dibuat dengan perintah *cd* dan tambahkan config **touch.html**.

![](https://github.com/MuhammadHafidz01/Virtual-Host/blob/main/Screenshot_17.png)

17. Jka sudah masuk ke file *index.html* dan edit dengan isi bebas. Jika sudah klik *Ctrl + O* lalu enter dan klik *Ctrl + X*.

![](https://github.com/MuhammadHafidz01/Virtual-Host/blob/main/Screenshot_18.png)

18. Kembali ke direktori sebelumnya dengan perintah *cd ..*, dan tambahkan config **chmod -R 755 namadirektori**.

![](https://github.com/MuhammadHafidz01/Virtual-Host/blob/main/Screenshot_19.png)

19. Masuk ke direktori *sites-available* dengan perintah *cd*. 

![](https://github.com/MuhammadHafidz01/Virtual-Host/blob/main/Screenshot_20.png)

20. Masuk ke file yang telah dibuat, dan edit pada bagian *DocumentRoot* dari html menjadi direktori yang kalian buat.

![](https://github.com/MuhammadHafidz01/Virtual-Host/blob/main/Screenshot_21.png)

21. Aktifkan sitenya dengan perintah ***/usr/sbin/a2ensite namafile***.

![](https://github.com/MuhammadHafidz01/Virtual-Host/blob/main/Screenshot_22.png)

22. Terakhir kalian restart/reload apache dengan perintah ***systemctl reload apache2***.

![](https://github.com/MuhammadHafidz01/Virtual-Host/blob/main/Screenshot_23.png)

23. Cek pada browser kalian dengan search **Ip kalian:8080**.

![](https://github.com/MuhammadHafidz01/Virtual-Host/blob/main/Screenshot_24.png)
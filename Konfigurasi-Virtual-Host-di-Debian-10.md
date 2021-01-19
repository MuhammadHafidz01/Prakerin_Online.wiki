Assalamualaikum wr wb

Kali ini saya akan menjelaskan langkah-langkah konfigurasi Virtual host pada Debian 10. Apa itu Virtual host? **Virtual Host** adalah cara untuk mengatur banyak website atau URL di dalam satu mesin atau satu IP. Contohnya kita mempunyai banyak domain tapi hanya mempunyai 1 IP public atau 1 server. Cara untuk mengatasi hal tersebut adalah dengan cara membuat virtualhost yang ada di web server. Langsung saja ke langkah-langkah sebagai berikut:

1. Login pada debian menggunakan username dan password kalian.

![1](https://user-images.githubusercontent.com/75656539/105002410-d4992300-5a63-11eb-913a-80336e3eafcc.png)

2. Update repository terlebih dahulu jika belum, lalu install apache 2 menggunakan perintah ***apt-get update install apache2*** dan ketik "y" lalu enter.

![Screenshot_4](https://user-images.githubusercontent.com/75656539/105002779-63a63b00-5a64-11eb-8f20-593c7c61d093.png)

3. Jika sudah terinstall cek pada browser kalian (chrome/opera/uc browser/dll) dengan memasukan IP yang kalian gunakan di debian.

![Screenshot_27](https://user-images.githubusercontent.com/75656539/105003043-c0095a80-5a64-11eb-8642-c94714bb2bab.png)

> Jika sudah ada tampilan seperti diatas maka sudah berhasil terinstall apache 2 nya.

4. Pindah ke direktori apache2 menggunakan perintah ***cd /etc/apache2***.

![Screenshot_6](https://user-images.githubusercontent.com/75656539/105003150-e202dd00-5a64-11eb-9cf3-b0b712cd2801.png)

5. Masuk ke *sites-available* dengan perintah *cd*.

![Screenshot_7](https://user-images.githubusercontent.com/75656539/105003266-065eb980-5a65-11eb-9ece-ce1a8d892abb.png)

6. Jika sudah masuk, install lynx dengan perintah **apt-get install lynx** lalu ketik "y" dan enter.

![Screenshot_8](https://user-images.githubusercontent.com/75656539/105003271-078fe680-5a65-11eb-971b-fc9eaf678b6b.png)

> Pastikan repository kalian benar dan sesuai dengan versi debian.

7. Setelah periksa isi *sites-available* dan lihat isi file 000-default.conf dengan perintah *cat*. Lihat port berapa yang digunakan.

![Screenshot_9](https://user-images.githubusercontent.com/75656539/105003272-078fe680-5a65-11eb-94de-ab14bcbd1bde.png)

![Screenshot_10](https://user-images.githubusercontent.com/75656539/105003274-08287d00-5a65-11eb-8808-20cfc7a27d58.png)

8. Pindah ke direktori apache2 dengan perintah ***cd /etc/apache2***. Kemudian masuk ke file ports.conf dengan perintah *nano*.

![Screenshot_11](https://user-images.githubusercontent.com/75656539/105003462-432ab080-5a65-11eb-8da7-12c51c3bd01c.png)

9. Edit file dengan menambahkan **Listen 8080** dibawah Listen 80. Jika sudah klik *Ctrl + O* lalu enter dan klik *Ctrl + X*.

![Screenshot_12](https://user-images.githubusercontent.com/75656539/105003458-41f98380-5a65-11eb-8d2e-71b9cb95d100.png)

> Maksud dari Listen 80 dan 8080 adalah Port 80 dan 8080.

10. Masuk ke *sites-available* kembali dan buat file baru menggunakan perintah *cp*. Contoh : **cp 000-default.conf namafile.conf**.

![Screenshot_25](https://user-images.githubusercontent.com/75656539/105003699-97ce2b80-5a65-11eb-9d5f-a7c285c807d8.png)

11. Masuk ke file yang telah dibuat dengan perintah *nano*.

![Screenshot_26](https://user-images.githubusercontent.com/75656539/105003711-9a308580-5a65-11eb-8681-3e4459cceeb2.png)

12. Pada port 80 diubah menjadi port 8080. Jika sudah klik *Ctrl + O* lalu enter dan klik *Ctrl + X*.

![Screenshot_13](https://user-images.githubusercontent.com/75656539/105003892-ce0bab00-5a65-11eb-93bf-79bde5c239a7.png)

13. Lalu cek isi file dengan perintah *cat* untuk melihat apakah sudah terganti port pada file terserbut.

![Screenshot_14](https://user-images.githubusercontent.com/75656539/105003899-d19f3200-5a65-11eb-8738-f4faeead8e87.png)

14. Pindah ke direktori **/var/www** dengan perintah *cd*.

![Screenshot_15](https://user-images.githubusercontent.com/75656539/105003901-d19f3200-5a65-11eb-837c-6af34ac0eac3.png)

15. Buat direktori baru dengan perintah ***mkdir -p namadirektori***. Lalu cek dengan perintah *ls -lah*.

![Screenshot_16](https://user-images.githubusercontent.com/75656539/105003903-d237c880-5a65-11eb-8751-5b764cc7652d.png)

16. Pindah ke direktori yang telah dibuat dengan perintah *cd* dan tambahkan config **touch.html**.

![Screenshot_17](https://user-images.githubusercontent.com/75656539/105004073-09a67500-5a66-11eb-803e-acbe2a213221.png)

17. Jka sudah masuk ke file *index.html* dan edit dengan isi bebas. Jika sudah klik *Ctrl + O* lalu enter dan klik *Ctrl + X*.

![Screenshot_18](https://user-images.githubusercontent.com/75656539/105004089-0ca16580-5a66-11eb-95a6-c845ac11a0fe.png)

18. Kembali ke direktori sebelumnya dengan perintah *cd ..*, dan tambahkan config **chmod -R 755 namadirektori**.

![Screenshot_19](https://user-images.githubusercontent.com/75656539/105004092-0d39fc00-5a66-11eb-9d97-c3611d2678be.png)

19. Masuk ke direktori *sites-available* dengan perintah *cd*. 

![Screenshot_20](https://user-images.githubusercontent.com/75656539/105004109-10cd8300-5a66-11eb-802b-40132caafa4b.png)

20. Masuk ke file yang telah dibuat, dan edit pada bagian *DocumentRoot* dari html menjadi direktori yang kalian buat.

![Screenshot_21](https://user-images.githubusercontent.com/75656539/105004239-3e1a3100-5a66-11eb-870b-4bfc44cc9915.png)

21. Aktifkan sitenya dengan perintah ***/usr/sbin/a2ensite namafile***.

![Screenshot_22](https://user-images.githubusercontent.com/75656539/105004224-3b1f4080-5a66-11eb-846f-eab3ef27ddff.png)

22. Terakhir kalian restart/reload apache dengan perintah ***systemctl reload apache2***.

![Screenshot_23](https://user-images.githubusercontent.com/75656539/105004234-3d819a80-5a66-11eb-85b2-647f179ee131.png)

23. Cek pada browser kalian dengan search **Ip kalian:8080**.

![Screenshot_24](https://user-images.githubusercontent.com/75656539/105004235-3e1a3100-5a66-11eb-9477-36a5a7666de2.png)
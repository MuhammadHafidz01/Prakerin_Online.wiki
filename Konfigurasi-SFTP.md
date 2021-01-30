Assalamualaikum wr wb

Kali ini saya akan menjelaskan tentang SFTP dan cara melakukan konfigurasinya pada Debian. Apa itu SFTP? SFTP merupakan singkatan dari **SSH File Transfer Protocol** atau **Secure File Transfer Protocol Tool** ini adalah sistem protokol yang terpisah dari FTP, tapi bekerja menggunakan cara yang sama. Tujuan SFTP adalah untuk mengamankan pengiriman atau pertukaran informasi antara server dengan klien. Sesuai dengan kepanjangannya, SFTP adalah bagian dari SSH (Secure Shell). Perbedaan SFTP dengan FTP terletak pada bagian Port dan Keamanan. Pada bagian port, SFTP menggunakan port 22 sedangkan FTP menggunakan port 21. Pada bagian keamanan, file yang terkirim melalui SFTP akan ter-enkripsi jadi lebih aman sedangkan file yang terkirim melalui FTP tidak ter-enkripsi.

Sekian untuk penjelasannya, selanjutnya kita lanjut ke cara konfigurasinya sebagai berikut :

1. Login pada debian dan gunakan user root untuk melakukan konfigurasi.

> Command : ***su***.

![Screenshot_1](https://user-images.githubusercontent.com/75656539/106347753-738b0e00-62f3-11eb-885e-035bac7d8e45.png)

2. Buat group untuk digunakan dalam konfigurasi.

> Command : ***addgroup nama***, jika command not found gunakan command ***/usr/sbin/addgroup nama***.

![Screenshot_2](https://user-images.githubusercontent.com/75656539/106347811-d4b2e180-62f3-11eb-812a-92261f737f19.png)

3. Buat user baru.

> Command : ***adduser nama***, jika command not found gunakan command ***/usr/sbin/adduser nama***.

![Screenshot_4](https://user-images.githubusercontent.com/75656539/106347856-34a98800-62f4-11eb-8422-4f8f2e9dc618.png)

4. Masukan user kedalam group yang sudah dibuat.

> Command : ***usermod -a -G namagroup namauser***.

![Screenshot_3](https://user-images.githubusercontent.com/75656539/106347868-3f641d00-62f4-11eb-962c-4872ea434d75.png)

5. Pindah ke direktori user yang telah dibuat.

> Command : ***cd /home/user***.

![Screenshot_6](https://user-images.githubusercontent.com/75656539/106347877-691d4400-62f4-11eb-96d4-ece7a94ecb01.png)

6. Buat direktori baru lalu cek.

> Command : ***mkdir nama*** & ***ls -lah***.

![Screenshot_7](https://user-images.githubusercontent.com/75656539/106347898-94079800-62f4-11eb-93a7-4f6afc6566c0.png)

7. Ubah kepemilikan owner dan group pada direktori yang tadi dibuat.

> Command : ***chown user.group direktori***.

![Screenshot_8](https://user-images.githubusercontent.com/75656539/106347923-cdd89e80-62f4-11eb-9b16-633ef75ed2f2.png)

8. Pindah ke direktori /etc/ssh, lalu cek apakah ada filename *sshd_config*.

> Command : ***cd /etc/ssh*** & ***ls -lah***.

![Screenshot_9](https://user-images.githubusercontent.com/75656539/106347960-1abc7500-62f5-11eb-8dc2-50f7cb210e92.png)

9. Buat backup file tersebut dengan command cp/copy.

> Command : cp sshd_config sshd_config.backup

![Screenshot_10](https://user-images.githubusercontent.com/75656539/106348005-6111d400-62f5-11eb-9a97-4dd33fb2d3a8.png)

10. Konfigurasi file tersebut seperti gambar dibawah.

> Command : ***nano sshd_config***.

![Screenshot_11](https://user-images.githubusercontent.com/75656539/106348007-68d17880-62f5-11eb-93dd-92da085e880e.png)

11. Jika sudah save dengan **ctrl + o** lalu enter dan **ctrl + x**.

12. Restart sshd.

> Command : ***systemctl restart sshd***.

![Screenshot_12](https://user-images.githubusercontent.com/75656539/106348009-6a02a580-62f5-11eb-9f5b-ad2fe9e4a8a7.png)

13. Cek status sshd apakah sudah listen atau belum.

> Command : ***netstat -tulpen***.

![Screenshot_13](https://user-images.githubusercontent.com/75656539/106348076-f3b27300-62f5-11eb-9dcf-1ead825e6475.png)

***
**PENGUJIAN**

1. Buka WinSCP lalu login dengan user yang telah dibuat.

![Screenshot_14](https://user-images.githubusercontent.com/75656539/106348093-265c6b80-62f6-11eb-8da3-a65de8d27586.png)

2. Transfer file ke direktori yang tadi dibuat.

![Screenshot_15](https://user-images.githubusercontent.com/75656539/106348104-44c26700-62f6-11eb-9720-3a08f0731bc4.png)

Jika sudah seperti gambar diatas maka berhasil, namun bagaimana jika user yang *tidak* tergabung dalam group mentransfer file ke direktori tersebut? Mari uji coba.

1. Login dengan user yang *tidak* tergabung dalam group.

![Screenshot_16](https://user-images.githubusercontent.com/75656539/106348152-9f5bc300-62f6-11eb-8f00-bf9810682e09.png)

2. Transfer file kedalam direktori.

![Screenshot_17](https://user-images.githubusercontent.com/75656539/106348150-9d91ff80-62f6-11eb-81d7-916170191543.png)

![Screenshot_18](https://user-images.githubusercontent.com/75656539/106348151-9f5bc300-62f6-11eb-91f5-369acc0162dc.png)

Jadi untuk user yang *tidak* tergabung dalam group tidak dapat metransfer file ke dalam direktori, itulah fungsi mengubah kepemilikan group pada konfigurasi untuk membatasi user yang bisa mengakses direktori tersebut.

Sekian terimakasih 👍 
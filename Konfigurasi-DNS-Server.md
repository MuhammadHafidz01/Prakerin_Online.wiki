Assalamualaikum wr wb

Kali ini saya akan menjelaskan cara/langkah-langkah konfigurasi DNS Server pada Debian. Sebelumnya, apa itu DNS? Domain Name Server atau DNS adalah sebuah sistem yang menghubungkan Uniform Resource Locator (URL) dengan Internet Protocol Address (IP Address). 

Normalnya jika kalian ingin mengakses sebuah website kalian harus memasukan IP address website tersebut pada search engine, namun dengan adanya DNS maka kalian akan dimudahkan hanya dengan memasukan Domain name website tersebut. Contoh jika ingin mengakses google, daripada kalian mengetik IP address google (172.217.0.142) lebih mudah jika kalian mengetik ***google.com*** bukan? Begitulah pengertian DNS, selanjutnya kita akan membahas langkah-langkah konfigurasi DNS pada debian.

1. Setting network debian menggunakan 2 adapter, adapter bridge dan internal network.

![Screenshot_0](https://user-images.githubusercontent.com/75656539/105961964-c5445600-60b1-11eb-9246-4c910823ef92.png)

2. Jika sudah jalankan debian, lalu login menggunakan username dan password kalian.

3. Update repository dengan command ***apt-get update***.

4. Install DNS dengan command ***apt-get install bind9***.

![Screenshot_1](https://user-images.githubusercontent.com/75656539/105962867-e2c5ef80-60b2-11eb-99e9-69674bf4edf5.png)

5. Tambahkan IP untuk adapter internal network (enp0s8) dengan command ***ifconfig enp0s8 IP address/24***. Lalu cek dengan command ***ifconfig -a***.

![Screenshot_2](https://user-images.githubusercontent.com/75656539/105963157-3cc6b500-60b3-11eb-9b57-40640e60eed3.png)

> Jika command ifconfig not found, kalian bisa install dengan perintah *apt-get install net-tools*.

6. Buat domain name yang ingin kalian gunakan di file hostname dengan command ***nano /etc/hostname***.

![Screenshot_3](https://user-images.githubusercontent.com/75656539/105963764-f9b91180-60b3-11eb-992f-f9d6a7e6b894.png)

7. Masuk ke host dengan command ***nano /etc/hosts***, lalu masukan IP dan domain name kalian.

![Screenshot_4](https://user-images.githubusercontent.com/75656539/105964029-44d32480-60b4-11eb-987c-20d8087d18c5.png)

8. Masuk ke ***nano /etc/network/interfaces*** untuk menambahkan IP enp0s8 yang tadi dibuat.

![Screenshot_5](https://user-images.githubusercontent.com/75656539/105964365-a85d5200-60b4-11eb-9ed3-551aae5e69bb.png)

9. Pindah direktori menggunakan command ***cd /etc/bind***. Cek isi direktori menggunakan command *ls*.

![Screenshot_6](https://user-images.githubusercontent.com/75656539/105964463-cdea5b80-60b4-11eb-88a8-d56e36160f2c.png)

10. Gunakan command ***cp db.127 db.192 dan cp db.local db.domainname*** untuk mengcopy file.

![Screenshot_7](https://user-images.githubusercontent.com/75656539/105965853-8369de80-60b6-11eb-9303-e6fea9dcd640.png)

> Cek hasil menggunakan command *ls*.

![Screenshot_7 1](https://user-images.githubusercontent.com/75656539/105965874-88c72900-60b6-11eb-9037-32b52aac5953.png)

11. Gunakan command ***nano named.conf.default-zones***, masukan IP dan domain name kalian seperti gambar dibawah.

![Screenshot_8](https://user-images.githubusercontent.com/75656539/105966441-405c3b00-60b7-11eb-911e-babae43201cb.png)

12. Masuk ke file  *db.192* dan *db.domainname* menggunakan command ***nano db.192/db.domainname***.

![Screenshot_9](https://user-images.githubusercontent.com/75656539/105966659-887b5d80-60b7-11eb-9b6c-c17e93ada68a.png)

![Screenshot_10](https://user-images.githubusercontent.com/75656539/105966665-89ac8a80-60b7-11eb-9a49-ce8b04f90ade.png)

13. Gunakan command ***nano /etc/resolv.conf*** lalu tambahkan IP kalian dan search domain name.

![Screenshot_11](https://user-images.githubusercontent.com/75656539/105967021-f889e380-60b7-11eb-857f-b5635953dc67.png)

14. Restart network menggunakan perintah ***/etc/init.d/networking restart***.

![Screenshot_12](https://user-images.githubusercontent.com/75656539/105967176-240cce00-60b8-11eb-9314-e4a164252a84.png)

15. Cek status apakah sudah Listen atau belum dengan perintah ***netstat -tulpen***.

![Screenshot_13](https://user-images.githubusercontent.com/75656539/105967373-574f5d00-60b8-11eb-9fb6-7fb260483c90.png)

16. Lakukan pengujian menggunakan perintah ***nslookup domainname/IP address***.

![Screenshot_15](https://user-images.githubusercontent.com/75656539/105967510-81088400-60b8-11eb-97a5-6f35d9fa27ae.png)

![Screenshot_14](https://user-images.githubusercontent.com/75656539/105967511-81a11a80-60b8-11eb-9a14-795eed55b8e2.png)

> Jika sudah seperti gambar diatas maka konfigurasi telah berhasil 👍 💯 
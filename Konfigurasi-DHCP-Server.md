Assalamualaikum wr wb

Kali ini saya akan menjelaskan cara melakukan konfigurasi DHCP Server menggunakan Debian. Sebelum itu, apa itu DHCP? DHCP atau **Dynamic Host Configuration Protocol** adalah protokol yang dipakai untuk memudahkan penyebaran alamat IP secara otomatis ke perangkat lainnya. 

Dalam jaringan komputer, terdapat istilah server dan client, pada DHCP pun dikenal istilah DHCP server dan DHCP client.

**DHCP Server** adalah sebuah perangkat yang bertugas untuk mengatur dan memberikan alamat IP secara otomatis kepada komputer client yang ada.

**DHCP Client** adalah komputer /perangkat lain seperti handphone yang menerima alamat IP dari DHCP server.

***
> Konfigurasi

Setelah mengetahui apa itu DHCP, DHCP Server dan Client kita lanjut untuk melakukan konfigurasinya. Langkah-langkahnya seperti berikut : 

1. Login menggunakan Username dan Password yang telah kalian buat.

2. Masukan perintah ***nano /etc/apt/sources.list***, lalu masukan repository lokal yang telah kalian searching di google (jika kalian menggunakan Debian 9 maka cari repository lokal untuk Debian 9 ). Setting seperti gambar dibawah : 

![](https://github.com/MuhammadHafidz01/DHCP-Server/blob/main/Screenshot_1.png)

Jika sudah klik Ctrl + X lalu klik Y dan Enter.

3. Update repository menggunakan perintah ***apt-get update***.

Ps : Gunakan adapter Bridge yang terhubung Internet untuk update repository.

![](https://github.com/MuhammadHafidz01/DHCP-Server/blob/main/Screenshot_2.png)

4. Install DHCP Server nya menggunakan perintah ***apt-get install isc-dhcp-server***.

![](https://github.com/MuhammadHafidz01/DHCP-Server/blob/main/Screenshot_3.png)

5. Jika sudah terinstall, konfigurasikan file dhcpd.conf untuk mengatur DHCP kalian. Gunakan perintah ***nano /etc/dhcp/dhcpd.conf***.

![](https://github.com/MuhammadHafidz01/DHCP-Server/blob/main/Screenshot_4.png)

Jika sudah klik Ctrl + X lalu klik Y dan Enter.

6. Jika sudah, lanjut konfigurasi interfaces yang akan menjadi jaringan utama untuk DHCP. Karena kita akan menggunakan adapter internal network yang berada pada adapter 2 sebagai jaringan utama, maka pada bagian ini diisi **enp0s8**. Gunakan perintah ***nano /etc/default/isc-dhcp-server***.

![](https://github.com/MuhammadHafidz01/DHCP-Server/blob/main/Screenshot_5.png)

Jika sudah klik Ctrl + X lalu klik Y dan Enter.

7. Konfigurasi interfaces menggunakan perintah ***nano /etc/network/interfaces***.

![](https://github.com/MuhammadHafidz01/DHCP-Server/blob/main/Screenshot_6.png)

Jika sudah klik Ctrl + X lalu klik Y dan Enter.

8. Lakukan restart pada jaringan menggunakan perintah ***/etc/init.d/networking restart***.

![](https://github.com/MuhammadHafidz01/DHCP-Server/blob/main/Screenshot_10.png)

9. Konfigurasi file resolv.conf menggunakan perintah ***nano /etc/resolv.conf***.

![](https://github.com/MuhammadHafidz01/DHCP-Server/blob/main/Screenshot_7.png)

Jika sudah klik Ctrl + X lalu klik Y dan Enter.

10. Lakukan reboot pada debian dengan menggunakan perintah ***systemctl reboot***.

![](https://github.com/MuhammadHafidz01/DHCP-Server/blob/main/Screenshot_11.png)

11. Setelah login kembali, lakukan restart pada DHCP Server menggunakan perintah ***systemctl restart isc-dhcp-server***.

![](https://github.com/MuhammadHafidz01/DHCP-Server/blob/main/Screenshot_12.png)

12. Jika DHCP Server tidak dapat di restart, cek menggunakan perintah ***journalctl -xe*** lalu lihat masalah nya ada dibagian mana.

13. Jika sudah diperbaiki reboot debian, lalu cek lagi journalctl -xe. Jika sudah tidak apa-apa seperti gambar dibawah maka DHCP Server bisa direstart.

![](https://github.com/MuhammadHafidz01/DHCP-Server/blob/main/Screenshot_13.png)

14. Lakukan pembuktian menggunakan DHCP Client, untuk DHCP Client bisa menggunakan Windows, Debian, DLL.

15. Setting adapter DHCP Client sebagai Internal network karena pada server yang menjadi jaringan DHCP adalah Internal network.

![](https://github.com/MuhammadHafidz01/DHCP-Server/blob/main/Screenshot_8.png)

16. Jika sudah masuk DHCP Client, cek pada **Open network & Internet setting**.

17. Lalu klik kanan pada interfaces, dan klik **Status**. Jika sudah klik **Details**.

![](https://github.com/MuhammadHafidz01/DHCP-Server/blob/main/Screenshot_15.png)

18. Jika tampilan sudah seperti gambar dibawah, maka konfigurasi DHCP Server sudah berhasil 👍 👍 👍 

![](https://github.com/MuhammadHafidz01/DHCP-Server/blob/main/Screenshot_9.png)

Sekian dari saya kurang lebihnya mohon dimaklumi, terimakasih Wassalamualaikum wr wb.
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

![Screenshot_1](https://user-images.githubusercontent.com/75656539/105655766-4bff0480-5ef3-11eb-9b8a-19fc79872adf.png)

Jika sudah klik Ctrl + X lalu klik Y dan Enter.

3. Update repository menggunakan perintah ***apt-get update***.

Ps : Gunakan adapter Bridge yang terhubung Internet untuk update repository.

![Screenshot_2](https://user-images.githubusercontent.com/75656539/105655861-88326500-5ef3-11eb-8601-fa3bc60d48d0.png)

4. Install DHCP Server nya menggunakan perintah ***apt-get install isc-dhcp-server***.

![Screenshot_3](https://user-images.githubusercontent.com/75656539/105656007-df383a00-5ef3-11eb-9ea5-65c885e8112d.png)

5. Jika sudah terinstall, konfigurasikan file dhcpd.conf untuk mengatur DHCP kalian. Gunakan perintah ***nano /etc/dhcp/dhcpd.conf***.

![Screenshot_4](https://user-images.githubusercontent.com/75656539/105656028-e7907500-5ef3-11eb-9f56-c022f18429df.png)

Jika sudah klik Ctrl + X lalu klik Y dan Enter.

6. Jika sudah, lanjut konfigurasi interfaces yang akan menjadi jaringan utama untuk DHCP. Karena kita akan menggunakan adapter internal network yang berada pada adapter 2 sebagai jaringan utama, maka pada bagian ini diisi **enp0s8**. Gunakan perintah ***nano /etc/default/isc-dhcp-server***.

![Screenshot_5](https://user-images.githubusercontent.com/75656539/105656030-e8290b80-5ef3-11eb-875f-fef3397abb7c.png)

Jika sudah klik Ctrl + X lalu klik Y dan Enter.

7. Konfigurasi interfaces menggunakan perintah ***nano /etc/network/interfaces***.

![Screenshot_6](https://user-images.githubusercontent.com/75656539/105656032-e8c1a200-5ef3-11eb-8c9e-33ca6f6a2c46.png)

Jika sudah klik Ctrl + X lalu klik Y dan Enter.

8. Lakukan restart pada jaringan menggunakan perintah ***/etc/init.d/networking restart***.

![Screenshot_10](https://user-images.githubusercontent.com/75656539/105656211-4a820c00-5ef4-11eb-9ddb-6027146864eb.png)

9. Konfigurasi file resolv.conf menggunakan perintah ***nano /etc/resolv.conf***.

![Screenshot_7](https://user-images.githubusercontent.com/75656539/105656016-e4958480-5ef3-11eb-90e6-f97f7ad52de4.png)

Jika sudah klik Ctrl + X lalu klik Y dan Enter.

10. Lakukan reboot pada debian dengan menggunakan perintah ***systemctl reboot***.

![Screenshot_11](https://user-images.githubusercontent.com/75656539/105656243-5e2d7280-5ef4-11eb-8e82-ada4f30dd823.png)

11. Setelah login kembali, lakukan restart pada DHCP Server menggunakan perintah ***systemctl restart isc-dhcp-server***.

![Screenshot_12](https://user-images.githubusercontent.com/75656539/105656320-8026f500-5ef4-11eb-8b3c-3560e1a76f13.png)

12. Jika DHCP Server tidak dapat di restart, cek menggunakan perintah ***journalctl -xe*** lalu lihat masalah nya ada dibagian mana.

13. Jika sudah diperbaiki reboot debian, lalu cek lagi journalctl -xe. Jika sudah tidak apa-apa seperti gambar dibawah maka DHCP Server bisa direstart.

![Screenshot_13](https://user-images.githubusercontent.com/75656539/105656443-cbd99e80-5ef4-11eb-985e-4b649ce5079f.png)

14. Lakukan pembuktian menggunakan DHCP Client, untuk DHCP Client bisa menggunakan Windows, Debian, DLL.

15. Setting adapter DHCP Client sebagai Internal network karena pada server yang menjadi jaringan DHCP adalah Internal network.

![Screenshot_8](https://user-images.githubusercontent.com/75656539/105656539-122efd80-5ef5-11eb-9c27-853de0394d6d.png)

16. Jika sudah masuk DHCP Client, cek pada **Open network & Internet setting**.

17. Lalu klik kanan pada interfaces, dan klik **Status**. Jika sudah klik **Details**.

![Screenshot_15](https://user-images.githubusercontent.com/75656539/105656546-13f8c100-5ef5-11eb-802f-f31e11ef61d1.png)

18. Jika tampilan sudah seperti gambar dibawah, maka konfigurasi DHCP Server sudah berhasil 👍 👍 👍 

![Screenshot_9](https://user-images.githubusercontent.com/75656539/105656542-13602a80-5ef5-11eb-9273-735ec27eea9f.png)

Sekian dari saya kurang lebihnya mohon dimaklumi, terimakasih Wassalamualaikum wr wb.
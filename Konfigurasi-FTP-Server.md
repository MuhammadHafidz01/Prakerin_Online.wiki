Assalamualaikum wr wb

Kali ini saya akan menjelaskan laFngkah-langkah mengkonfigurasi FTP server pada Debian 9.5. Sebelum kalian melakukan konfigurasi, install terlebih dahulu *WinSCP* untuk melakukan pengujian hasil konfigurasi. Download pada site resmi WinSCP https://winscp.net/eng/download.php.

Langsung saja ke langkah-langkah konfigurasi nya sebagai berikut :

1. Login pada Debian dengan username dan password kalian.

2. Update repository jika belum mengupdatenya dengan perintah ***apt-get update***.

3. Jika sudah, install paket proFTP dengan menggunakan perintah ***apt-get install proftpd*** lalu ketik **y** dan enter.

![Screenshot_1](https://user-images.githubusercontent.com/75656539/105660200-1d862700-5efd-11eb-9401-0df561be8917.png)

4. Buat user untuk mengakses FTP menggunakan perintah ***adduser namauser***, atur default seperti gambar dan ketik **y** lalu enter.

![Screenshot_2](https://user-images.githubusercontent.com/75656539/105660605-f7ad5200-5efd-11eb-8b47-3c570f8bc633.png)

> Jika command not found kalian bisa tambahkan /usr/bin/ seperti saya.

5. Pindah ke direktori proftpd dengan perintah ***cd /etc/proftpd***.

![Screenshot_3](https://user-images.githubusercontent.com/75656539/105660752-4f4bbd80-5efe-11eb-8675-b2479dde8e02.png)

6. Buat direktori baru dengan perintah ***mkdir ftpserver(nama/bebas)***.

![Screenshot_4](https://user-images.githubusercontent.com/75656539/105660823-7dc99880-5efe-11eb-9000-5b0961c6be1e.png)

7. Ubah permission direktori yang telah dibuat dengan perintah ***chmod 655 ftpserver(nama)***.

![Screenshot_5](https://user-images.githubusercontent.com/75656539/105660970-d5680400-5efe-11eb-9e65-9036a9b9849b.png)

8. Buat group dengan perintah ***addgroup (nama/bebas)***

![Screenshot_6](https://user-images.githubusercontent.com/75656539/105661090-2841bb80-5eff-11eb-854b-d5f878a4ee9c.png)

> Jika command not found kalian bisa tambahkan /usr/bin/ seperti saya.

9. Restart FTP dengan perintah ***systemctl restart proftpd***.

![Screenshot_7](https://user-images.githubusercontent.com/75656539/105661148-52937900-5eff-11eb-8da3-8a34c62527fe.png)

10. Cek status FTP dengan perintah ***systemctl status proftpd***, jika sudah running seperti gambar dibawah berarti FTP sudah berjalan/aktif.

![Screenshot_8](https://user-images.githubusercontent.com/75656539/105661282-a2724000-5eff-11eb-9e2e-25f448318ded.png)

11. Lakukan pegujian dengan membuka WinSCP yang sudah terinstall. Login dengan memasukan Hostname serta Username dan Password yang telah dibuat.

![Screenshot_9](https://user-images.githubusercontent.com/75656539/105661436-faa94200-5eff-11eb-8594-df189d38ded6.png)

> Pada bagian Hostname kalian bisa menggunakan IP address pada FTP server.

12. Transfer file (bebas) dari file manager laptop ke FTP server dengan cara drag filenya.

![Screenshot_10](https://user-images.githubusercontent.com/75656539/105661603-6b505e80-5f00-11eb-989a-5e1446a89f3e.png)

13. Lalu cek pada FTP kalian dengan mengetik ***ftp://ip address*** pada google, lalu login dengan username dan password yang sudah dibuat.

![Screenshot_12](https://user-images.githubusercontent.com/75656539/105661691-a0f54780-5f00-11eb-8917-eea74d067598.png)

14. Jika sudah tampil file yang telah kalian tambahkan di WinSCP, selanjutnya download file tersebut dengan meng-klik pada file dan otomatis akan terdownload.

![Screenshot_13](https://user-images.githubusercontent.com/75656539/105661914-2973e800-5f01-11eb-8878-9668f6cf05b4.png)

![Screenshot_14](https://user-images.githubusercontent.com/75656539/105661917-2a0c7e80-5f01-11eb-815b-d5ecafebe01e.png)
